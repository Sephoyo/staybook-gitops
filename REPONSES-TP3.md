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
