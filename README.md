# DATA Végétaux europe 🌱

Base de données ouverte de **337 plantes** utiles au potager et au jardin nourricier en Europe : légumes, fruits, aromatiques, fleurs et plantes auxiliaires.

## Contenu

- [`data/vegetaux.csv`](data/vegetaux.csv) — table complète, 337 lignes et 33 colonnes.
- [`data/vegetaux.json`](data/vegetaux.json) — même table en JSON, clés en `snake_case`.
- [`data/schema.json`](data/schema.json) — correspondance entre clés JSON/CSV et libellés d'origine.

Pour chaque plante, quand l'information est connue : nom commun, autres noms, nom latin, type, famille, sol, pH, besoins nutritionnels, eau, rusticité, ensoleillement, mise en place, strate, périodicité, périodes de semis/plantation et de récolte, mode de culture, compagnons, plantes à éviter, associations avec les animaux et bénéfices concrets, goût, bienfaits nutritionnels, températures et durées de germination/récolte, dimensions, exigences, sensibilités, description, notes et utilisation.

## Origine et nettoyage

Exporté le 20 décembre 2026 depuis le Google Sheets **« DATA Végétaux europe »** de Mouton Lucide, feuille `vegetaux ok`.

- Valeurs exportées telles quelles, espaces superflus retirés.
- Aucune formule conservée : seules les valeurs calculées sont publiées.
- Aucune donnée personnelle.
- Chaîne vide = information absente dans la source.
- Les autres feuilles du classeur (valeurs nutritionnelles, cultures de couverture, production prévisionnelle) ne sont pas incluses dans cette première version.

## Prudence d'usage

Les compagnonnages, plantes à éviter et bénéfices annoncés sont des **indications de jardinage à vérifier**, pas des faits scientifiques établis. Les bienfaits nutritionnels et usages médicinaux mentionnés ne remplacent pas un avis médical. Vérifiez toujours les conditions locales : climat, sol, exposition et réglementation.

## Licence — à confirmer

⚠️ **Licence à confirmer par le mainteneur avant réutilisation.** Aucune licence n'est encore accordée par ce dépôt : la provenance complète des données d'origine doit être documentée, puis une licence ouverte (par exemple CC BY 4.0) pourra être ajoutée ici. En attendant, considérez les données comme consultables, pas encore librement réutilisables.

## Contribuer

Corrections et compléments bienvenus par issue ou pull request : précisez la plante, le champ concerné et votre source. Les contributions par petits lots sourcés sont préférées aux imports massifs.

## Projet lié

Un échantillon de relations compagnons/conflits issu de cette base a été proposé à [PlantOntology](https://github.com/AlexAI-MCP/PlantOntology/issues/1), graphe de connaissances végétales open source.
