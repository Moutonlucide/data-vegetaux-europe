# Contribuer à DATA Végétaux 🌍🌱

**Objectif : construire, ensemble, la plus grande base de données ouverte de plantes utiles au potager et au jardin nourricier — pour le monde entier.**

Aujourd'hui : 337 plantes européennes, 220 produits nutritionnels, cultures de couverture et rendements. Demain, avec vous : les plantes de tous les climats, de tous les continents, dans toutes les langues.

> **Goal: build, together, the world's largest open database of useful garden plants.**
> Gardeners, farmers, botanists, seed savers, developers — wherever you live, your local knowledge is exactly what this database is missing. Contributions in French or English are welcome.

## Qui peut contribuer ? Tout le monde.

- 🧑‍🌾 **Jardiniers et maraîchers** : vos observations de terrain, vos rendements réels, vos associations qui marchent chez vous.
- 🌱 **Semenciers et conservateurs de variétés** : variétés locales, anciennes, paysannes.
- 🔬 **Botanistes, agronomes, étudiants** : taxonomie, exigences, données vérifiées.
- 🍎 **Nutritionnistes** : valeurs nutritionnelles sourcées.
- 💻 **Développeurs** : schéma, validation, traductions, outils.
- 🌍 **Partout dans le monde** : une plante de votre région absente de la base ? C'est une contribution précieuse.

Pas besoin de savoir coder : une issue bien remplie suffit, on s'occupe du reste.

## Trois façons de contribuer

### 1. Proposer une nouvelle plante (le plus simple)

Ouvrez une issue avec le modèle **« 🌱 Nouvelle plante »** et remplissez ce que vous savez. Même incomplète, une fiche sourcée vaut mieux qu'une fiche absente.

### 2. Corriger ou compléter une fiche existante

Ouvrez une issue avec le modèle **« ✏️ Correction / complément »** : plante, champ concerné, valeur actuelle, valeur proposée, source.

### 3. Envoyer une pull request

Pour les contributeurs à l'aise avec Git : modifiez les fichiers de `data/` (CSV **et** JSON doivent rester synchronisés, mêmes lignes, mêmes clés `snake_case` — voir `data/schema.json`), par petits lots sourcés. Les imports massifs non sourcés seront refusés.

## Règles de qualité — les sources d'abord

Une donnée sans source est une opinion. Pour chaque ajout ou correction :

1. **Citez votre source** : lien, publication, base de référence (université, institut, jardin botanique, GBIF, Plants of the World Online, USDA, CIQUAL…), ou **votre propre observation** en le disant clairement (lieu général, climat, année — jamais d'adresse personnelle).
2. **Indiquez le niveau de preuve** :
   - `sourcé` — référence externe vérifiable ;
   - `observation` — expérience de terrain personnelle, à confirmer ;
   - `traditionnel` — savoir de jardinage transmis, non vérifié scientifiquement (compagnonnages notamment).
3. **Nom latin obligatoire** pour toute nouvelle plante : c'est la clé qui relie toutes les langues. Nom commun dans votre langue bienvenu en plus.
4. **Unités métriques**, températures en °C, périodes de semis/récolte **avec le climat ou l'hémisphère** concerné (un semis de mars en Europe n'est pas un semis de mars en Australie).
5. **Valeurs nutritionnelles** : uniquement depuis une table officielle citée (CIQUAL, USDA FoodData Central…), pour 100 g, partie comestible précisée. Jamais d'allégation santé (« soigne », « guérit »).
6. **Compagnonnages et plantes à éviter** : bienvenus, mais étiquetés `traditionnel` ou `observation` sauf étude citée. On ne présente pas une croyance comme un fait.
7. **Plantes réglementées ou invasives** : signalez-le dans la fiche. Aucune instruction de culture de plantes illégales.
8. **Aucune donnée personnelle** : pas de nom, adresse, e-mail ou photo identifiable dans les données.

## Licence et droits — à lire avant de contribuer

- Le dépôt n'a **pas encore de licence ouverte définitive** : la provenance complète des données d'origine est en cours de documentation, et le mainteneur confirmera la licence (orientation : **CC BY 4.0**, réutilisation libre avec attribution).
- **En contribuant, vous certifiez** que :
  - les informations que vous apportez sont des **faits** que vous avez le droit de partager (vos observations, ou des faits issus de sources citées) ;
  - vous n'avez **copié aucun texte, tableau ou photo protégé** (pas de copier-coller de site, livre ou catalogue) — reformulez avec vos mots, citez la source des faits ;
  - vous acceptez que votre contribution soit publiée dans cette base et réutilisée sous la licence ouverte que le mainteneur adoptera (CC BY 4.0 envisagée), avec attribution collective aux contributeurs.
- Si vous n'êtes pas sûr de vos droits sur une donnée, dites-le dans l'issue : on décidera ensemble avant publication.

## Ce qui fait une contribution acceptée vite

- Petits lots : une plante, une correction, un champ à la fois.
- Source citée + niveau de preuve.
- Nom latin vérifié (orthographe, autorité si connue).
- Climat/région précisés pour tout ce qui est saisonnier.
- Ton bienveillant : on construit un bien commun, on apprend les uns des autres. 🌻

## Idées de contributions très attendues

- Plantes des climats tropicaux, arides, montagnards, australs.
- Variétés locales et anciennes, avec leur région d'origine.
- Rendements réels mesurés (kg/m², conditions précisées).
- Pollinisateurs, auxiliaires et ravageurs observés par plante.
- Traductions des noms communs (anglais, espagnol, portugais…).
- Sources pour les valeurs nutritionnelles existantes, encore non sourcées.

Merci ! Chaque fiche ajoutée rend le potager de quelqu'un, quelque part, un peu plus luxuriant. 🐑🌱

---

## English summary

**Help us build the world's largest open database of useful garden plants.** Anyone can contribute — gardeners, farmers, botanists, seed savers, developers, from any climate. Easiest path: open an issue with the **“🌱 Nouvelle plante”** (new plant) or **“✏️ Correction / complément”** template; no coding needed. Every contribution needs a **source** (reference or your own clearly-labelled field observation), a **scientific name**, metric units, and the **climate/hemisphere** for seasonal data. Companion-planting claims must be labelled as traditional/observed unless a study is cited. Contribute **facts only** — never copy protected text, tables or photos — and by contributing you agree your facts may be published under the open licence the maintainer will adopt (CC BY 4.0 planned), with collective contributor attribution. Small, sourced batches are merged fastest. Thank you! 🌍
