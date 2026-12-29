# Planning Commandes — mises à jour

Dernière version : **2.21.0** (29/12/2026).

| | Version manuelle | Version « mail » (commandes relevées dans la boîte mail) |
|---|---|---|
| **Téléphone Android** | [PlanningCommandes.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes.apk) | [PlanningCommandes-mail.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes-mail.apk) |
| **PC Windows** | [PlanningPDF.exe](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningPDF.exe) | [PlanningPDF-mail.exe](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningPDF-mail.exe) |

**Pour un proche** (conjoint…) qui veut seulement voir votre planning à jour : [PlanningCommandes-lecture.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes-lecture.apk) — à régler avec le kDrive et le code de partage (Réglages › Partage du planning sur votre téléphone).

**PC** : placez l'exe dans votre dossier PlanningPDF habituel (celui qui contient `codes.txt` et le dossier `commande`), à la place de l'ancien — pas dans Téléchargements.

Une fois installées, l'application et le programme PC se mettent à jour d'eux-mêmes à partir d'ici.
Toutes les versions : [Releases](https://github.com/apocalipse2701/planning-commandes-maj/releases).

## Nouveautés de la version 2.21.0


**Impôts : simulation « frais réels ou abattement de 10 % ? » (PC et Android)**
- Téléphone : Réglages › Impôts, carte « Frais réels ou abattement de 10 % ? ». PC : bouton **Frais réels ou 10 % ?…** de la fenêtre Impôts.
- On indique : salaire net imposable de l'année, allocations exonérées à ajouter, puissance de la voiture (électrique ou non), parts du foyer, prix moyen d'un repas et autres frais justifiés.
- L'application reprend les jours travaillés et les kilomètres de la section Impôts (limités à 40 km par trajet, réglable), calcule les frais kilométriques (barème officiel), les frais de repas (prix − 5,45 €) et compare les deux revenus imposables et l'impôt estimé.
- Réponse claire : « Frais réels plus avantageux : environ N € d'impôt en moins » ou « L'abattement de 10 % reste plus avantageux », avec le détail.
- Barèmes officiels les plus récents (revenus 2025) dans `regles.json`, communs au PC et au téléphone, à mettre à jour chaque année. Estimation sans décote, réductions ni crédits d'impôt.

