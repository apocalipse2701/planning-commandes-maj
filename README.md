# Planning Commandes — mises à jour

Dernière version : **2.18.0** (29/12/2026).

| | Version manuelle | Version « mail » (commandes relevées dans la boîte mail) |
|---|---|---|
| **Téléphone Android** | [PlanningCommandes.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes.apk) | [PlanningCommandes-mail.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes-mail.apk) |
| **PC Windows** | [PlanningPDF.exe](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningPDF.exe) | [PlanningPDF-mail.exe](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningPDF-mail.exe) |

**Pour un proche** (conjoint…) qui veut seulement voir votre planning à jour : [PlanningCommandes-lecture.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes-lecture.apk) — à régler avec le kDrive et le code de partage (Réglages › Partage du planning sur votre téléphone).

**PC** : placez l'exe dans votre dossier PlanningPDF habituel (celui qui contient `codes.txt` et le dossier `commande`), à la place de l'ancien — pas dans Téléchargements.

Une fois installées, l'application et le programme PC se mettent à jour d'eux-mêmes à partir d'ici.
Toutes les versions : [Releases](https://github.com/apocalipse2701/planning-commandes-maj/releases).

## Nouveautés de la version 2.18.0


**Commandes manquantes : vérification et recherche approfondie dans la boîte mail (PC et Android)**
- Téléphone : onglet **Commandes**, bloc « Commandes manquantes ». PC : menu **Fichier › Commandes manquantes…**
- Liste les périodes sans aucune commande, des 12 derniers mois au plus jusqu'au dernier jour connu. Touchez (ou double-cliquez) une période pour la voir au planning.
- **Chercher dans la boîte mail** (versions mail) : fouille **tous les dossiers** de la boîte (réception, archives, indésirables, corbeille… sauf envoyés et brouillons), depuis 60 jours avant le premier trou, sans tenir compte du dernier relevé. Rien n'est modifié dans la boîte.
- Sont repris les bulletins « bulletin de commande » / « contrairement » de n'importe quel expéditeur, et les PDF de vos expéditeurs même avec un autre nom, s'ils se lisent comme un bulletin. Les bulletins déjà connus sont ignorés.
- Les bulletins trouvés sont ajoutés au planning (et rangés). Le compte rendu dit dans quels dossiers ils étaient, combien étaient déjà connus, et quelles autres adresses envoient des bulletins (à ajouter aux expéditeurs). Il dit aussi les périodes qui restent sans commande : celles-là ne sont pas dans la boîte.

