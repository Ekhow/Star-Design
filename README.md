# Star Design

Studio de création de sites web vitrines et d'outils métier (tableaux de bord, gestion de stocks, clients, planning).

## Contenu du dépôt

| Fichier | Rôle |
| --- | --- |
| `index.html` | Site vitrine Star Design (formules, vérification de nom de domaine, catalogue de modèles, formulaire de devis, FR/EN) |
| `AtelierGourmand.html` | Modèle restaurant / café avec réservation de table |
| `BatisseurPro.html` | Modèle artisan du bâtiment avec demande de devis en plusieurs étapes |
| `CabinetHorizon.html` | Modèle cabinet / profession libérale avec prise de rendez-vous |
| `MaisonBotanica.html` | Modèle boutique avec panier et précommande |
| `StarBoard.html` | Démo du tableau de bord « Star Studio » (CRM, facturation, stock, planning, équipe, journal) |
| `BetterNote.html` | Démo de l'application de prise de notes (version test éphémère) |

Tout est en HTML statique : chaque page s'ouvre directement dans le navigateur, sans étape de compilation.

## Avant la mise en ligne

Dans `index.html`, bloc `SITE_CONFIG` :

- `web3formsKey` : clé gratuite sur [web3forms.com](https://web3forms.com). Sans elle, le formulaire ouvre simplement la messagerie du visiteur.
- `email` : adresse de contact réelle.
- `phoneLegalOnly` : numéro réel (obligatoire dans les mentions légales, loi LCEN).

Pensez aussi à compléter `og:url` et `<link rel="canonical">` une fois le domaine acheté.

## Données des démos

`StarBoard.html` enregistre ses données dans le `localStorage` du navigateur et `BetterNote.html` ne conserve rien après fermeture de l'onglet. Le choix Admin / Employé de StarBoard est une simulation côté navigateur : une vraie version client devra avoir une authentification et des droits vérifiés côté serveur.
