---
title: Changelog
status: public
updated: 2026-12-05
slug: /changelog
lang: fr
description: "Toutes les évolutions notables de Stonecast, version par version."
---

# Changelog

Toutes les évolutions notables de Stonecast sont documentées ici.

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), et ce projet respecte le [Versionnage Sémantique](https://semver.org/lang/fr/).

## [0.5.1] - 2026-08-11

### Added

- Interface disponible en anglais et en français : tableau de bord d'administration et site public (boutons, libellés, messages, navigation). Choisissez la langue avec la variable d'environnement `NEXT_PUBLIC_LOCALE` (`en` par défaut), puis redéployez. Les contenus saisis dans l'admin ne sont pas traduits. Voir le guide d'installation.
- Les vidéos de fond respectent les réglages du visiteur pour l'économie de données et la réduction des animations : l'image de couverture remplace la vidéo.

### Changed

- Licence Agency : un jeton de licence est émis pour chaque domaine de déploiement. Voir le guide de personnalisation.

### Fixed

- Builds en échec ou bloqués par des délais d'attente de la base de données.
- Champs du formulaire de contact sur petits écrans.
- Un message de débogage oublié dans les journaux du serveur.

### Security

- Framework et dépendances mis à jour, dont Next.js 16.3 et React 19.2.8, pour corriger des vulnérabilités publiées. La mise à jour est recommandée.

## [0.5.0] - 2026-05-31

Première version commerciale.

### Added

- Boîte de réception des contacts dans l'admin : recherche, filtre des non-lus, pagination, message complet dans un panneau latéral avec un lien de réponse. Un message ouvert est marqué comme lu. Adaptée au bureau, à la tablette et au mobile.
- Tableau de bord : nombre de messages non lus, les cinq derniers messages, progression de la page d'accueil.
- Les onglets de personnalisation affichent un aperçu de chargement pendant l'ouverture de l'onglet suivant.

### Changed

- Barre latérale de l'admin : rétractable sur bureau (icônes seules, ou icônes et libellés), barre en bas de l'écran avec un menu sur mobile.
- Pages produit : le sélecteur de produits est paginé, six produits par page. Le produit sélectionné reste dans l'adresse de la page : un lien partagé ouvre le même produit.
- Menu de navigation mobile paginé, quatre liens par page.
- Appel à l'action : le bouton affiche toujours « Contact us » et fait défiler la page jusqu'au formulaire de contact. Son libellé n'est plus modifiable.

### Removed

- Inscription, tableau de bord et connexion des clients. La page de connexion est réservée à l'administrateur. Les comptes clients sont prévus dans une version future, voir la roadmap.

## [0.4.0-beta] - 2026-05-26

### Added

- Médiathèque dans l'admin : tous les fichiers envoyés au même endroit, leurs emplacements d'utilisation, leur remplacement, et une protection contre la suppression d'un fichier encore utilisé.
- Miniatures vidéo générées à l'envoi, et visionneuse plein écran dans la médiathèque.
- Quatre thèmes de couleur, Navy, Deep Forest, Obsidian et Bordeaux, au choix dans Personnalisation, onglet Marque.
- Sections Témoignages et FAQ, modifiables et réordonnables par glisser-déposer.
- Réglages SEO : méta-description et image Open Graph.
- Page légale avec raison sociale, adresse et e-mail légal modifiables.
- Liens vers les réseaux sociaux dans le pied de page.
- Personnalisation organisée en cinq onglets : Page d'accueil, Marque, SEO, Pied de page et réseaux, Légal.
- Accroche et e-mail de contact du pied de page modifiables.
- Réglage du favicon dans l'onglet Marque. Le logo sert de favicon quand aucun n'est défini.

### Changed

- Chaque modification enregistrée dans l'admin apparaît immédiatement sur le site public.
- Le sélecteur de médias reconnaît automatiquement images et vidéos.

### Fixed

- Les modifications de marque, de SEO, de pied de page et de réseaux sociaux mettent désormais à jour toutes les pages du site.
- Connexions à la base de données plus fiables sur un hébergement serverless.
- Enregistrer plusieurs fois de suite le même formulaire confirme désormais chaque enregistrement.

## [0.3.0-beta] - 2026-04-29

### Added

- Panneau d'administration avec navigation latérale, derrière une connexion administrateur.
- Gestion des catégories et des produits : création, modification, suppression avec confirmation.
- Création unique du compte administrateur sur la page `/setup`, protégée par la variable d'environnement `SETUP_TOKEN`.
- Formulaire de contact : les messages sont enregistrés et transmis par e-mail via Resend.
- Envoi d'images et de vidéos avec un sélecteur de médias : bibliothèque, envoi, aperçu, aperçu vidéo au survol.
- Logo affiché dans l'en-tête, le pied de page et la barre latérale de l'admin.
- Sections de la page d'accueil gérées depuis l'admin : hero, à propos, catégories mises en avant choisies et ordonnées par glisser-déposer, appel à l'action. Les sections facultatives peuvent être retirées.
- Éditeur de texte enrichi pour les contenus longs.
- Page de vue d'ensemble dans l'admin.

### Security

- Toutes les tables protégées par la sécurité au niveau des lignes (row-level security), et chaque action d'administration vérifiée contre la session de l'administrateur.

## [0.2.0-beta] - 2026-04-20

Réécriture complète en Next.js 16, React 19 et TypeScript strict.

### Added

- Catalogue produits avec une page par catégorie.
- Page d'accueil : hero plein écran avec fond image ou vidéo, section à propos, grille de produits, appel à l'action qui fait défiler la page jusqu'au formulaire de contact du pied de page.
- En-tête et pied de page adaptés à tous les écrans, menu de navigation mobile avec des liens vers les catégories.
- Écrans de connexion et d'inscription, interface seule.
- Google Fonts.

## [0.1.0-alpha] - 2024-10-23

Le site statique d'origine d'une vraie activité de location de batteries, drums-please.fr. Stonecast est né de ce cas d'usage.

### Added

- Catalogue produits statique : batteries acoustiques, batteries électroniques, percussions classiques et traditionnelles.
- Pages produit avec un sélecteur interactif.
- Section contact dans le pied de page, navigation adaptée au mobile avec en-tête animé et menu, vidéo de fond sur la page d'accueil.
- Formulaires de connexion et d'inscription, avec validation côté navigateur uniquement.
- Photos produits optimisées, avec miniatures.
