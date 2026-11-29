---
type: meta
title: "Modèle fiche fournisseur"
status: evergreen
created: 2026-11-29
updated: 2026-11-29
tags:
  - meta
  - modele
---

# Modèle fiche fournisseur

Copier ce bloc pour chaque fournisseur, dans `wiki/fournisseurs/`.

```markdown
---
type: entity
entity_type: fournisseur
title: "Nom du fournisseur"
status: seed
created: AAAA-MM-JJ
updated: AAAA-MM-JJ
metier: ""             # mareyeur, pêcheur, ostréiculteur, maraîcher…
lieu: ""
contact: ""            # ne mettre ici que ce que vous acceptez de garder par écrit
jours_livraison: ""
produits:
  - "[[Nom du produit]]"
tags:
  - fournisseur
---

# Nom du fournisseur

## Qui c'est
## Ce qu'il me fournit
## Conditions (délais, minimum, paiement)
## Suivi qualité
| Date | Produit | Note (1-5) | Ce qui allait / n'allait pas |
|------|---------|------------|------------------------------|
## Histoires à raconter (Instagram)
## Sources
```
