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
