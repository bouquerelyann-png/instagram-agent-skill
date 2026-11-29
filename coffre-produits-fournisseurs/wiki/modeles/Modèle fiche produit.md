---
type: meta
title: "Modèle fiche produit"
status: evergreen
created: 2026-11-29
updated: 2026-11-29
tags:
  - meta
  - modele
---

# Modèle fiche produit

Copier ce bloc pour chaque nouveau produit, dans `wiki/produits/`.
Ne rien inventer : un champ inconnu reste vide.

```markdown
---
type: entity
entity_type: produit
title: "Nom du produit"
status: seed
created: AAAA-MM-JJ
updated: AAAA-MM-JJ
categorie: ""          # coquillage, poisson, crustacé, légume…
saison: ""             # mois où on le travaille
origine: ""            # port, zone, producteur
label: ""              # Label Rouge, AOP, bio… si vérifié
fournisseurs:
  - "[[Nom du fournisseur]]"
tags:
  - produit
---

# Nom du produit

## Origine et saison
## Ce que je regarde à la livraison
## Prix payés
| Date | Fournisseur | Prix | Qualité (1-5) | Remarque |
|------|-------------|------|---------------|----------|
## Au menu
## Histoires à raconter (Instagram)
## Sources
```
