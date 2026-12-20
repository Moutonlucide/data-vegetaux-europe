# DATA Végétaux europe 🌱

Base de données ouverte de **337 plantes** utiles au potager et au jardin nourricier en Europe : légumes, fruits, aromatiques, fleurs et plantes auxiliaires.

## Contenu

- [`data/vegetaux.csv`](data/vegetaux.csv) / [`data/vegetaux.json`](data/vegetaux.json) — plantes, 337 lignes et 33 colonnes.
- [`data/valeurs-nutritionnelles.csv`](data/valeurs-nutritionnelles.csv) / [`data/valeurs-nutritionnelles.json`](data/valeurs-nutritionnelles.json) — valeurs nutritionnelles pour 100 g, 220 produits et 49 colonnes : minéraux, vitamines, énergie, eau, fibres, glucides, protides, lipides, flavonoïdes.
- [`data/cultures-couverture.csv`](data/cultures-couverture.csv) / [`data/cultures-couverture.json`](data/cultures-couverture.json) — cultures de couverture en maraîchage, 17 lignes et 13 colonnes : implantation, semis, apport d'azote, destruction, mélanges.
- [`data/production-previsionnelle.csv`](data/production-previsionnelle.csv) / [`data/production-previsionnelle.json`](data/production-previsionnelle.json) — production prévisionnelle, 133 lignes et 15 colonnes : variétés, quantités, rendements, surfaces, dates, semences.
- [`data/schema.json`](data/schema.json) — correspondance entre clés JSON/CSV et libellés d'origine, pour toutes les tables.

Pour chaque plante, quand l'information est connue : nom commun, autres noms, nom latin, type, famille, sol, pH, besoins nutritionnels, eau, rusticité, ensoleillement, mise en place, strate, périodicité, périodes de semis/plantation et de récolte, mode de culture, compagnons, plantes à éviter, associations avec les animaux et bénéfices concrets, goût, bienfaits nutritionnels, températures et durées de germination/récolte, dimensions, exigences, sensibilités, description, notes et utilisation.

## Origine et nettoyage

Exporté le 20 décembre 2026 depuis le Google Sheets **« DATA Végétaux europe »** de Mouton Lucide, feuilles `vegetaux ok`, `valeurs nutritionnelles ok`, cultures de couverture et `Feuille 20` (production prévisionnelle, en-tête ligne 4).

- Valeurs exportées telles quelles, espaces superflus retirés, clés en `snake_case`.
- Aucune formule conservée. Dans la table nutritionnelle, 1 273 cellules artefacts ont été vidées : formules `=AI(...)` non résolues, mentions « informations insuffisantes », messages d'erreur et prose non numérique dans les colonnes de valeurs.
- Aucune donnée personnelle.
- Chaîne vide = information absente dans la source. Dans les cultures de couverture, `-` est conservé tel quel.
- La colonne sans titre de la production prévisionnelle est conservée pour ne perdre aucune valeur.

## Prudence d'usage

Les compagnonnages, plantes à éviter et bénéfices annoncés sont des **indications de jardinage à vérifier**, pas des faits scientifiques établis. Les valeurs nutritionnelles ne sont pas sourcées dans le classeur d'origine : vérifiez-les avant tout usage, elles ne remplacent pas un avis médical. Les rendements de production sont des moyennes du Limousin selon la source, à ajuster à vos propres résultats. Vérifiez toujours les conditions locales : climat, sol, exposition et réglementation.

## Licence — à confirmer

⚠️ **Licence à confirmer par le mainteneur avant réutilisation.** Aucune licence n'est encore accordée par ce dépôt : la provenance complète des données d'origine doit être documentée, puis une licence ouverte (par exemple CC BY 4.0) pourra être ajoutée ici. En attendant, considérez les données comme consultables, pas encore librement réutilisables.

## Contribuer

Corrections et compléments bienvenus par issue ou pull request : précisez la plante, le champ concerné et votre source. Les contributions par petits lots sourcés sont préférées aux imports massifs.

## Projet lié

Un échantillon de relations compagnons/conflits issu de cette base a été proposé à [PlantOntology](https://github.com/AlexAI-MCP/PlantOntology/issues/1), graphe de connaissances végétales open source.
