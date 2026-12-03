# Instructions permanentes — MyHomeHub et MyBrain

## Périmètre

- Le dépôt applicatif MyHomeHub est la source des évolutions techniques.
- La base documentaire externe `/Users/mthiebault/Sites/MyBrain` est indépendante et doit être utilisée comme mémoire durable du projet.
- Ne jamais ajouter MyBrain au workspace, au dépôt Git ou aux fichiers de MyHomeHub.
- Ne jamais mélanger les modifications Git de MyHomeHub et MyBrain.

## Consultation de MyBrain

À la fin de chaque tâche de développement significative, effectuer obligatoirement une vérification documentaire, même si elle ne conduit à aucune modification de MyBrain.

Avant toute modification de MyBrain :

1. Lire `/Users/mthiebault/Sites/MyBrain/README.md`.
2. Lire `/Users/mthiebault/Sites/MyBrain/AGENTS.md`.
3. Consulter uniquement les documents pertinents parmi :
   - `03-PROJETS/myhomehub.md` pour l'architecture, la stack, les dépendances, les fonctionnalités et les intégrations.
   - `03-PROJETS/myhomehub-decisions-historique.md` pour les décisions techniques, les arbitrages et leur justification.
   - `03-PROJETS/myhomehub-exploitation.md` pour le VPS OVH, Docker, Traefik, Nginx, CI/CD, GHCR, les sauvegardes, les restaurations, les déploiements et les incidents opérationnels.
   - `03-PROJETS/README.md` uniquement si l'organisation documentaire évolue.
   - `CHANGELOG.md` pour toute modification documentaire significative.
4. Vérifier les informations existantes pour éviter les doublons et les contradictions.
5. Vérifier séparément l'état Git de MyBrain.
6. Identifier les modifications locales préexistantes, puis examiner les changements des fichiers concernés avant toute mise à jour.
7. Ne jamais écraser, supprimer ou intégrer une modification préexistante sans l'avoir examinée et sans accord explicite de l'utilisateur.
8. Si une modification locale préexistante risque d'être affectée, arrêter immédiatement la synchronisation documentaire et demander quoi faire.

Ne crée pas systématiquement un nouveau fichier. Préfère toujours mettre à jour un document existant. Une nouvelle fiche n'est justifiée que si elle apporte une valeur réelle qu'aucun document actuel ne peut contenir.

## Quand mettre à jour MyBrain

Une mise à jour est attendue après, notamment :

- une nouvelle fonctionnalité ;
- une modification importante d'une fonctionnalité existante ;
- une modification d'architecture ;
- un changement de technologie, de dépendance structurante ou de version importante ;
- une modification du modèle de données ou des migrations ;
- une nouvelle intégration externe ;
- une modification Docker, VPS, Nginx, Traefik ou CI/CD ;
- une nouvelle procédure de déploiement, sauvegarde ou restauration ;
- un incident significatif et sa résolution ;
- une décision technique ou fonctionnelle durable ;
- une modification importante des tests ou de l'organisation du projet.

Aucune mise à jour n'est nécessaire pour une simple correction typographique, une modification cosmétique mineure ou une correction locale sans conséquence durable.

En cas de doute, ne modifie pas MyBrain arbitrairement : signale le besoin documentaire possible dans le compte rendu final.

## Méthode de synchronisation

Après une évolution significative de MyHomeHub :

1. Terminer le travail demandé sur MyHomeHub.
2. Examiner les fichiers applicatifs modifiés et le diff Git.
3. Identifier les conséquences durables sur la compréhension ou l'exploitation du projet.
4. Consulter `README.md` et `AGENTS.md` de MyBrain.
5. Identifier précisément les documents MyBrain concernés.
6. Mettre à jour uniquement les sections pertinentes, sans dupliquer inutilement le code.
7. Mettre à jour `CHANGELOG.md` si la modification documentaire est significative.
8. Vérifier les liens Markdown, les dates, les sources, les contradictions et la confidentialité.
9. Présenter séparément les modifications de MyHomeHub, les modifications de MyBrain et l'état Git des deux dépôts.

## Fiabilité et traçabilité

- Ne jamais inventer une information.
- Distinguer explicitement : confirmé, à confirmer, hypothèse, historique, préférence ou obsolète.
- Indiquer les fichiers sources, les commits ou les conversations disponibles.
- Dater les décisions et informations évolutives au format `YYYY-MM-DD` lorsque possible.
- Ne pas présenter une commande proposée comme une commande exécutée.
- Ne pas présenter un commit comme une mise en production confirmée.
- Ne pas déclarer un incident résolu en production sans preuve vérifiable.
- Ne pas présenter une ancienne procédure comme nécessairement actuelle.
- Conserver les incertitudes et les points restant à vérifier.
- Ne documenter comme comportement actuel que les fonctionnalités effectivement implémentées et vérifiées.
- Identifier explicitement comme incomplètes, non testées ou incertaines les fonctionnalités qui n'ont pas été validées.
- Ne jamais présenter une fonctionnalité en cours de développement comme une fonctionnalité terminée.
- Décrire les décisions et procédures plutôt que recopier du code ou des fichiers de configuration.

## Sécurité et confidentialité

Respecter intégralement `/Users/mthiebault/Sites/MyBrain/AGENTS.md`.

Ne jamais enregistrer dans MyBrain :

- mots de passe ou codes de récupération ;
- clés API ou tokens ;
- clés SSH privées ;
- fichiers `.env` ou leur contenu ;
- identifiants de connexion ;
- données bancaires détaillées ;
- données personnelles ou informations confidentielles inutiles.

Ne jamais écrire de secret dans ce fichier d'instructions ou dans les documents générés.

## Git et opérations

- Vérifier séparément l'état Git de MyHomeHub et de MyBrain avant toute modification.
- Examiner les changements locaux préexistants de MyBrain dans les fichiers concernés avant toute mise à jour ; ne rien écraser, supprimer ou intégrer sans accord explicite.
- Si les modifications préexistantes peuvent être affectées, arrêter la synchronisation et demander quoi faire avant d'agir.
- Ne modifier que les fichiers nécessaires dans chaque dépôt.
- Ne jamais mélanger les dépôts ou leurs historiques.
- Ne jamais utiliser `git add .` dans un contexte pouvant inclure des fichiers non souhaités.
- Ne jamais committer ou pousser automatiquement MyBrain.
- Ne jamais committer ou pousser MyHomeHub sans demande explicite de l'utilisateur.

## Compte rendu final attendu

À la fin de chaque tâche significative, présenter :

### MyHomeHub

- fichiers applicatifs modifiés ;
- tests exécutés et résultats ;
- modifications de configuration éventuelles.

### MyBrain

- documents consultés ;
- si une mise à jour documentaire était nécessaire ;
- documents créés ou modifiés ;
- raison exacte des mises à jour ;
- pourquoi aucune modification n'était nécessaire lorsqu'elle était inutile ;
- éventuels points restant à documenter.

### Git

- état de chaque dépôt ;
- commits effectués ou non ;
- push effectués ou non.
