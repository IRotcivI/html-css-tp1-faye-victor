# Audit d'accessibilité (DevTools) – TP1 HTML/CSS

**Projet :** html-css-tp1-faye-victor
**Date :** 07/12/2026

## Résumé

| Indicateur                        | Nombre |
|-----------------------------------|-------:|
| **Total des problèmes**           | **37** |
| Problèmes détectés automatiquement | 37     |
| Problèmes guidés                  | 0      |
| Problèmes manuels                 | 0      |

## Répartition par gravité

| Gravité  | Nombre |
|----------|-------:|
| Critique | 9      |
| Sérieux  | 28     |
| Modéré   | 0      |
| Mineure  | 0      |

## Rapport Lighthouse

Le site (page d'accueil « Médiathèque ») a aussi été analysé avec Lighthouse.

| Catégorie      | Score  | Évaluation |
|----------------|-------:|------------|
| Performance    | 98/100 | 🟢 Bon (90–100) |
| Accessibility  | 44/100 | 🔴 Mauvais (0–49) |
| Best Practices | 96/100 | 🟢 Bon (90–100) |
| SEO            | 82/100 | 🟠 À améliorer (50–89) |

> Échelle Lighthouse : 0–49 = mauvais, 50–89 = à améliorer, 90–100 = bon.

## Validation HTML (html-validate)

Commande : `npx html-validate index.html`

| Ligne:Col | Erreur | Règle |
|-----------|--------|-------|
| 2:2   | `<html>` sans attribut `lang` obligatoire | `element-required-attributes` |
| 10:22 | `<img>` sans attribut `alt` obligatoire | `wcag/h37` |
| 29:8  | `<img>` sans attribut `alt` obligatoire | `wcag/h37` |
| 36:8  | `<img>` sans attribut `alt` obligatoire | `wcag/h37` |
| 43:8  | `<img>` sans attribut `alt` obligatoire | `wcag/h37` |
| 77:24 | `<img>` sans attribut `alt` obligatoire | `wcag/h37` |
| 77:93 | `<img>` sans attribut `alt` obligatoire | `wcag/h37` |

**Résultat : 7 erreurs, 0 avertissement.**
