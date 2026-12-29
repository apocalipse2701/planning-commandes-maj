# Planning Commandes — mises à jour

Dernière version : **2.24.0** (29/12/2026).

| | Version manuelle | Version « mail » (commandes relevées dans la boîte mail) |
|---|---|---|
| **Téléphone Android** | [PlanningCommandes.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes.apk) | [PlanningCommandes-mail.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes-mail.apk) |
| **PC Windows** | [PlanningPDF.exe](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningPDF.exe) | [PlanningPDF-mail.exe](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningPDF-mail.exe) |

**Pour un proche** (conjoint…) qui veut seulement voir votre planning à jour : [PlanningCommandes-lecture.apk](https://github.com/apocalipse2701/planning-commandes-maj/releases/latest/download/PlanningCommandes-lecture.apk) — à régler avec le kDrive et le code de partage (Réglages › Partage du planning sur votre téléphone).

**PC** : placez l'exe dans votre dossier PlanningPDF habituel (celui qui contient `codes.txt` et le dossier `commande`), à la place de l'ancien — pas dans Téléchargements.

Une fois installées, l'application et le programme PC se mettent à jour d'eux-mêmes à partir d'ici.
Toutes les versions : [Releases](https://github.com/apocalipse2701/planning-commandes-maj/releases).

## Nouveautés de la version 2.24.0


**PDF pour le comptable (PC et téléphone)** : Impôts › 4. Vérifier et exporter › « PDF pour le comptable » crée un document A4 propre et lisible, « Frais professionnels ANNÉE.pdf » :
- synthèse en tête (jours travaillés, km retenus, frais réels ou 10 %, alerte s'il reste des jours sans commande) ;
- 1. frais réels (trajets au barème kilométrique, repas, autres frais, total à reporter, allocations à ajouter) ;
- 2. comparaison avec l'abattement de 10 % (estimation de l'impôt) ;
- 3. trajets domicile – travail (domicile, gare d'attache, distance, limite des 40 km) ;
- 4. jours travaillés par mois (jours, km, grève, descentes de nuit, repos, sans commande) ;
- 5. détail de chaque jour travaillé (date, service, horaires, intitulé, km) ;
- méthode de calcul, barèmes utilisés et justificatifs à conserver.
Les sections 1 et 2 n'apparaissent que si la simulation est remplie (salaire). Le PC utilise le module reportlab (ajouté aux dépendances, intégré à l'exe).

