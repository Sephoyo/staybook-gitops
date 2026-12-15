# Réponses — TP 3 : StayBook sécurisé (Trivy, Kyverno, Argo CD)

**Nom(s) :** Joseph Baert  
**Dépôt GitHub :** https://github.com/Sephoyo/staybook-gitops  

Les captures montrent les sorties réelles des commandes, lancées depuis le dépôt `staybook-gitops` (dossier [`captures/tp3/`](captures/tp3/)).


## Étape 1 — Repartir, et payer une dette du TP 2

### Question 1

_Quel est l'état de staybook-dev et de staybook-prod ? Quel message porte chaque SealedSecret ? Relisez votre réponse à la question 23 du TP 2 : vous l'aviez prédit. Expliquez précisément ce qui manque à ce nouveau cluster, et pourquoi personne ne peut le recréer._

![Q1 — état après reconstruction du cluster](captures/tp3/p0-q1-etat-apres-reconstruction.png)

**État :** `staybook-dev` et `staybook-prod` sont **OutOfSync / Degraded**. `concierge` est OutOfSync / Progressing, alors que `root` et `sealed-secrets` sont Synced / Healthy. Dans `staybook-dev`, seuls les deux StatefulSet PostgreSQL existent, et leurs pods restent en `ContainerCreating` : les services applicatifs ne sont même pas créés.

**Message de chaque SealedSecret** (`postgres-hotels` et `postgres-reservations`, `SYNCED = False`) :
`no key could decrypt secret (POSTGRES_DB, POSTGRES_PASSWORD, POSTGRES_USER)`, avec l'événement `ErrUnsealFailed`.

**Ce qui manque :** la **clé privée** de l'ancien contrôleur Sealed Secrets. En installant Sealed Secrets, le nouveau cluster a généré **une nouvelle paire de clés**. Les SealedSecrets commités en Git ont été chiffrés avec la clé **publique de l'ancien** contrôleur : seule la clé privée correspondante peut les déchiffrer, et elle vivait uniquement dans l'ancien cluster, supprimé à la fin du TP 2.

**Pourquoi personne ne peut la recréer :** c'est la propriété voulue du chiffrement asymétrique. La clé privée n'est écrite nulle part ailleurs (surtout pas dans Git), et on ne peut pas la déduire de la clé publique. Ni moi, ni l'enseignant, ni GitHub ne peuvent déchiffrer ces fichiers. La seule issue est de **rechiffrer** les secrets avec la clé du nouveau cluster, comme annoncé à la Q23 du TP 2.


### Question 2

_Lisez le script. Que fait sa dernière partie, que vous n'aviez pas faite au TP 2 ? Où le fichier est-il écrit, et pourquoi surtout pas dans le dépôt ? Dans une entreprise, où rangerait-on ce fichier ?_

![Q2 — le script de rechiffrement et la sauvegarde de la clé](captures/tp3/p0-q2-reseal-script.png)

**La dernière partie du script** sauvegarde la **clé privée** du contrôleur : `kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml`, redirigé vers un fichier, puis `chmod 600`. Au TP 2, on avait seulement rechiffré les mots de passe, sans jamais sauvegarder cette clé : c'est pour cela que la suppression du cluster a rendu les secrets du dépôt illisibles.

**Où :** dans `~/sealed-secrets-cle-privee-AAAAMMJJ-HHMM.yaml`, c'est-à-dire dans mon dossier personnel (ici `sealed-secrets-cle-privee-20261215-0937.yaml`), **hors du dépôt**, avec les droits `600` (lisible par moi seul).

**Pourquoi surtout pas dans le dépôt :** cette clé déchiffre **tous** les SealedSecrets. Le dépôt est public : la commiter reviendrait à publier les mots de passe, et chiffrer ne servirait plus à rien. Même supprimée du dépôt par un commit suivant, elle resterait lisible dans l'historique Git.

**En entreprise :** dans un coffre à secrets (HashiCorp Vault, gestionnaire de secrets du cloud, gestionnaire de mots de passe d'équipe), avec un accès restreint et tracé, une sauvegarde chiffrée et au moins une copie hors du poste d'un seul administrateur.


### Question 3

_Sur quoi la synchronisation était-elle bloquée (indice : les sync waves du TP 1, et le message de l'opération) ? Pourquoi un nouveau commit ne suffisait-il pas à la débloquer ? En production, combien de temps une telle panne aurait-elle duré : le temps de taper ces commandes, ou le temps de comprendre ?_

![Q3 — l'opération de sync en attente](captures/tp3/p0-q3-sync-bloquee.png)

![Q3 — après terminate-op](captures/tp3/p0-q3-deblocage.png)

**Sur quoi elle était bloquée :** l'opération de `staybook-dev` était en phase `Running` avec le message `waiting for healthy state of apps/StatefulSet/postgres-hotels and 1 more resources`. Avec les **sync waves**, Argo CD applique les ressources par vagues et ne passe à la suivante que quand les objets de la vague en cours sont **sains** : les bases PostgreSQL passent avant les services. Or les pods PostgreSQL restaient en `ContainerCreating`, faute de Secret : les SealedSecrets ne se déchiffraient pas. Les StatefulSet ne devenaient jamais Healthy, donc la vague suivante n'était jamais lancée.

**Pourquoi un nouveau commit ne suffisait pas :** une opération en cours continue d'attendre sa révision de départ. Un nouveau commit ne l'interrompt pas, et la synchronisation automatique ne démarre une nouvelle opération qu'une fois la précédente terminée. Il faut `argocd app terminate-op` pour l'arrêter : Argo CD repart alors de zéro, avec les secrets rechiffrés. Après la commande, les deux applications sont revenues Synced / Healthy en environ une minute. Dans la deuxième capture, le second `terminate-op` répond « No operation is in progress » : les opérations avaient déjà été terminées une première fois juste avant.

**En production :** taper les commandes prend quelques secondes. Le plus long est de **comprendre** : rien n'est en erreur, l'application reste « Progressing » sans message évident, et il faut penser à regarder l'opération, les StatefulSet, les pods puis les SealedSecrets pour remonter à la cause. Sans cette démarche, la panne dure tant que personne n'a trouvé, bien plus que le temps de saisie.


### Vérification dans l'interface Argo CD (fin de la partie 0)

Une fois les secrets rechiffrés et l'opération bloquée terminée, l'interface web (http://localhost:8080) confirme que tout est revenu.

Les cinq Applications (`concierge`, `root`, `sealed-secrets`, `staybook-dev`, `staybook-prod`) sont **Synced** et **Healthy** :

![Argo CD — liste des Applications](captures/tp3/p0-argocd-1-applications.png)

`staybook-dev` : synchronisé sur le dernier commit du dépôt, tous les objets sont sains, les SealedSecrets sont déchiffrés :

![Argo CD — staybook-dev](captures/tp3/p0-argocd-2-staybook-dev.png)

`staybook-prod` :

![Argo CD — staybook-prod](captures/tp3/p0-argocd-3-staybook-prod.png)

`root`, l'Application racine qui crée toutes les autres :

![Argo CD — root](captures/tp3/p0-argocd-4-root.png)


## Étape 2 — Regarder ce qu'on livre

### Question 4

_Pour `staybook-front:v1`, combien de failles par niveau de gravité ? Dans le tableau, que signifient les colonnes Installed Version, Fixed Version et Status ? Vous n'avez écrit aucune de ces failles : d'où viennent-elles ? (Relisez le `FROM` du Dockerfile.)_

![Q4 — scan de staybook-front:v1](captures/tp3/p1-q4-front-resume.png)

Trivy (0.77.0) trouve **238 failles** dans `staybook-front:v1` (alpine 3.21.3) : **3 CRITICAL, 77 HIGH, 109 MEDIUM, 49 LOW**, 0 UNKNOWN. Les chiffres changent chaque jour : ce sont ceux du 15 décembre 2026.

- **Installed Version** : la version du paquet présente dans l'image (ex. `busybox 1.37.0-r12`).
- **Fixed Version** : la première version du paquet où la faille est corrigée (ex. `1.37.0-r15`). Mettre à jour le paquet vers cette version, ou une plus récente, règle le problème.
- **Status** : où en est la correction. `fixed` signifie qu'un correctif existe. Un paquet pour lequel aucun correctif n'est publié apparaît en `affected`.

**D'où elles viennent :** de la ligne `FROM nginx:1.27-alpine`. Notre Dockerfile ne fait que copier `nginx.conf` et les fichiers statiques du site. Tout le reste de l'image (Alpine 3.21.3, busybox, brotli, OpenSSL, nginx lui-même) vient de l'image de base, publiée il y a longtemps, et les failles découvertes depuis s'y sont accumulées. On hérite des failles de son image de base.


### Question 5

_Que change `--ignore-unfixed` ? Pourquoi est-ce un réglage raisonnable pour un pipeline qui bloque ? Pourquoi ne pas bloquer aussi sur les failles moyennes et basses ?_

![Q5 — avec et sans --ignore-unfixed](captures/tp3/p1-q5-ignore-unfixed.png)

`--ignore-unfixed` **masque les failles pour lesquelles aucun correctif n'existe encore** (Status `affected`, pas de Fixed Version). Ici, il ne change rien : 80 failles HIGH ou CRITICAL avec ou sans l'option, car elles ont toutes un correctif disponible. Sur une autre image, ou un autre jour, il peut en écarter.

**Pourquoi c'est raisonnable pour un pipeline qui bloque :** si aucun correctif n'existe, le développeur ne peut rien faire pour faire passer la barrière : le pipeline resterait rouge sans issue, et l'équipe finirait par contourner le contrôle. On bloque sur ce qui est **corrigeable**, et on suit le reste à part, en le rescannant régulièrement.

**Pourquoi pas les MEDIUM et LOW :** il y en a beaucoup (109 et 49 ici, contre 80 HIGH ou CRITICAL), la plupart difficiles à exploiter dans notre contexte. Un pipeline toujours rouge pour du bruit fait ignorer les alertes, y compris les graves. On bloque sur ce qui est grave et exploitable, et on traite le reste par lots, hors du chemin critique de livraison.


### Question 6

_Pour `staybook-gateway:v1`, Trivy affiche deux sortes de cibles : `alpine` et `node-pkg`. À quoi correspond chacune ? Laquelle dépend de votre `package.json`, laquelle de votre `FROM` ?_

![Q6 — les cibles du scan du gateway](captures/tp3/p1-q6-gateway-cibles.png)

- **`alpine`** : les paquets du **système** de l'image, installés avec `apk` (ici Alpine 3.23.4 : 14 failles HIGH). Ils dépendent du **`FROM node:20-alpine`**.
- **`node-pkg`** : les paquets **Node.js**, trouvés grâce aux fichiers `package.json` des dossiers `node_modules`. Ce sont deux ensembles distincts :
  - `app/node_modules/…` : nos dépendances (express, accepts, body-parser…). Elles dépendent de **notre `package.json`**. Aucune faille HIGH ou CRITICAL ici.
  - `usr/local/lib/node_modules/npm/…` : **npm lui-même**, livré avec l'image Node. Il dépend donc du **`FROM`**. Toutes les failles node-pkg y sont : 37 au total (35 HIGH, 2 CRITICAL, dont `cross-spawn` et `tar`).

Autrement dit, ici, aucune faille ne vient de notre `package.json`. Le `FROM` explique les 14 failles `alpine` et les 37 de `node-pkg`.


### Question 7

_Que reproche Trivy au Dockerfile du front (identifiant, gravité, explication) ? Pourquoi un conteneur qui tourne en root est-il un risque, alors qu'il est « isolé » ?_

![Q7 — trivy config sur le Dockerfile du front](captures/tp3/p1-q7-trivy-config-dockerfile.png)

Trivy signale **2 problèmes** :
- **DS-0002 (HIGH)** : « Specify at least 1 USER command in Dockerfile with non-root user as argument ». Sans instruction `USER`, le conteneur tourne en **root**.
- **DS-0026 (LOW)** : pas d'instruction `HEALTHCHECK`.

**Pourquoi root est un risque malgré l'isolation :** un conteneur n'est pas une machine virtuelle. Il partage le **noyau de l'hôte** : l'isolation (namespaces, cgroups) est une barrière logicielle, qui n'est pas infaillible. Root dans le conteneur est bien l'utilisateur 0, et si une faille permet de s'échapper (faille du noyau ou du runtime, volume monté, capacité Linux de trop), l'attaquant arrive **root sur l'hôte**. Même sans s'échapper, un root peut modifier tout ce qui est modifiable dans le conteneur et ses volumes. Un utilisateur sans privilèges rend ces attaques bien plus difficiles : c'est le principe du moindre privilège.

Trivy relève la même famille de problèmes sur les manifests du dépôt GitOps (`trivy config --severity HIGH,CRITICAL base/`) :

![Q7 — trivy config sur les manifests de base/](captures/tp3/p1-q7-trivy-config-manifests.png)

Chaque Deployment et StatefulSet reçoit des alertes **KSV-0014** (système de fichiers racine non en lecture seule) et **KSV-0118** (contexte de sécurité par défaut, qui autorise root).


### Question 8

_`trivy fs --scanners vuln .` ne trouve aucune faille dans les sources, alors que l'image du gateway en contient dans ses paquets Node. Cherchez quel fichier Trivy lit pour connaître les versions exactes des dépendances d'un projet Node. Existe-t-il dans `gateway/` ? Que vous apprend ce constat sur `npm install` sans ce fichier ?_

![Q8 — pas de package-lock.json dans gateway/](captures/tp3/p1-q8-lockfile.png)

Trivy lit le **`package-lock.json`** (ou `yarn.lock`, `pnpm-lock.yaml`) : il y trouve les versions **exactes** de chaque dépendance. Le `package.json` ne contient que des fourchettes (`^4.18.0`), qui ne disent pas quelle version sera installée.

**Dans `gateway/`, il n'existe pas** : on y trouve seulement `Dockerfile`, `package.json` et `src`, et il n'y a aucun `package-lock.json` dans tout le projet. Trivy n'a donc rien à analyser (la table est vide), alors que l'image contient bien des paquets Node. Le résultat « aucune faille » n'est donc pas une preuve d'absence de failles : l'outil n'a juste rien pu lire.

**Ce que ça apprend sur `npm install` sans lockfile :** il résout les fourchettes au moment du build, avec les versions les plus récentes autorisées ce jour-là. Deux builds à des dates différentes peuvent donc produire des images différentes, sans qu'aucun fichier du dépôt ne le montre. On ne peut ni auditer ni reproduire ce qui sera livré avant de construire l'image. La bonne pratique est de **commiter le `package-lock.json`** et d'utiliser **`npm ci`** dans le Dockerfile, qui installe exactement les versions du lockfile.


### Question 9

_Le workflow a maintenant trois jobs. Pour chacun : que vérifie-t-il ou que produit-il ? Qu'est-ce qui garantit qu'une image qui échoue au scan n'atteint jamais ghcr.io ? (Regardez l'ordre des étapes, et `load: true` / `push: true`.)_

![Q9 et Q10 — le workflow du TP 2 et celui du TP 3](captures/tp3/p2-q9-q10-workflow.png)

1. **`securite-code`** : **vérifie** avant tout build. `trivy config` examine le Dockerfile (mauvaises pratiques), puis `trivy fs --scanners secret` cherche les secrets oubliés dans le dépôt. La deuxième étape a `if: ${{ !cancelled() }}` : elle s'exécute même si la première a échoué, pour tout voir d'un coup.
2. **`build-scan-push`** : **produit** l'image, après l'avoir vérifiée. Il construit une image locale, scanne et envoie le rapport SARIF dans l'onglet Security, applique la barrière (HIGH et CRITICAL avec correctif, sinon `exit 1`), puis seulement publie sur ghcr.io, génère le SBOM, et signe l'image avec cosign.
3. **`update-gitops`** : **déploie** (en dev) : il écrit le nouveau tag dans `overlays/dev` du dépôt GitOps, puis commit et push. Argo CD fait le reste.

**Ce qui garantit qu'une image qui échoue ne part jamais sur ghcr.io :** 
- le premier build se fait avec **`load: true`** : l'image reste dans le Docker local du runner, elle n'est envoyée nulle part ;
- la **barrière** (`trivy … --exit-code 1`) est placée **avant** la connexion à ghcr.io et avant le build avec **`push: true`** : les étapes s'exécutent dans l'ordre, et la première qui échoue arrête le job, les suivantes sont sautées ;
- `needs:` empêche les jobs suivants de démarrer si un job précédent a échoué.

Le run rouge de Q13 le montre : les étapes « Connexion à ghcr.io » et « Build multi-architecture et push » apparaissent sautées.


### Question 10

_Au TP 2, on écrivait `uses: actions/checkout@v4`. Ici : `uses: actions/checkout@3d3c42e5… # v7.0.1`. Qu'est-ce qu'un tag Git, et qui peut le déplacer ? Cherchez « tj-actions changed-files » (mars 2025) : que s'est-il passé, et en quoi un SHA aurait protégé les dépôts touchés ? Relevez aussi la ligne `permissions: {}` en tête de fichier : que change-t-elle ?_

Un **tag Git** (`v4`, `v7.0.1`) est une **étiquette mobile** qui pointe vers un commit. Elle n'est pas figée : toute personne qui a le droit d'écriture sur le dépôt de l'action (ou qui vole le compte d'un mainteneur) peut la **déplacer** vers un autre commit, et tous les workflows qui écrivent `@v4` exécuteront le nouveau code sans que rien ne change chez eux.

**tj-actions/changed-files (mars 2025) :** un attaquant a obtenu l'accès au dépôt de l'action et a **repointé les tags existants** vers un commit malveillant. Ce code lisait la mémoire du runner et **affichait dans les logs les secrets** du workflow (jetons, clés), visibles dans les logs publics. Les milliers de dépôts qui utilisaient un tag ont été touchés.

**Un SHA aurait protégé :** un identifiant de commit est le **hachage de son contenu**, on ne peut pas le déplacer. Un dépôt épinglé sur `@3d3c42e5…` continuait d'exécuter exactement le code relu, et pas le commit malveillant. Le commentaire `# v7.0.1` est là pour que l'humain s'y retrouve.

Ces lignes (`uses: …@SHA`, `permissions: {}`) sont visibles dans la capture de la Q9 :

![Q10 — actions épinglées par SHA et permissions: {}](captures/tp3/p2-q9-q10-workflow.png)

**`permissions: {}`** retire **tous les droits** du `GITHUB_TOKEN` par défaut. Chaque job doit ensuite demander explicitement ce dont il a besoin (`contents: read`, `packages: write`, `id-token: write`…). Une action compromise ne peut ainsi utiliser que les droits strictement nécessaires à son job.


### Question 11

_Quel job échoue, à quelle étape, avec quel message ? Les deux autres jobs ont-ils tourné ? Une image a-t-elle été publiée ? StayBook dev a-t-il changé ? Reliez ce message à la question 7._

![Q11 — premier push : le pipeline est rouge](captures/tp3/p2-q11-run-rouge-1.png)

Sur GitHub (onglet Actions du dépôt `staybook-src`), le run #3 est rouge : le premier job échoue, les deux suivants sont grisés :

![Q11 — GitHub Actions, run rouge](captures/tp3/p2-gh-2-run1-rouge.png)

**Le job `securite-code`** échoue, à l'étape « **Dockerfile — mauvaises configurations** », avec :
`DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user as argument`, puis `Process completed with exit code 1`. C'est exactement le problème relevé à la Q7 avec `trivy config` à la main : le conteneur tourne en root. L'étape suivante (secrets) a tourné et réussi, grâce à `if: !cancelled()`.

**Les deux autres jobs n'ont pas tourné** (`build-scan-push` et `update-gitops` sont « skipped ») : ils dépendent de `securite-code` via `needs:`.

**Aucune image n'a été publiée** : le job qui construit et pousse n'a même pas démarré. Je n'ai pas pu lister les versions du package ghcr.io (mon jeton GitHub n'a pas la portée `read:packages`), mais le résultat est le même : aucun commit `ci(dev)` n'est apparu dans `staybook-gitops`. **StayBook dev n'a donc pas changé**, il reste sur l'image précédente.


### Question 12

_Dans le `git diff` : quelle image de base remplace `nginx:1.27-alpine` ? Pourquoi le port passe-t-il de 80 à 8080 dans `nginx.conf` ? Pourquoi `USER 101` et non `USER nginx` ?_

![Q12 — le diff du Dockerfile non-root](captures/tp3/p2-q12-diff-non-root.png)

- **Image de base :** `nginxinc/nginx-unprivileged:1.27-alpine`, la variante officielle de nginx prévue pour tourner **sans privilèges**. La version de nginx ne change pas (1.27).
- **Port 8080 :** sous Linux, seul root peut ouvrir un port inférieur à 1024 (les ports « privilégiés »). Un nginx lancé par un utilisateur ordinaire ne peut pas écouter sur le 80 : il écoute sur 8080.
- **`USER 101` plutôt que `USER nginx` :** Kubernetes vérifie `runAsNonRoot` sur un **UID numérique**. Avec un nom, il devrait lire `/etc/passwd` dans l'image, ce qu'il ne fait pas : il refuserait le pod avec « image has non-numeric user (nginx), cannot verify user is non-root ». Un UID numérique est vérifiable directement.


### Question 13

_Le premier job passe. Où le pipeline s'arrête-t-il cette fois ? Combien de failles ? Le problème « root » et le problème « failles » étaient-ils liés ? Lequel se voit dans le Dockerfile, lequel ne se voit que dans l'image ?_

![Q13 — deuxième push : la barrière bloque l'image](captures/tp3/p2-q13-run-rouge-2.png)

Sur GitHub, le job 1 est vert, le job 2 rouge et le job 3 « annulé » (`CD — déclarer la nouvelle image`) :

![Q13 — GitHub Actions, run rouge à la barrière](captures/tp3/p2-gh-3-run2-rouge-barriere.png)

`securite-code` passe. Le pipeline s'arrête dans `build-scan-push`, à l'étape « **Scan de l'image — barrière** » : **78 failles** (75 HIGH et 3 CRITICAL) avec un correctif disponible. Le build local et le rapport SARIF ont fonctionné, mais la connexion à ghcr.io, le push, le SBOM et la signature sont sautés (`-`) : rien n'est publié, et `update-gitops` ne tourne pas.

**Les deux problèmes ne sont pas liés.** Être non-root (le `USER`) se voit **dans le Dockerfile**, par lecture : `trivy config` l'attrape avant même de construire. Les failles viennent du **contenu** de l'image de base (paquets Alpine, nginx 1.27) : le Dockerfile ne les montre pas, il faut **construire l'image et la scanner**. On peut avoir une image non-root pleine de failles, ou une image à jour qui tourne en root.


### Question 14

_Trois choses distinguent ce Dockerfile du précédent : la version, la variante `slim`, `apk upgrade`. À quoi sert chacune ? Laquelle réduira le nombre de failles futures ?_

![Q14 — le diff du Dockerfile à jour](captures/tp3/p2-q14-diff-a-jour.png)

![Q14 — troisième push : les trois jobs passent](captures/tp3/p2-q14-run-vert.png)

L'historique des runs sur GitHub : rouge, rouge, puis vert (les deux runs du 27 novembre sont ceux du TP 2) :

![Q14 — GitHub Actions, historique des runs](captures/tp3/p2-gh-1-actions-liste.png)

Le run vert, avec ses trois jobs et l'artefact `sbom-front-sha-2959ff4` :

![Q14 — GitHub Actions, run vert et artefact SBOM](captures/tp3/p2-gh-4-run3-vert-sbom.png)

La page du package `staybook-front` : la nouvelle image `sha-2959ff4`, et juste au-dessus un second objet `sha256-5e4ecad2…` : c'est la **signature** cosign, stockée dans le registre à côté de l'image :

![Q14 — package staybook-front sur ghcr.io](captures/tp3/p2-gh-6b-package-detail.png)

- **Version (nginx 1.31 au lieu de 1.27)** : corrige les failles déjà connues de l'ancienne version de nginx et de l'image de base qui va avec.
- **Variante `alpine-slim`** : image allégée, avec moins de paquets et de modules installés. Moins de code embarqué veut dire moins de composants dans lesquels des failles seront découvertes, c'est-à-dire une **surface d'attaque réduite**.
- **`apk upgrade`** : applique, au moment du build, les correctifs publiés depuis la construction de l'image de base. C'est un rattrapage ponctuel, valable pour aujourd'hui seulement.

**Celle qui réduit le plus les failles futures : la variante `slim`.** Ce qui n'est pas dans l'image ne peut pas avoir de faille demain. La mise à jour de la version et `apk upgrade` corrigent le présent. Les trois jobs passent : `securite-code`, `build-scan-push` et `update-gitops`.


### Question 15

_Qu'est-ce qu'un SBOM ? Téléchargez l'artefact et ouvrez-le : que contient-il ? Le jour où une faille critique est annoncée dans une bibliothèque (cherchez « Log4Shell », décembre 2021), à quelle question le SBOM de chaque image répond-il en quelques secondes ?_

![Q15 — le SBOM du front (CycloneDX)](captures/tp3/p2-q15-sbom.png)

Un **SBOM** (Software Bill of Materials) est l'**inventaire** de tout ce que contient une image : chaque composant avec son nom, sa version et son identifiant `purl`. C'est la liste d'ingrédients d'un produit.

Celui de `sbom-front-sha-2959ff4` est au format **CycloneDX 1.7** (JSON), avec **22 composants** : les paquets Alpine (`alpine-baselayout`, `apk-tools`, `alpine-keys`, …) et `nginx 1.31.7-r1`.

Le jour de **Log4Shell** (faille critique dans la bibliothèque Java log4j, décembre 2021), tout le monde s'est demandé : « **est-ce que j'utilise log4j, et dans quelles versions, dans lesquelles de mes images ?** » Avec un SBOM par image, on interroge les inventaires (un `grep` ou `jq`) et on a la réponse en quelques secondes, sans ré-ouvrir ni reconstruire chaque image.

Le rapport Trivy complet de l'image part aussi dans l'onglet **Security → Code scanning** du dépôt, qui affiche **0 Open et 236 Closed** : les 236 alertes du scan du deuxième push (3 critiques, 75 élevées, 109 moyennes, 49 faibles) sont toutes passées à l'état **fixed** après le troisième push, dont l'analyse ne contient plus aucun résultat :

![Q15 — onglet Security, Code scanning sur GitHub](captures/tp3/p2-gh-5-code-scanning-connecte.png)

Le même contenu lu avec l'API (`gh api`) : 3 critiques, 75 élevées, 109 moyennes et 49 faibles, toutes `fixed` :

![Q15 — alertes code scanning lues avec l'API](captures/tp3/p2-gh-5-code-scanning-api.png)


### Question 16

_Deux pods front coexistent. Lequel est prêt, lequel ne l'est pas, et pourquoi ? Pourquoi le site répond-il quand même ? Qu'est-ce que cela vous apprend sur le « contrat » entre une image et son manifest ?_

![Q16 — deux pods front en dev](captures/tp3/p2-q16-pods-front.png)

Le pod avec l'**ancienne** image (`sha-1a19972`) est **prêt** (1/1). Le pod avec la **nouvelle** image (`sha-2959ff4`) ne l'est pas (0/1). Sa sonde de readiness interroge le port 80, alors que le nouveau nginx écoute sur 8080 :

```
Warning  Unhealthy  Readiness probe failed: Get "http://10.244.0.38:80/": dial tcp 10.244.0.38:80: connect: connection refused
```

**Le site répond (200)** parce que le déploiement est une mise à jour progressive : Kubernetes garde l'ancien pod tant que le nouveau n'est pas prêt, et le Service n'envoie du trafic qu'aux pods prêts.

**Le contrat :** une image et son manifest sont liés (port d'écoute, utilisateur, chemin de santé). Si l'un change sans l'autre, le contrat est rompu et le déploiement ne se termine jamais. Ici, c'est la sonde de readiness et la mise à jour progressive qui ont évité une panne. Les deux fichiers doivent évoluer ensemble.


### Question 17

_Dans `40-front.yaml`, le port du Service (`port: 80`) n'a pas changé, seul `targetPort` passe à 8080. Pourquoi est-ce suffisant, et pourquoi est-ce préférable ? Que se serait-il passé en prod si l'on avait fusionné ce manifest sans promouvoir l'image dans la même pull request ?_

![Q17 — le diff de la pull request](captures/tp3/p2-q17-diff-pr.png)

![Q17 — après la fusion de la pull request](captures/tp3/p2-q17-apres-merge.png)

La pull request #2 sur GitHub, fusionnée, avec ses 2 fichiers modifiés :

![Q17 — la pull request #2 sur GitHub](captures/tp3/p2-gh-7-pull-request-2.png)

L'historique de `staybook-gitops` : le commit `ci(dev)` de la CI (`staybook-ci`), puis la fusion de la pull request :

![Q17 — historique du dépôt staybook-gitops](captures/tp3/p2-gh-8-commits-gitops.png)

Dans l'interface d'Argo CD, `staybook-prod` et `staybook-dev` sont Synced et Healthy (captures prises plus tard, à la fin de la partie 3 : on y voit donc aussi les commits de cette partie) :

![Q17 — Argo CD, staybook-prod](captures/tp3/p2-argocd-1-staybook-prod.png)

![Q17 — Argo CD, staybook-dev](captures/tp3/p2-argocd-2-staybook-dev.png)

**Suffisant :** le `port` est ce que voient les **clients** du Service (le NodePort, les autres pods). Le `targetPort` est le port du **conteneur** vers lequel le Service redirige. Changer `targetPort` suffit donc à suivre le nouveau port de nginx.

**Préférable :** le port 80 du Service est l'interface **stable** vers l'extérieur. Seul le détail interne change : aucun client, aucune configuration (gateway, NodePort, kind) n'a à être modifié.

**Sans promouvoir l'image en prod :** la prod tournait encore avec l'image `staybook-front:v1` (nginx root, port 80). Le manifest fusionné aurait envoyé le trafic du Service vers le port 8080, que cette image n'écoute pas : **connexion refusée, donc panne de la prod** (d'après le fonctionnement du Service, que je n'ai pas reproduit). Les nouveaux pods, eux, n'auraient jamais été prêts à cause de la sonde sur 8080. C'est pour cela que le changement de la base (dev et prod) et la promotion de l'image sont livrés **dans la même pull request**.

Après la fusion (PR #2), dev et prod tournent avec `sha-2959ff4` et répondent en 200.


### Question 18

_Quelles informations le fichier impose-t-il pour chaque faille ignorée, et pourquoi une date d'expiration ? Qui, dans une équipe, devrait avoir le droit de modifier ce fichier (indice : `CODEOWNERS`, TP 2 question 21) ? Quelle différence entre « ignorer une faille » et « accepter un risque » ?_

![Q18 — le fichier .trivyignore](captures/tp3/p2-q18-trivyignore.png)

**Pour chaque faille :** le fichier impose **qui a décidé et pourquoi** elle ne nous concerne pas (ou pourquoi on ne peut pas la corriger), en commentaire, et une **date d'expiration** (`exp:AAAA-MM-JJ`) sur la ligne de l'identifiant CVE.

**Pourquoi une date d'expiration :** une acceptation vaut pour un moment donné. Un correctif peut sortir, une exploitation peut être publiée, ou notre usage peut changer. Passé cette date, Trivy signale de nouveau la faille et la CI redevient rouge : on est **obligé de réexaminer** la décision, au lieu de laisser une exception s'oublier pour toujours.

**Qui peut modifier ce fichier :** pas n'importe quel développeur dont le pipeline est rouge. Il faut le protéger par un **`CODEOWNERS`** (revue obligatoire de l'équipe sécurité ou de la plateforme), avec la protection de branche vue au TP 2 (Q21). Sinon, la barrière peut être contournée par celui qu'elle gêne.

**Ignorer ou accepter un risque :** *ignorer* est un geste technique, qui fait taire l'outil. *Accepter un risque* est une **décision** prise par quelqu'un qui en a l'autorité, après avoir évalué l'impact et la probabilité, avec un responsable, des mesures de réduction éventuelles et une échéance. La ligne dans `.trivyignore` n'est que la trace technique de cette décision : sans la décision derrière, c'est juste une alerte cachée.


## Étape 3 — Un cluster qui sait dire non

### Question 19

_Quel est l'état de l'Application `kyverno` ? Recopiez les deux conditions. Qui refuse, et grâce à quel objet ? (Vous avez déjà vu ce refus : TP 2, question 20.) Pourquoi est-ce une bonne nouvelle que l'ajout d'un outil qui aura tous les droits sur l'admission demande une modification explicite ?_

![Q19 — l'Application kyverno est refusée](captures/tp3/p3-q19-kyverno-refuse.png)

L'Application `kyverno` est en **Sync Status Unknown** et **Health Status Unknown** : rien n'est déployé. Ses deux conditions :

```
InvalidSpecError: application destination server 'https://kubernetes.default.svc' and namespace 'kyverno' do not match any of the allowed destinations in project 'platform'
InvalidSpecError: application repo https://kyverno.github.io/kyverno is not permitted in project 'platform'
```

**Qui refuse :** **Argo CD**, grâce à l'objet **`AppProject` `platform`**, qui liste les dépôts sources (`sourceRepos`) et les destinations autorisées. Ni le dépôt Helm de Kyverno, ni le namespace `kyverno`, n'y figuraient. C'est le même mécanisme qu'à la Q20 du TP 2.

**Pourquoi c'est une bonne nouvelle :** Kyverno peut accepter, modifier ou refuser n'importe quel objet du cluster : il aura un pouvoir considérable. Qu'il ne puisse pas s'installer « par inadvertance », et qu'il faille une **modification explicite du projet**, relue en pull request, garantit que quelqu'un a décidé en connaissance de cause d'y faire confiance (ce dépôt, cette version, ce namespace). Un projet qui accepterait tout n'offrirait aucune protection.


### Question 20

_Dans `40-kyverno.yaml` : pourquoi `ServerSideApply=true` ? (Rappelez-vous `kubectl apply -k argocd-install --server-side`.) Combien de contrôleurs Kyverno installe-t-il, et que fait chacun d'après son nom ? Kyverno est maintenant sur le chemin de toutes les créations d'objets : que se passerait-il pour le cluster si ses pods étaient arrêtés ? Cherchez `failurePolicy` dans la documentation._

Après correction du projet `platform` (ajout du dépôt `https://kyverno.github.io/kyverno` et du namespace `kyverno`), l'Application passe **Synced / Healthy** (`Synced to 3.10.0`) en deux ou trois minutes :

![Q20 — Kyverno installé : pods et CRD](captures/tp3/p3-q20-kyverno-installe.png)

**`ServerSideApply=true` :** les CRD de Kyverno sont très volumineuses. Un `apply` classique (côté client) copie l'objet entier dans l'annotation `kubectl.kubernetes.io/last-applied-configuration`, limitée à 256 Ko : l'application échouerait. Avec le server-side apply, c'est l'API server qui suit les champs, sans cette annotation. C'est la raison de l'option `--server-side` utilisée pour installer Argo CD.

**Contrôleurs installés (4 permanents, plus une tâche ponctuelle `kyverno-migrate-resources`) :**
- **`admission-controller`** : le webhook d'admission, qui valide, modifie et vérifie les objets à leur création ;
- **`background-controller`** : traitements en arrière-plan sur ce qui existe déjà (règles de génération, mutation d'objets existants) ;
- **`cleanup-controller`** : exécute les règles de nettoyage (suppression d'objets selon des conditions) ;
- **`reports-controller`** : produit les rapports de conformité (`PolicyReport`).

**Si les pods Kyverno étaient arrêtés :** cela dépend de la `failurePolicy` des webhooks. Ici elle vaut **`Fail`** :

![Q20 — failurePolicy des webhooks de Kyverno](captures/tp3/p3-q20-failurepolicy.png)

Avec `Fail`, l'API server **refuse** toute requête que le webhook ne peut pas examiner (« fail closed »). Dès que des règles sont déployées, la création et la mise à jour des pods et des workloads dans `staybook-dev` et `staybook-prod` seraient donc bloquées : plus de déploiement, plus de remplacement d'un pod mort. Les pods déjà en cours d'exécution continueraient de tourner. Avec `Ignore`, ce serait l'inverse : le cluster resterait utilisable, mais sans aucun contrôle pendant la panne (« fail open »). C'est un compromis entre sécurité et disponibilité.


### Question 21

_Dans une règle, repérez : à quels objets elle s'applique (`matchConstraints`), dans quels namespaces, ce qu'elle vérifie (`validations`), et ce qu'elle fait en cas d'échec (`validationActions`). Dans quel langage sont écrites les expressions ? Pourquoi `kube-system`, `argocd` et `concierge` ne sont-ils pas concernés, et est-ce un choix défendable ?_

![Q21 — la règle disallow-latest-tag](captures/tp3/p3-q21-regle-latest.png)

Dans `disallow-latest-tag` :
- **Objets visés** (`matchConstraints.resourceRules`) : les **pods** (`resources: [pods]`), à la création et à la mise à jour ;
- **Namespaces** (`namespaceSelector`) : seulement `staybook-dev` et `staybook-prod` ;
- **Ce qu'elle vérifie** (`validations`) : deux expressions : chaque image porte un tag ou un digest (`contains(':') || contains('@')`), et aucune image ne se termine par `:latest`, chacune avec son `message` en français ;
- **En cas d'échec** (`validationActions`) : `[Audit]` au départ (on enregistre dans un rapport sans bloquer), `[Deny]` après la partie 3.6.

Les expressions sont écrites en **CEL** (Common Expression Language), le langage d'expression de Kubernetes. La règle active aussi `evaluation.background.enabled: true` pour évaluer ce qui tourne déjà.

**Pourquoi `kube-system`, `argocd` et `concierge` ne sont pas concernés :** parce que `namespaceSelector` ne liste que les deux namespaces StayBook. C'est défendable pour `kube-system` (composants système qui ont besoin de privilèges, qu'on ne veut surtout pas casser) et pour `argocd` (images tierces, que nous ne maîtrisons pas). C'est plus discutable pour `concierge` : ce sont nos propres déploiements, mais avec des images tierces (Ollama, Qdrant) dont Trivy a relevé le contexte de sécurité par défaut (Q7), qui autorise root. On a choisi de commencer par le périmètre qu'on contrôle, en élargissant ensuite. Ce n'est pas un état définitif.


### Question 22

_D'après les rapports : quelles règles échouent, sur quels objets, en dev et en prod ? Rien n'a été bloqué ni redémarré : à quoi sert alors le mode Audit ? Pourquoi une entreprise ne commence-t-elle jamais par le mode bloquant ?_

![Q22 — les rapports en mode Audit](captures/tp3/p3-q22-rapports.png)

Trois règles sont `READY: true`. D'après les rapports :
- **`disallow-latest-tag`** : aucune faute, tous les tags sont explicites ;
- **`require-requests-limits`** : échoue sur les **PostgreSQL** (2 pods et 2 StatefulSet par environnement), qui n'ont pas de `resources` ;
- **`require-run-as-nonroot`** : échoue sur **tous les pods** : 6 en dev (front, gateway, hotels, reservations et les 2 PostgreSQL) et 10 en prod.

**À quoi sert l'Audit :** à **mesurer l'écart** entre l'existant et les règles, sans rien casser : on voit ce qui est en faute, on prévoit les corrections et on vérifie qu'elles marchent avant d'interdire.

**Pourquoi jamais le mode bloquant d'abord :** les règles s'appliquent aussi aux mises à jour et aux remplacements de pods. Activées en `Deny` sur un cluster non conforme, elles refuseraient la recréation de pods existants : une panne de production causée par la règle elle-même. On commence en Audit, on corrige, puis on bloque.


### Question 23

_La règle `require-requests-limits` vise les pods, mais les rapports mentionnent aussi des `Deployment` et des `StatefulSet`. Cherchez « autogen » dans la documentation de Kyverno. Quel est l'intérêt de vérifier le Deployment plutôt que d'attendre le pod ?_

Les rapports listent des `Deployment`, des `ReplicaSet` et des `StatefulSet` (voir la capture de la Q22) : Kyverno **génère automatiquement** (`autogen`) des règles équivalentes pour les contrôleurs de pods à partir d'une règle écrite pour les pods.

![Q23 — les règles générées automatiquement (autogen)](captures/tp3/p3-q23-autogen.png)

La capture est prise après les corrections de la partie 3.5, c'est pourquoi les rapports y sont tous en `pass`. Elle montre les règles que Kyverno a générées (`cronjobs` et `defaults`, qui couvre `daemonsets`, `deployments`, `replicasets`, `statefulsets` et `jobs`), l'expression générée, qui lit `object.spec.template.spec.containers` au lieu de `object.spec.containers`, et l'autogen désactivé pour `require-run-as-nonroot`.

**L'intérêt :** un Deployment dont le modèle de pod viole la règle est refusé **dès sa création**, au moment du `kubectl apply` ou de la synchronisation d'Argo CD, avec un message clair pour la personne qui déploie. Si on attendait le pod, le Deployment serait accepté, et seul le ReplicaSet échouerait ensuite à créer ses pods, avec une erreur dans les événements, que personne ne regarde.

La règle `require-run-as-nonroot`, elle, désactive l'autogen (`controllers: []`) : c'est la plateforme qui pose ces réglages sur le **pod** (règle de mutation suivante), pas dans les Deployments.


### Question 24

_Le nouveau pod ne démarre pas : recopiez le message. Qui refuse : Kyverno, Argo CD ou le kubelet ? Comparez le `securityContext` du pod et celui du Deployment : qui l'a ajouté, et où ? Le site répond-il encore, et pourquoi ?_

![Q24 — la règle de mutation et le nouveau pod en erreur](captures/tp3/p3-q24-mutation.png)

![Q24 — message du kubelet et securityContext du pod](captures/tp3/p3-q24-message-et-securitycontext.png)

Après `rollout restart`, le nouveau pod du gateway est en **`CreateContainerConfigError`** :

```
Error: container has runAsNonRoot and image will run as root (pod: "gateway-ccb7dc896-59r98_staybook-dev(…)", container: gateway)
```

**Qui refuse :** le **kubelet**, au démarrage du conteneur. Ni Kyverno (qui a accepté et même modifié le pod) ni Argo CD (qui n'intervient pas à ce niveau). Le kubelet constate que l'image `staybook-gateway:v1` tournerait en root alors que `runAsNonRoot: true` est demandé.

**Qui a ajouté le `securityContext` :** la **mutation Kyverno `harden-pods`**, à l'admission, **sur le pod** : `runAsNonRoot: true` et `seccompProfile: RuntimeDefault` au niveau du pod, `allowPrivilegeEscalation: false` sur le conteneur. Celui du **Deployment** est resté vide (`{}`) : Argo CD ne voit donc aucun écart avec Git.

**Le site répond encore** (`/api/hotels` renvoie 200) : l'ancien pod, déjà prêt, reste en service tant que le nouveau n'est pas prêt (mise à jour progressive).


### Question 25

_La plateforme peut imposer « pas de root ». Peut-elle faire en sorte que votre image fonctionne sans root ? À qui revient ce travail ? Formulez le partage des responsabilités entre l'équipe plateforme et les développeurs._

**Non.** La plateforme peut **exiger** et **poser** des réglages (`runAsNonRoot`, pas d'élévation de privilèges), mais pas **rendre l'application compatible** : un utilisateur non privilégié dans l'image, des fichiers lisibles par cet utilisateur, un port supérieur à 1024, des dossiers en écriture. Ce travail revient aux **développeurs**, dans le Dockerfile. L'exemple du gateway le montre : la mutation ajoute la contrainte, mais l'image `v1` ne peut pas la satisfaire.

**Partage :**
- **Plateforme** : fixe les garde-fous (règles Kyverno), pose les réglages par défaut, publie des messages d'erreur clairs et mesure la conformité ;
- **Développeurs** : livrent des images et des manifests conformes (`USER` numérique, port 8080, ressources déclarées) et corrigent ce que les rapports remontent.


## Partie 3.5 — Des images qui tournent sans root

![Argo CD — liste des Applications avec Kyverno et policies](captures/tp3/p3-argocd-1-applications.png)

![Argo CD — l'Application kyverno](captures/tp3/p3-argocd-2-kyverno.png)

### Question 26

_Le push dans `staybook-src` n'a déclenché aucun pipeline : pourquoi ? (Relisez le bloc `on:` du workflow.) Les images v2 des services Node ont donc été construites sur votre machine, sans scan : est-ce satisfaisant ? Que faudrait-il ajouter pour que ces quatre services aient le même traitement que le front ?_

![Q26 — le diff du Dockerfile du gateway](captures/tp3/p3-q26-diff-gateway.png)

![Q26 — aucun pipeline déclenché par le push](captures/tp3/p3-q26-pas-de-pipeline.png)

Sur GitHub, l'onglet Actions de `staybook-src` n'a pas de nouveau run (toujours 5 runs, dont les trois de la partie 2) :

![Q26 — GitHub Actions : aucun nouveau run](captures/tp3/p3-gh-1-actions-sans-nouveau-run.png)

Le commit « fix: services Node en non-root » est bien en haut de l'historique, sans coche ni croix de pipeline à côté, contrairement aux trois commits du front :

![Q26 — historique de staybook-src](captures/tp3/p3-gh-2-commits-src.png)

Le bloc `on: push` du workflow est limité par `paths:` à `front/**`, `.trivyignore` et au fichier du workflow. Mes modifications portaient sur `gateway/`, `hotels-service/`, `reservations-service/` et `rag-service/` : aucun chemin ne correspond, le workflow ne démarre pas (la liste des runs n'a pas changé).

**Ce n'est pas satisfaisant :** les images `v2` sont construites sur ma machine et chargées directement dans kind. Elles n'ont eu ni scan Trivy, ni SBOM, ni signature, et personne ne peut vérifier d'où elles viennent ni les reconstruire à l'identique.

**Pour leur donner le même traitement :** un workflow à **matrice** (`strategy.matrix.service`) sur les quatre services, avec un filtre `paths` pour chacun ; construire, scanner, publier, générer le SBOM et signer comme pour le front, puis écrire les tags dans le dépôt GitOps. Au préalable, commiter un `package-lock.json` et remplacer `npm install` par `npm ci` (voir la Q8).


### Question 27

_Dans le manifest PostgreSQL, trois choses ont changé : `runAsUser: 70`, la variable `PGDATA`, le bloc `resources`. À quoi sert chacune ? PostgreSQL a redémarré avec un nouveau répertoire de données : que sont devenues les réservations que vous aviez pu créer ? Qu'aurait-il fallu faire sur une vraie base ?_

![Q27 — le diff du manifest PostgreSQL](captures/tp3/p3-q27-diff-postgres.png)

![Q27 — pods non-root, rapports vides](captures/tp3/p3-q27-pods-nonroot.png)

- **`runAsUser: 70`** (avec `runAsGroup` et `fsGroup`) : PostgreSQL démarre **directement** sous l'utilisateur `postgres` (UID 70 dans l'image Alpine). Normalement l'image démarre en root puis abandonne ses droits : cela n'est plus permis. `fsGroup` donne au groupe 70 l'accès au volume.
- **`PGDATA`** : le répertoire de données devient un **sous-dossier** du volume (`…/data/pgdata`) que l'utilisateur `postgres` peut créer lui-même. La racine du volume appartient à root et `initdb` exige un dossier vide qui lui appartienne.
- **`resources`** : requests et limits que la règle `require-requests-limits` exige. Les requests aident le scheduler à placer le pod ; la limite mémoire empêche une base de dévorer celle du nœud.

Après le redéploiement, les pods tournent bien en non-root (`uid=1000(node)` pour le gateway, `uid=70(postgres)` pour PostgreSQL), et le rapport en échec est vide (seul l'en-tête s'affiche).

**Les réservations :** avec un nouveau `PGDATA`, PostgreSQL repart d'une base **vide** : les anciennes données restent sur le volume, mais dans l'ancien emplacement, que la base ne lit plus. Dans mon cluster, recréé en partie 0, il n'y en avait pas encore : rien n'a été perdu ici. Sur une vraie base, il faudrait **sauvegarder** (`pg_dump`) avant, puis restaurer dans le nouvel emplacement, ou déplacer les fichiers dans `pgdata` avec les bons propriétaires (via un `initContainer` ou une tâche de migration), et tester sur une copie.

Après la mutation, les pods front ont été redémarrés, car ils avaient été créés avant elle.


## Partie 3.6 — Interdire

### Question 28

_Pour chacune des trois commandes : acceptée ou refusée, par quelle(s) règle(s), avec quel message ? Pourquoi la troisième passe-t-elle ? Les messages sont en français et disent quoi faire : qui les a écrits, et pourquoi est-ce important pour celui qui reçoit le refus ?_

![Argo CD — l'Application policies en mode Deny](captures/tp3/p3-argocd-3-policies.png)

![Q28 — les trois règles en Deny et les trois commandes](captures/tp3/p3-q28-deny.png)

1. `kubectl -n staybook-dev run test-latest --image=nginx:latest` : **refusée**, par **deux règles** : `require-requests-limits` (« Chaque conteneur doit déclarer resources.requests.cpu et resources.requests.memory. ») et `disallow-latest-tag` (« Le tag « latest » est interdit : donnez une version précise. ») ;
2. `kubectl -n staybook-dev create deployment test-sans-limites --image=nginx:1.31` : **refusée**, par `require-requests-limits` (même message) : le tag est correct, mais il n'y a pas de `resources`. La règle s'applique au Deployment grâce à l'autogen ;
3. `kubectl -n default run test-ailleurs --image=nginx:latest` : **acceptée**.

**Pourquoi la troisième passe :** les règles ne visent que `staybook-dev` et `staybook-prod` (`namespaceSelector`) ; `default` est hors périmètre. Je l'ai supprimée juste après.

**Qui a écrit les messages :** l'auteur de la règle, c'est-à-dire l'équipe plateforme, dans le champ `message:` de chaque validation du fichier YAML. C'est important pour celui qui reçoit le refus : le message lui dit **ce qui ne va pas et quoi faire** (« donnez une version précise ») au lieu d'une erreur technique. Il peut corriger tout seul, sans ouvrir de ticket.


### Question 29

_Kubernetes propose lui-même deux mécanismes proches : Pod Security Admission (un label sur le namespace) et ValidatingAdmissionPolicy. Cherchez ce que fait chacun. Qu'apporte Kyverno en plus (au moins trois choses vues dans cette partie) ?_

- **Pod Security Admission (PSA)** : un mécanisme intégré, activé par un **label sur le namespace**, qui applique l'un des trois profils fixes des Pod Security Standards (`privileged`, `baseline`, `restricted`) en mode `enforce`, `audit` ou `warn`. Il ne porte que sur les pods et n'est pas personnalisable.
- **ValidatingAdmissionPolicy** : des règles de **validation** écrites en CEL, intégrées à l'API server (sans webhook). Elles peuvent refuser, mais pas modifier un objet.

**Ce qu'apporte Kyverno, vu dans cette partie :**
1. la **mutation** : `harden-pods` ajoute le `securityContext` sans que les développeurs aient à l'écrire ;
2. les **rapports de conformité** (`PolicyReport`) et l'évaluation en arrière-plan de l'existant, qui rendent possible la progression Audit puis Deny ;
3. l'**autogen** : une règle écrite pour les pods vaut aussi pour les Deployment et StatefulSet ;
4. des **messages personnalisés** en français, qui disent quoi faire ;
5. la **vérification des signatures d'images** (partie 5), que ni PSA ni ValidatingAdmissionPolicy ne savent faire ;
6. des règles gérées comme du code (YAML dans Git, déployé par Argo CD).


Historique des commits de `staybook-gitops` à la fin de la partie 3 (Kyverno, règles, mutation, services durcis, mode Deny) :

![Partie 3 — historique de staybook-gitops sur GitHub](captures/tp3/p3-gh-3-commits-gitops.png)


## Partie 4 — Les mêmes règles, avant le cluster

### Question 30

_Quelles sont les trois vérifications du workflow ? La deuxième exécute Kyverno sans cluster : sur quels fichiers, produits comment ? Pourquoi est-il essentiel que ce soient les fichiers du dossier `policies/` du dépôt, et non une copie ?_

![Q30 — le workflow policy-check et son premier run](captures/tp3/p4-q30-policy-check-vert.png)

![Q30 — le journal des trois vérifications](captures/tp3/p4-q30-journal-des-3-verifications.png)

![Q30 — GitHub Actions, run vert sur main](captures/tp3/p4-q30-gh-actions-policy-check.png)

Le workflow `policy-check` s'exécute à chaque pull request, à chaque push sur `main` et à la demande. Son unique job enchaîne trois vérifications :
1. **Rendu Kustomize** de `overlays/dev` et `overlays/prod` (`kubectl kustomize`) : un YAML cassé ou un patch invalide arrête le contrôle ici. On obtient 16 objets pour chaque environnement ;
2. **Règles Kyverno hors ligne** : `kyverno apply` (conteneur `kyverno-cli` v1.20.0) rejoue les règles sur les manifests rendus. Résultat sur la branche principale : « Applying 4 policy rule(s) to 16 resource(s)… **pass: 12, fail: 0** » pour chaque environnement ;
3. **Trivy** (`trivy config --severity HIGH,CRITICAL rendu/`) : recherche les mauvaises configurations dans les manifests rendus. Cette étape est **informative** : elle n'a pas de code de sortie bloquant.

**Fichiers de la deuxième vérification :** les **manifests rendus par Kustomize** à l'étape 1 (`rendu/dev.yaml` et `rendu/prod.yaml`), c'est-à-dire ce qu'Argo CD enverrait réellement au cluster. Les règles viennent du dossier `policies/` du dépôt, en excluant les `ImageValidatingPolicy` (la vérification de signature a besoin du registre et reste le travail du cluster).

**Pourquoi `policies/` du dépôt et pas une copie :** c'est la **source de vérité**, celle qu'Argo CD déploie dans le cluster. Une copie finirait par diverger : la CI validerait avec d'anciennes règles, et un manifest accepté en pull request pourrait être refusé par le cluster, ou l'inverse. Avec les mêmes fichiers, « vert en pull request » veut dire « accepté par le cluster ». Une pull request qui modifie une règle est aussi contrôlée avec sa propre version de la règle : il faut donc protéger `policies/` par une revue obligatoire (voir la Q32).


### Question 31

_Quel message affiche le contrôle, pour quel objet ? À quel moment cette erreur aurait-elle été détectée au TP 2 ? Et en partie 3.6 de ce TP ? Classez les trois moments du plus coûteux au moins coûteux. C'est ce qu'on appelle shift left : expliquez l'expression._

![Q31 — la promotion latest : le diff et le contrôle rouge](captures/tp3/p4-q31-controle-rouge.png)

![Q31 — la pull request #3 sur GitHub](captures/tp3/p4-q31-gh-pr3-controle-rouge.png)

Le contrôle de la pull request #3 (`promote(prod): front latest`) est **rouge**. Le rendu de dev passe (« pass: 12, fail: 0 ») mais celui de prod échoue :

```
policy disallow-latest-tag -> resource staybook-prod/Deployment/front failed:
1 - validation Le tag « latest » est interdit : donnez une version précise.
pass: 11, fail: 1, warn: 0, error: 0, skip: 0
```

L'objet fautif est le **Deployment `front` de `staybook-prod`** (la règle s'applique au Deployment grâce à l'autogen). L'étape se termine avec le code de sortie 1.

**Quand l'erreur aurait été détectée :**
- **Au TP 2 :** par aucun contrôle automatique. La modification aurait été fusionnée puis déployée par Argo CD, et l'erreur ne se serait vue qu'en production (l'image `latest` n'existe pas dans notre registre, donc le nouveau déploiement n'aurait pas abouti) ;
- **En partie 3.6 :** après la fusion, quand Argo CD tente de synchroniser : Kyverno **refuse** l'objet, le cluster est protégé, mais le dépôt est déjà faux et la synchronisation reste en échec ;
- **Dans la pull request :** avant la fusion, le dépôt n'est jamais devenu faux.

**Du plus coûteux au moins coûteux :** TP 2 (en production, sans filet) > partie 3.6 (dans le cluster, après la fusion) > pull request (avant la fusion).

**Shift left :** « décaler vers la gauche » : déplacer les contrôles le plus tôt possible dans la chaîne de livraison (si on la dessine de gauche à droite : code, pull request, build, cluster, production). Plus une erreur est trouvée tôt, moins elle coûte à corriger : le retour est immédiat, avant que quiconque en dépende.


### Question 32

_Le contrôle est rouge, mais le bouton Merge reste cliquable. Quel réglage GitHub le rend bloquant (indice : branch protection, required status checks) ? Avec les réponses aux questions 21 et 34 du TP 2, listez tout ce qu'il faudrait activer sur la branche `main` de ce dépôt pour qu'aucun changement n'arrive en prod sans relecture ni contrôle._

![Q32 — contrôle en échec, mais le bouton Merge reste actif](captures/tp3/p4-q32-pr3-merge-cliquable.png)

Sur la pull request #3, GitHub affiche « All checks have failed » (le contrôle `policy-check` échoue après 12 s), et pourtant le bouton **Merge pull request** reste cliquable. Les réglages de protection de branche du dépôt sont d'ailleurs vides : aucune règle n'est listée.

![Q32 — réglages de protection de branche de staybook-gitops](captures/tp3/p4-q32-protection-de-branche.png)

Un contrôle rouge n'est qu'une information tant que rien ne l'oblige. Le réglage qui le rend bloquant est la **protection de branche** (ou un *ruleset*) sur `main`, avec **« Require status checks to pass before merging »** : on y sélectionne le contrôle `Rendu Kustomize, règles Kyverno, scan Trivy`. Le bouton Merge est alors désactivé tant qu'il n'est pas vert.

**Ce qu'il faudrait activer sur `main` :**
1. **Pull request obligatoire** avant toute fusion, donc pas de push direct ;
2. **Au moins une approbation**, avec invalidation des approbations quand de nouveaux commits arrivent ;
3. **Contrôle `policy-check` obligatoire** (required status check), avec « branche à jour avant fusion » ;
4. **`CODEOWNERS`** sur `overlays/prod/` pour que les responsables de la prod approuvent (TP 2, Q21 et Q34), avec « Require review from Code Owners » ;
5. **`CODEOWNERS` aussi sur `policies/` et `.github/workflows/`** : la pull request est contrôlée avec ses propres règles, donc quelqu'un pourrait affaiblir la règle et le workflow dans la même pull request pour la faire passer ;
6. **Une exception pour la CI** : le compte `staybook-ci` doit pouvoir pousser sur `main` seulement pour `overlays/dev` (liste de contournement ou pull request fusionnée automatiquement), pas pour la prod ;
7. **Pas de force-push ni de suppression** de `main`, et **appliquer ces règles aussi aux administrateurs** (sinon n'importe quel propriétaire du dépôt peut contourner).

Je n'ai pas activé ces réglages sur le dépôt : ils ne sont pas demandés par le sujet, et la CI doit pouvoir continuer à pousser en dev.

Comme demandé, la pull request #3 a été **fermée sans être fusionnée** et la branche `test-latest` supprimée (en local et sur GitHub). `main` est resté inchangé : `overlays/prod` garde `newTag: sha-2959ff4`.

![Q32 — la pull request #3 fermée sans fusion](captures/tp3/p4-q32-gh-pr3-fermee.png)
