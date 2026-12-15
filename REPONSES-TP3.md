# Réponses — TP 3 : StayBook sécurisé (Trivy, Kyverno, Argo CD)

**Nom(s) :** Joseph Baert  
**Dépôt GitHub :** https://github.com/Sephoyo/staybook-gitops  

Les captures montrent les sorties réelles des commandes (dossier [`captures/tp3/`](captures/tp3/)). Chaque réponse tient en 3 lignes maximum.

## Étape 1 — Repartir, et payer une dette du TP 2

### Question 1

**État :** `staybook-dev` et `staybook-prod` sont OutOfSync / Degraded ; chaque SealedSecret affiche `no key could decrypt secret (POSTGRES_DB, POSTGRES_PASSWORD, POSTGRES_USER)`.  
**Ce qui manque :** la clé privée de l'ancien contrôleur Sealed Secrets : le nouveau cluster a généré une autre paire de clés, et les secrets du dépôt sont chiffrés avec l'ancienne clé publique.  
**Personne ne peut la recréer** : c'est le principe du chiffrement asymétrique (la clé privée ne se déduit pas de la publique), il faut rechiffrer les secrets.

![Q1 — état après reconstruction du cluster](captures/tp3/p0-q1-etat-apres-reconstruction.png)

### Question 2

La dernière partie du script **sauvegarde la clé privée** du contrôleur (`kubectl get secret -l sealedsecrets.bitnami.com/sealed-secrets-key`), ce qu'on n'avait pas fait au TP 2.  
Elle est écrite dans `~/sealed-secrets-cle-privee-AAAAMMJJ-HHMM.yaml` (droits `600`), **hors du dépôt** : elle déchiffre tous les secrets, et même supprimée elle resterait dans l'historique Git public.  
**En entreprise :** dans un coffre à secrets (Vault, gestionnaire du cloud), à accès restreint et tracé, avec une copie chiffrée hors du poste d'un seul administrateur.

![Q2 — script de rechiffrement et sauvegarde de la clé](captures/tp3/p0-q2-reseal-script.png)

### Question 3

L'opération de `staybook-dev` attendait `waiting for healthy state of apps/StatefulSet/postgres-hotels and 1 more resources` : avec les sync waves, la vague suivante ne part que quand les bases sont saines, or elles restaient en `ContainerCreating` faute de secrets.  
Un nouveau commit ne suffit pas : l'opération en cours continue d'attendre sa révision, il faut `argocd app terminate-op` pour repartir de zéro (apps revenues Synced / Healthy en ~1 min).  
En production, taper les commandes prend quelques secondes ; le temps perdu est celui de **comprendre**, car rien n'est en erreur, l'application reste juste « Progressing ».

![Q3 — l'opération de sync en attente](captures/tp3/p0-q3-sync-bloquee.png)

![Q3 — après terminate-op](captures/tp3/p0-q3-deblocage.png)

Vérification dans l'interface Argo CD (fin de la partie 0) : les 5 Applications sont Synced / Healthy.

![Argo CD — liste des Applications](captures/tp3/p0-argocd-1-applications.png)

![Argo CD — staybook-dev](captures/tp3/p0-argocd-2-staybook-dev.png)

![Argo CD — staybook-prod](captures/tp3/p0-argocd-3-staybook-prod.png)

![Argo CD — root](captures/tp3/p0-argocd-4-root.png)

## Étape 2 — Regarder ce qu'on livre

### Question 4

Trivy 0.77.0 trouve **238 failles** dans `staybook-front:v1` : **3 CRITICAL, 77 HIGH, 109 MEDIUM, 49 LOW** (chiffres du 15 décembre 2026).  
**Installed Version** = version du paquet dans l'image ; **Fixed Version** = première version corrigée ; **Status** = `fixed` si un correctif existe, `affected` sinon.  
Elles viennent du `FROM nginx:1.27-alpine` : tout le système (Alpine 3.21.3, busybox, OpenSSL, nginx) est hérité de l'image de base, nous n'ajoutons que `nginx.conf` et le site.

![Q4 — scan de staybook-front:v1](captures/tp3/p1-q4-front-resume.png)

### Question 5

`--ignore-unfixed` masque les failles **sans correctif disponible** ; ici il ne change rien (80 HIGH+CRITICAL avec ou sans), car elles ont toutes un correctif.  
Raisonnable pour un pipeline bloquant : on ne peut pas faire passer une barrière sur une faille impossible à corriger, elle serait contournée à terme.  
On ne bloque pas sur MEDIUM/LOW (109 et 49 ici) : trop nombreuses et peu exploitables, un pipeline toujours rouge fait ignorer les vraies alertes.

![Q5 — avec et sans --ignore-unfixed](captures/tp3/p1-q5-ignore-unfixed.png)

### Question 6

**`alpine`** = paquets système installés avec `apk` (14 HIGH) : ils dépendent du `FROM node:20-alpine`.  
**`node-pkg`** = paquets Node trouvés via les `package.json` : nos dépendances (`app/node_modules`, aucune faille HIGH) dépendent de notre `package.json`.  
Mais les 37 failles node-pkg (35 HIGH, 2 CRITICAL) sont dans **npm**, livré avec l'image Node : elles dépendent donc aussi du `FROM`, aucune ne vient de notre `package.json`.

![Q6 — cibles du scan du gateway](captures/tp3/p1-q6-gateway-cibles.png)

### Question 7

Trivy signale **DS-0002 (HIGH)** : aucune instruction `USER` non-root, le conteneur tourne en root ; et **DS-0026 (LOW)** : pas de `HEALTHCHECK`.  
Root reste risqué malgré l'isolation : le conteneur partage le **noyau de l'hôte**, et une évasion (faille noyau/runtime, volume, capacité en trop) donnerait **root sur l'hôte**.  
Sur les manifests, Trivy relève aussi KSV-0014 (système de fichiers non en lecture seule) et KSV-0118 (contexte de sécurité par défaut, root autorisé).

![Q7 — trivy config sur le Dockerfile du front](captures/tp3/p1-q7-trivy-config-dockerfile.png)

![Q7 — trivy config sur les manifests de base/](captures/tp3/p1-q7-trivy-config-manifests.png)

### Question 8

Trivy lit le **`package-lock.json`** (versions exactes) ; le `package.json` ne donne que des fourchettes (`^4.18.0`).  
Il n'existe **pas** dans `gateway/` (ni nulle part dans le projet) : Trivy n'a rien à analyser, « aucune faille » ne prouve donc rien.  
Sans lockfile, `npm install` résout les versions au jour du build : builds non reproductibles et non auditables ; il faut commiter le lockfile et utiliser `npm ci`.

![Q8 — pas de package-lock.json dans gateway/](captures/tp3/p1-q8-lockfile.png)

### Question 9

**`securite-code`** vérifie avant le build (`trivy config` du Dockerfile, `trivy fs` des secrets) ; **`build-scan-push`** construit, scanne (barrière HIGH/CRITICAL), publie, génère le SBOM et signe ; **`update-gitops`** écrit le nouveau tag dans `overlays/dev`.  
Le premier build est en **`load: true`** (image seulement dans le Docker local du runner) et la barrière `--exit-code 1` précède la connexion à ghcr.io et le build `push: true`.  
Une étape en échec arrête le job, et `needs:` empêche les jobs suivants de démarrer : une image qui échoue au scan n'atteint jamais ghcr.io.

![Q9 et Q10 — workflow du TP 2 et du TP 3](captures/tp3/p2-q9-q10-workflow.png)

### Question 10

Un **tag Git** est une étiquette **mobile** vers un commit : quiconque a l'écriture sur le dépôt de l'action (ou vole un compte) peut la déplacer. En mars 2025, les tags de `tj-actions/changed-files` ont été repointés vers un code malveillant qui affichait les secrets dans les logs.  
Un **SHA** est le hachage du contenu : impossible à déplacer, donc le code exécuté reste celui qu'on a relu (`# v7.0.1` n'est qu'un commentaire pour les humains).  
**`permissions: {}`** retire tous les droits du `GITHUB_TOKEN` : chaque job demande uniquement ce qu'il lui faut, une action compromise a des droits minimaux.

![Q10 — actions épinglées par SHA et permissions: {}](captures/tp3/p2-q9-q10-workflow.png)

### Question 11

Le job **`securite-code`** échoue à l'étape « Dockerfile — mauvaises configurations » : `DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user`, soit le problème vu à la Q7.  
Les deux autres jobs n'ont **pas tourné** (skipped, `needs:`), **aucune image n'a été publiée** et `staybook-dev` n'a pas changé (aucun commit `ci(dev)`).  
Le run est visible sur GitHub (Actions), avec les deux jobs suivants grisés.

![Q11 — premier push : pipeline rouge](captures/tp3/p2-q11-run-rouge-1.png)

![Q11 — GitHub Actions, run rouge](captures/tp3/p2-gh-2-run1-rouge.png)

### Question 12

Image de base : **`nginxinc/nginx-unprivileged:1.27-alpine`**, la variante officielle de nginx prévue pour tourner sans privilèges.  
Port **8080** : seul root peut ouvrir un port inférieur à 1024, un nginx non-root ne peut pas écouter sur le 80.  
**`USER 101`** et non `USER nginx` : Kubernetes ne peut vérifier `runAsNonRoot` que sur un UID **numérique** (sinon « image has non-numeric user »).

![Q12 — diff du Dockerfile non-root](captures/tp3/p2-q12-diff-non-root.png)

### Question 13

`securite-code` passe ; le pipeline s'arrête dans `build-scan-push`, à l'étape « Scan de l'image — barrière » : **78 failles** (75 HIGH, 3 CRITICAL) corrigeables ; push, SBOM et signature sautés, rien n'est publié.  
Les deux problèmes **ne sont pas liés** : être non-root se voit dans le Dockerfile (`trivy config` avant build), tandis que les failles viennent du contenu de l'image de base et ne se voient qu'en **construisant et scannant l'image**.

![Q13 — barrière qui bloque l'image](captures/tp3/p2-q13-run-rouge-2.png)

![Q13 — GitHub Actions, run rouge à la barrière](captures/tp3/p2-gh-3-run2-rouge-barriere.png)

### Question 14

**Version** (nginx 1.31) : corrige les failles connues de l'ancienne ; **`slim`** : moins de paquets et de modules, donc surface d'attaque réduite ; **`apk upgrade`** : rattrape au build les correctifs publiés depuis l'image de base.  
Celle qui réduit le plus les failles **futures** est la variante `slim` : ce qui n'est pas dans l'image ne peut pas avoir de faille demain (les deux autres ne corrigent que le présent).  
Résultat : run vert (3 jobs), artefact SBOM, et image `sha-2959ff4` signée (objet `sha256-5e4ecad2…` sur ghcr.io).

![Q14 — diff du Dockerfile à jour](captures/tp3/p2-q14-diff-a-jour.png)

![Q14 — troisième push : trois jobs verts](captures/tp3/p2-q14-run-vert.png)

![Q14 — historique des runs](captures/tp3/p2-gh-1-actions-liste.png)

![Q14 — run vert et artefact SBOM](captures/tp3/p2-gh-4-run3-vert-sbom.png)

![Q14 — package staybook-front sur ghcr.io](captures/tp3/p2-gh-6b-package-detail.png)

### Question 15

Un **SBOM** est l'inventaire de tous les composants d'une image (nom, version, `purl`) ; celui du front est au format **CycloneDX 1.7**, avec **22 composants** (paquets Alpine et `nginx 1.31.7-r1`).  
Le jour de Log4Shell, il répond en quelques secondes à « **est-ce que j'utilise log4j, et dans quelle version, dans quelles images ?** », sans rouvrir ni reconstruire chaque image.  
Le rapport Trivy est aussi dans Security → Code scanning : **0 Open, 236 Closed** (toutes `fixed` après le troisième push).

![Q15 — SBOM du front (CycloneDX)](captures/tp3/p2-q15-sbom.png)

![Q15 — onglet Security, Code scanning](captures/tp3/p2-gh-5-code-scanning-connecte.png)

![Q15 — alertes lues avec l'API](captures/tp3/p2-gh-5-code-scanning-api.png)

### Question 16

Le pod de l'**ancienne** image (`sha-1a19972`) est prêt (1/1) ; celui de la **nouvelle** (`sha-2959ff4`) ne l'est pas (0/1) : sa sonde de readiness interroge le port 80 alors que nginx écoute sur 8080 (`connection refused`).  
Le site répond (200) car la mise à jour est progressive : l'ancien pod reste en service et le Service n'envoie du trafic qu'aux pods prêts.  
Le **contrat** image/manifest (port, utilisateur, sondes) doit évoluer ensemble : s'il est rompu, le déploiement ne se termine jamais.

![Q16 — deux pods front en dev](captures/tp3/p2-q16-pods-front.png)

### Question 17

Le `port` est ce que voient les clients du Service, le `targetPort` est celui du conteneur : changer `targetPort` suffit, et c'est préférable car l'interface (port 80) reste stable pour tous les clients.  
Sans promotion de l'image dans la même PR, la prod (image `v1`, port 80) aurait reçu le trafic sur 8080 : **connexion refusée, donc panne** (déduit du fonctionnement du Service, non reproduit).  
PR #2 fusionnée : dev et prod tournent en `sha-2959ff4` et répondent en 200 (captures Argo CD prises plus tard, à la fin de la partie 3).

![Q17 — diff de la pull request](captures/tp3/p2-q17-diff-pr.png)

![Q17 — après la fusion](captures/tp3/p2-q17-apres-merge.png)

![Q17 — pull request #2](captures/tp3/p2-gh-7-pull-request-2.png)

![Q17 — historique de staybook-gitops](captures/tp3/p2-gh-8-commits-gitops.png)

![Q17 — Argo CD, staybook-prod](captures/tp3/p2-argocd-1-staybook-prod.png)

![Q17 — Argo CD, staybook-dev](captures/tp3/p2-argocd-2-staybook-dev.png)

### Question 18

Pour chaque faille ignorée : **qui a décidé et pourquoi** (commentaire) et une **date d'expiration** (`exp:AAAA-MM-JJ`) : passé ce jour, Trivy resignale la faille et la CI redevient rouge, on doit réexaminer.  
Seule l'équipe sécurité/plateforme devrait pouvoir le modifier, via **`CODEOWNERS`** et protection de branche (TP 2, Q21), sinon la barrière est contournée par celui qu'elle gêne.  
*Ignorer* = geste technique qui fait taire l'outil ; *accepter un risque* = décision d'un responsable après évaluation, que la ligne `.trivyignore` ne fait que tracer.

![Q18 — fichier .trivyignore](captures/tp3/p2-q18-trivyignore.png)

## Étape 3 — Un cluster qui sait dire non

### Question 19

L'Application `kyverno` est en Sync/Health **Unknown** avec deux `InvalidSpecError` : namespace `kyverno` hors destinations autorisées, et dépôt `https://kyverno.github.io/kyverno` non permis dans le projet `platform`.  
C'est **Argo CD** qui refuse, grâce à l'objet **`AppProject` `platform`** (`sourceRepos`, `destinations`), comme à la Q20 du TP 2.  
C'est une bonne nouvelle : un outil qui aura tous les droits sur l'admission ne doit pas s'installer par inadvertance, il faut une modification explicite relue en PR.

![Q19 — l'Application kyverno est refusée](captures/tp3/p3-q19-kyverno-refuse.png)

### Question 20

**`ServerSideApply=true`** : les CRD de Kyverno dépassent la limite de 256 Ko de l'annotation `last-applied-configuration` d'un apply classique (même raison que `--server-side` pour Argo CD).  
**4 contrôleurs** : `admission` (valide/modifie à la création), `background` (traite l'existant), `cleanup` (règles de nettoyage), `reports` (PolicyReport) ; plus la tâche `kyverno-migrate-resources`.  
Si ses pods s'arrêtent, la `failurePolicy` des webhooks vaut **`Fail`** : l'API server refuse les créations qu'il ne peut pas examiner (plus de déploiement), tandis que les pods déjà lancés continuent de tourner.

![Q20 — Kyverno installé](captures/tp3/p3-q20-kyverno-installe.png)

![Q20 — failurePolicy des webhooks](captures/tp3/p3-q20-failurepolicy.png)

### Question 21

`matchConstraints` : les **pods** (création et mise à jour) ; `namespaceSelector` : **`staybook-dev` et `staybook-prod`** seulement ; `validations` : un tag ou digest explicite et aucune image `:latest`, avec messages en français.  
`validationActions` : `[Audit]` au départ, `[Deny]` en partie 3.6 ; expressions en **CEL** (Common Expression Language).  
`kube-system` et `argocd` sont défendables (système, images tierces) ; `concierge` est plus discutable (nos déploiements, mais images tierces root) : on commence par le périmètre maîtrisé, avant d'élargir.

![Q21 — règle disallow-latest-tag](captures/tp3/p3-q21-regle-latest.png)

### Question 22

Trois règles `READY` : **`disallow-latest-tag`** sans faute ; **`require-requests-limits`** échoue sur les PostgreSQL (pods et StatefulSet) ; **`require-run-as-nonroot`** échoue sur tous les pods (6 en dev, 10 en prod).  
L'Audit **mesure l'écart** avec l'existant sans rien casser, pour corriger avant d'interdire.  
Une entreprise ne commence jamais en bloquant : un `Deny` sur un cluster non conforme refuserait la recréation de pods existants, soit une panne causée par la règle elle-même.

![Q22 — rapports en mode Audit](captures/tp3/p3-q22-rapports.png)

### Question 23

Kyverno **génère automatiquement (autogen)** des règles équivalentes pour les Deployment, StatefulSet, Job, CronJob… à partir d'une règle écrite pour les pods (elle lit `spec.template.spec.containers`).  
Intérêt : un Deployment fautif est refusé **dès sa création** (`apply`, sync Argo CD) avec un message clair, au lieu d'être accepté puis de voir son ReplicaSet échouer en silence dans les événements.

![Q23 — règles générées automatiquement](captures/tp3/p3-q23-autogen.png)

### Question 24

Après `rollout restart`, le pod du gateway est en `CreateContainerConfigError` : `container has runAsNonRoot and image will run as root`.  
Il est refusé par le **kubelet** (pas par Kyverno ni Argo CD) ; le `securityContext` du pod (`runAsNonRoot`, `seccompProfile`, `allowPrivilegeEscalation: false`) vient de la **mutation Kyverno `harden-pods`**, le Deployment, lui, reste inchangé.  
Le site répond encore (200) : l'ancien pod reste en service tant que le nouveau n'est pas prêt.

![Q24 — mutation et nouveau pod en erreur](captures/tp3/p3-q24-mutation.png)

![Q24 — message du kubelet et securityContext](captures/tp3/p3-q24-message-et-securitycontext.png)

### Question 25

**Non** : la plateforme peut exiger et poser des réglages (`runAsNonRoot`…), mais pas rendre l'image compatible (utilisateur non privilégié, port > 1024, dossiers en écriture) : ce travail revient aux **développeurs**, dans le Dockerfile.  
**Partage :** plateforme = garde-fous, réglages par défaut, messages clairs, mesure de conformité ; développeurs = images et manifests conformes, et correction de ce que remontent les rapports.

![Argo CD — Applications avec Kyverno et policies](captures/tp3/p3-argocd-1-applications.png)

![Argo CD — l'Application kyverno](captures/tp3/p3-argocd-2-kyverno.png)

## Partie 3.5 — Des images qui tournent sans root

### Question 26

Le `on: push` est limité par `paths:` à `front/**`, `.trivyignore` et au workflow : mes changements dans `gateway/`, `hotels-service/`, `reservations-service/` et `rag-service/` ne correspondent à aucun chemin, donc aucun pipeline (aucun nouveau run sur GitHub).  
**Non satisfaisant** : les images `v2` ont été construites sur ma machine, sans scan, SBOM ni signature, et ne sont pas reproductibles.  
Il faudrait un workflow à **matrice** sur les quatre services (build, scan, push, SBOM, signature, tag dans GitOps), avec `package-lock.json` et `npm ci` au préalable.

![Q26 — diff du Dockerfile du gateway](captures/tp3/p3-q26-diff-gateway.png)

![Q26 — aucun pipeline déclenché](captures/tp3/p3-q26-pas-de-pipeline.png)

![Q26 — GitHub Actions : aucun nouveau run](captures/tp3/p3-gh-1-actions-sans-nouveau-run.png)

![Q26 — historique de staybook-src](captures/tp3/p3-gh-2-commits-src.png)

### Question 27

**`runAsUser: 70`** : PostgreSQL démarre directement sous l'utilisateur `postgres` (plus de passage root puis abandon des droits) ; **`PGDATA`** : sous-dossier du volume que cet utilisateur peut créer (la racine appartient à root) ; **`resources`** : requests/limits exigés par la règle.  
Le nouveau `PGDATA` repart d'une base **vide** : ici rien n'a été perdu (cluster recréé en partie 0, sans réservations).  
Sur une vraie base : `pg_dump` avant, puis restauration (ou déplacement des fichiers dans `pgdata` avec les bons propriétaires), testé sur une copie.

![Q27 — diff du manifest PostgreSQL](captures/tp3/p3-q27-diff-postgres.png)

![Q27 — pods non-root, rapports vides](captures/tp3/p3-q27-pods-nonroot.png)

## Partie 3.6 — Interdire

### Question 28

1. `run test-latest --image=nginx:latest` : **refusée** par `require-requests-limits` (« Chaque conteneur doit déclarer resources.requests… ») et `disallow-latest-tag` (« Le tag « latest » est interdit… ») ; 2. `create deployment … nginx:1.31` : **refusée** par `require-requests-limits` (pas de `resources`, via l'autogen) ; 3. dans `default` : **acceptée**.  
La troisième passe car les règles ne visent que `staybook-dev` et `staybook-prod` (`namespaceSelector`) ; je l'ai supprimée ensuite.  
Les messages sont écrits par l'équipe plateforme (champ `message:`) : ils disent quoi corriger, donc le développeur se débloque seul sans ticket.

![Argo CD — policies en mode Deny](captures/tp3/p3-argocd-3-policies.png)

![Q28 — les trois règles en Deny et les trois commandes](captures/tp3/p3-q28-deny.png)

![Partie 3 — historique de staybook-gitops](captures/tp3/p3-gh-3-commits-gitops.png)

### Question 29

**Pod Security Admission** : un label sur le namespace applique l'un des 3 profils fixes (`privileged`, `baseline`, `restricted`), pods seulement ; **ValidatingAdmissionPolicy** : validation en CEL sans webhook, mais sans mutation.  
**Kyverno ajoute** : la mutation (`harden-pods`), les rapports et l'évaluation en arrière-plan (Audit puis Deny), l'autogen, des messages personnalisés, la vérification de signatures (partie 5) et des règles gérées comme du code dans Git.

## Partie 4 — Les mêmes règles, avant le cluster

### Question 30

Trois vérifications : **rendu Kustomize** de dev et prod (16 objets chacun), **règles Kyverno hors ligne** (`kyverno apply` : pass 12, fail 0) et **Trivy config** des manifests (informatif).  
La 2e s'applique aux **manifests rendus par Kustomize** (`rendu/dev.yaml`, `rendu/prod.yaml`), avec les règles du dossier `policies/` (hors signatures d'images, qui restent le travail du cluster).  
Il faut les fichiers de `policies/` du dépôt, pas une copie : c'est la source de vérité déployée par Argo CD, une copie dériverait et « vert en PR » ne voudrait plus dire « accepté par le cluster ».

![Q30 — workflow policy-check et premier run](captures/tp3/p4-q30-policy-check-vert.png)

![Q30 — journal des 3 vérifications](captures/tp3/p4-q30-journal-des-3-verifications.png)

![Q30 — GitHub Actions, run vert sur main](captures/tp3/p4-q30-gh-actions-policy-check.png)

### Question 31

La PR #3 (`newTag: latest` en prod) est rouge : `policy disallow-latest-tag -> resource staybook-prod/Deployment/front failed: Le tag « latest » est interdit : donnez une version précise.` (pass 11, fail 1).  
Détection : au TP 2 **jamais** (déployé puis constaté en prod) ; en partie 3.6 **après la fusion**, quand Kyverno refuse la sync ; ici **dans la PR**. Coût : TP 2 > partie 3.6 > PR.  
**Shift left** : déplacer les contrôles le plus tôt possible (vers la gauche de la chaîne code → PR → build → cluster → prod), car une erreur coûte moins cher plus tôt.

![Q31 — diff et contrôle rouge](captures/tp3/p4-q31-controle-rouge.png)

![Q31 — pull request #3 sur GitHub](captures/tp3/p4-q31-gh-pr3-controle-rouge.png)

### Question 32

Le réglage est la **protection de branche** (ou ruleset) sur `main` avec **« Require status checks to pass before merging »** (`policy-check`) : sans elle, le bouton Merge reste cliquable malgré le contrôle rouge.  
À activer sur `main` : PR obligatoire, 1 approbation minimum, `policy-check` requis, `CODEOWNERS` sur `overlays/prod/`, `policies/` et `.github/workflows/`, exception limitée à `overlays/dev` pour la CI, pas de force-push, règles valables aussi pour les admins.  
Je ne les ai pas activés (non demandé, la CI doit pousser en dev) ; PR #3 fermée **sans fusion** et branche `test-latest` supprimée, `main` inchangé.

![Q32 — contrôle en échec, bouton Merge actif](captures/tp3/p4-q32-pr3-merge-cliquable.png)

![Q32 — protection de branche vide](captures/tp3/p4-q32-protection-de-branche.png)

![Q32 — PR #3 fermée sans fusion](captures/tp3/p4-q32-gh-pr3-fermee.png)


## Partie 5 — Signature et vérification

### Question 33

La première commande (identité `Sephoyo/staybook-src … front.yml@refs/heads/main`) **réussit** : `The cosign claims were validated`, la signature est dans le journal de transparence et le certificat est valide. La seconde (`attaquant` à la place de `Sephoyo`) échoue : `Error: no matching attestations: failed to verify certificate identity: no matching CertificateIdentity found`.  
On vérifie **par qui** l'image est signée (l'identité du workflow dans le certificat), pas seulement qu'elle l'est.  
Une signature « par n'importe qui » ne vaut rien : un attaquant pourrait signer lui-même son image malveillante.

![Q33 — cosign verify, bonne identité puis « attaquant »](captures/tp3/p5-q33-cosign-verify.png)

### Question 34

`id-token: write` permet au job de demander à GitHub un **jeton OIDC** prouvant « je suis le workflow `front.yml` du dépôt `Sephoyo/staybook-src` sur `main` » : Sigstore l'échange contre un certificat de 10 minutes (`cosign sign --yes "<image>@<digest>"`).  
On signe l'**empreinte** `sha256:…` car un tag est mobile (il pourrait être repointé vers une autre image), alors que l'empreinte identifie exactement ce contenu.  
Il n'y a **pas de clé privée à protéger** : la clé est éphémère et jetée après la signature ; ce qu'il faut protéger, c'est le workflow lui-même (accès au dépôt, branche `main`).

### Question 35

La validation 1 impose que le conteneur `front` vienne de **mon registre** (`ghcr.io/sephoyo/staybook-front`) ; la 2 exige que chaque image de ce registre porte la **signature du pipeline** (`verifyImageSignatures`).  
Sans la première, un attaquant n'aurait qu'à changer de registre pour échapper à la vérification, car la signature n'est contrôlée que sur les images de mon registre.  
La règle ne vise que `staybook-prod` : le dev accepte les images locales non signées (`v2`), la contrainte est réservée à ce qui est livré aux utilisateurs.

![Q35 — la règle activée et complétée](captures/tp3/p5-q35-regle-signature.png)

### Question 36

(1) `staybook-front:v1` en prod : **refusée** par la validation 1 (« En prod, le front doit venir de ghcr.io/sephoyo/staybook-front. »). (2) `ghcr.io/sephoyo/staybook-front:sha-314fdcb` (TP 2) : **refusée** par la validation 2 (« Image du front non signée par le pipeline… » : `no signatures found`). (3) `staybook-front:v2` en **dev** : **acceptée**, la règle ne vise que la prod.  
Le rollback du TP 2 vers `v1` n'est **plus possible** en prod : on ne peut revenir qu'à une image **signée par le pipeline** (par exemple `sha-2959ff4`).  
C'est une garantie plutôt qu'une contrainte : même en urgence, on ne peut pas remettre en production une image dont l'origine n'est pas prouvée.

![Q36 — les trois tentatives en dry-run serveur](captures/tp3/p5-q36-trois-tentatives.png)

### Question 37

Dans l'ordre après `git push` : **CI des sources** — (1) `securite-code` (Trivy config du Dockerfile, secrets) arrête un Dockerfile en root ou un secret ; (2) scan de l'image (barrière HIGH/CRITICAL) arrête une image vulnérable avant publication, puis SBOM et signature cosign. **CI GitOps** — (3) la CI écrit le tag en dev, puis `policy-check` sur la PR de promotion (rendu Kustomize, règles Kyverno hors ligne, Trivy) arrête `latest`, l'absence de `resources`, le root.  
**Cluster** — (4) AppProject Argo CD (dépôts et namespaces autorisés) ; (5) admission Kyverno : règles `Deny` (latest, resources, non-root) et mutation `harden-pods` ; (6) en prod, **signature vérifiée** (image non signée refusée) ; (7) kubelet (`runAsNonRoot`) et sondes de readiness arrêtent un pod non conforme ou non prêt.  
Résultat : titre « StayBook v3 — sécurisé » en dev (8081) et en prod (8082), après le run vert de `staybook-src` et la PR #4 (`policy-check` vert) fusionnée.

![Q37 — run vert des sources (3 jobs, SBOM)](captures/tp3/p5-q37-gh-run-src.png)

![Q37 — PR #4 fusionnée, policy-check vert](captures/tp3/p5-q37-gh-pr4.png)

![Q37 — nouveau titre en dev et en prod](captures/tp3/p5-q37-livraison-prod.png)
