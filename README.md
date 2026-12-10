# 🎄 Tirage au sort de Noël

Application web pour organiser un **Secret Santa familial** en quelques minutes. L'organisateur enregistre les participants et leurs numéros WhatsApp, lance le tirage, puis envoie à chacun un **lien privé** qui révèle uniquement la personne à qui il doit offrir un cadeau.

Aucune installation, aucun compte, aucun serveur : tout se passe dans le navigateur.

## Fonctionnalités

- Enregistrement des participants (prénom + numéro WhatsApp), avec suppression possible
- Validation des saisies : numéro au bon format, pas de doublon de prénom ni de numéro, 3 participants minimum
- Tirage aléatoire garantissant que **personne ne se tire lui-même**
- Génération d'un **lien privé et personnalisé** par participant
- Envoi via **WhatsApp (Click to Chat)** avec un message prérempli
- Bouton « Copier le lien » en solution de secours
- Page de révélation : chaque participant ne voit que sa propre attribution
- Liste des participants conservée dans le navigateur de l'organisateur (`localStorage`)

## Utilisation

### Organisateur

1. Saisir le prénom et le numéro WhatsApp de chaque participant, puis cliquer sur **Ajouter**.
2. Une fois au moins 3 participants ajoutés, cliquer sur **Lancer le tirage**.
3. Pour chaque participant, cliquer sur **Envoyer sur WhatsApp** : l'application s'ouvre avec le destinataire et le message prérempli. Il reste à confirmer l'envoi.
4. Ne pas ouvrir les liens pour préserver la surprise.

### Participant

1. Ouvrir le lien reçu sur WhatsApp.
2. Cliquer sur **Découvrir** pour voir le nom de la personne à qui offrir un cadeau.
3. Garder le nom secret jusqu'à Noël.

## Format des numéros

Les numéros sont acceptés avec ou sans espaces, avec `+` ou `00` devant :

| Saisie | Numéro utilisé |
|---|---|
| `+229 01 45 78 96 32` | `2290145789632` |
| `0145789632` | `2290145789632` (indicatif 229 ajouté) |
| `00229 01 45 78 96 32` | `2290145789632` |

Pour un autre pays, saisir le numéro en format international (ex. `+33 6 12 34 56 78`).

## Technologies

- **HTML** : structure
- **CSS** : interface
- **JavaScript** (sans framework ni dépendance) : gestion des participants, tirage, génération des liens, intégration WhatsApp via `https://wa.me/<numéro>?text=<message>`

## Déploiement

L'application est un fichier unique : `index.html`. Elle doit être **hébergée** pour que les liens générés fonctionnent sur les téléphones des participants. Ouverte depuis un fichier local (`file://`), les liens ne marcheraient que sur l'appareil de l'organisateur.

Exemple avec GitHub Pages :

1. Créer un dépôt et y placer `index.html`.
2. Dans **Settings → Pages**, choisir la branche `main` et le dossier `/ (root)`.
3. Partager l'adresse `https://<utilisateur>.github.io/<depot>/` (ou utiliser directement l'application depuis cette adresse).

Netlify, Vercel ou tout hébergement statique conviennent aussi.

## Fonctionnement technique

- **Tirage** : les participants sont mélangés (Fisher-Yates), puis le mélange est refait tant qu'une personne se retrouve avec elle-même. Tous les tirages valides sont possibles.
- **Lien privé** : l'attribution `{donneur, receveur}` est encodée en base64url dans la partie `#` de l'adresse. Rien n'est envoyé à un serveur.
- **WhatsApp** : l'envoi n'est pas automatique. WhatsApp s'ouvre avec le message prérempli et l'organisateur confirme.

## Limites connues

- **Confidentialité** : sans backend, l'attribution est contenue dans le lien. Le base64 n'est pas un chiffrement : quelqu'un qui sait décoder un lien peut lire son contenu, y compris l'organisateur. L'application est conçue pour un cadre familial de confiance, pas pour garantir un secret absolu.
- **Un tirage = des liens à renvoyer** : refaire le tirage génère de nouveaux liens. Les anciens restent valides mais donnent l'ancien résultat.
- **Données locales** : la liste des participants (noms et numéros) est stockée dans le navigateur de l'organisateur. La retirer de la liste ou vider les données du navigateur l'efface.

## Pistes d'amélioration

- Exclure certaines paires (couples, parents/enfants) du tirage
- Ajouter un budget et une date d'échange dans le message
- Chiffrer l'attribution avec un mot de passe partagé
- Ajouter un bouton pour vider toute la liste

## Structure du projet

```
.
├── index.html   # application complète (HTML + CSS + JavaScript)
└── README.md
```
