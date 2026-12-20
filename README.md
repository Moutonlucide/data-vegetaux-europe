# DATA Végétaux europe 🌱

Base de données ouverte de **337 plantes** utiles au potager et au jardin nourricier en Europe : légumes, fruits, aromatiques, fleurs et plantes auxiliaires.

🌍 **Notre ambition : en faire, avec vous, la plus grande base de données ouverte de plantes utiles au monde** — tous climats, tous continents, toutes langues. Jardiniers, maraîchers, semenciers, botanistes, développeurs : votre connaissance locale est exactement ce qui manque à cette base. [Rejoignez-nous ↓](#contribuer--aidez-nous-à-construire-la-plus-grande-base-de-plantes-utiles-au-monde-)

*Our ambition: build together the world's largest open database of useful garden plants. Contributions in French or English welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).*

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

## Contribuer — aidez-nous à construire la plus grande base de plantes utiles au monde 🌍

**Tout le monde peut contribuer, pas besoin de savoir coder.** Une plante de votre région absente de la base ? Une association qui marche chez vous ? Un rendement mesuré ? C'est exactement ce qu'on cherche.

- 🌱 **[Proposer une nouvelle plante](https://github.com/Moutonlucide/data-vegetaux-europe/issues/new?template=nouvelle-plante.yml)** — modèle guidé, même incomplet si sourcé.
- ✏️ **[Corriger ou compléter une fiche](https://github.com/Moutonlucide/data-vegetaux-europe/issues/new?template=correction.yml)** — plante, champ, valeur, source.
- 📖 **[Guide de contribution](CONTRIBUTING.md)** — règles de sources, niveaux de preuve (sourcé / observation / traditionnel), licence et droits.

Contributions très attendues : plantes des climats tropicaux, arides, montagnards et australs ; variétés locales et anciennes ; rendements réels ; pollinisateurs et ravageurs observés ; traductions des noms communs ; sources pour les valeurs nutritionnelles.

Règle d'or : **des faits sourcés, jamais de texte copié**, par petits lots. Merci ! 🐑🌱

## Projet lié

Un échantillon de relations compagnons/conflits issu de cette base a été proposé à [PlantOntology](https://github.com/AlexAI-MCP/PlantOntology/issues/1), graphe de connaissances végétales open source.
