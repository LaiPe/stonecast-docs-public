---
title: Changelog
status: public
updated: 2026-12-05
slug: /changelog
lang: en
description: "All notable changes to Stonecast, version by version."
---

# Changelog

All notable changes to Stonecast are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.1] - 2026-08-11

### Added

- Interface available in English and French: admin dashboard and public site (buttons, labels, messages, navigation). Choose the language with the `NEXT_PUBLIC_LOCALE` environment variable (`en` by default), then redeploy. Content you enter in the admin is not translated. See the installation guide.
- Background videos respect the visitor's data saver and reduced motion settings: the poster image is shown instead of the video.

### Changed

- Agency license: one license token is issued for each deployment domain. See the customization guide.

### Fixed

- Builds failing or hanging on database timeouts.
- Contact form fields on small screens.
- A leftover debug message in the server logs.

### Security

- Framework and dependencies updated, including Next.js 16.3 and React 19.2.8, to address published vulnerabilities. Updating is recommended.

## [0.5.0] - 2026-05-31

First commercial release.

### Added

- Contacts inbox in the admin: search, unread filter, pagination, full message in a side panel with a reply link. Messages are marked as read when opened. Adapted to desktop, tablet and mobile.
- Overview dashboard: unread messages count, the five latest messages, homepage completion progress.
- Customization tabs show a loading placeholder while the next tab opens.

### Changed

- Admin sidebar: collapsible on desktop (icons only, or icons and labels), bottom bar with a menu on mobile.
- Product pages: the product selector is paginated, six products per page. The selected product is kept in the page address, so a shared link opens on the same product.
- Mobile navigation menu paginated, four links per page.
- Call to action: the button always reads "Contact us" and scrolls to the contact form. Its label is no longer editable.

### Removed

- Customer registration, customer dashboard and customer login. The login page is reserved for the administrator. Customer accounts are planned for a future version, see the roadmap.

## [0.4.0-beta] - 2026-05-26

### Added

- Media library in the admin: every uploaded file in one place, where it is used, replacement, and protection against deleting a file still in use.
- Video thumbnails generated on upload, and a full-screen media viewer in the library.
- Four color themes, Navy, Deep Forest, Obsidian and Bordeaux, selectable in Customization, Brand tab.
- Testimonials and FAQ sections, editable and reorderable by drag and drop.
- SEO settings: meta description and Open Graph image.
- Legal page with editable business name, address and legal email.
- Social media links in the footer.
- Customization organized in five tabs: Homepage, Brand, SEO, Footer & Socials, Legal.
- Editable footer tagline and contact email.
- Favicon setting in the Brand tab. The logo is used as favicon when none is set.

### Changed

- Every change saved in the admin appears on the public site immediately.
- The media picker recognizes images and videos automatically.

### Fixed

- Branding, SEO, footer and social link changes now update every page of the site.
- More reliable database connections on serverless hosting.
- Saving the same form several times in a row now confirms each save.

## [0.3.0-beta] - 2026-04-29

### Added

- Administration panel with sidebar navigation, behind an administrator login.
- Category and product management: create, edit, delete, with confirmation before deletion.
- One-time administrator account creation on the `/setup` page, protected by the `SETUP_TOKEN` environment variable.
- Contact form: messages are saved and forwarded by email through Resend.
- Image and video uploads with a media picker: library, upload, preview, video preview on hover.
- Logo shown in the header, the footer and the admin sidebar.
- Homepage sections managed from the admin: hero, about, highlighted categories chosen and ordered by drag and drop, call to action. Optional sections can be removed.
- Rich text editor for long-form content.
- Overview page in the admin.

### Security

- Every table protected by row-level security, and every admin action checked against the administrator session.

## [0.2.0-beta] - 2026-04-20

Complete rewrite in Next.js 16, React 19 and strict TypeScript.

### Added

- Product catalog with a page per category.
- Homepage: full-screen hero with an image or video background, about section, product grid, call to action that scrolls to the contact form in the footer.
- Responsive header and footer, mobile navigation menu with links to the categories.
- Login and registration screens, interface only.
- Google Fonts.

## [0.1.0-alpha] - 2024-10-23

The original static website of a real drum rental business, drums-please.fr. Stonecast grew from this use case.

### Added

- Static product catalog: acoustic drums, electronic drums, classical and traditional percussion.
- Product pages with an interactive selector.
- Contact section in the footer, responsive navigation with an animated header and a mobile menu, background video on the homepage.
- Login and registration forms, with client-side validation only.
- Product photos optimized with thumbnails.
