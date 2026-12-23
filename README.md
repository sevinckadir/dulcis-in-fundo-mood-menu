# Dulcis in Fundo — Mood-led Restaurant Concept

**Course project:** Restaurant website and service-area management system  
**Concept:** An intimate dining room where guests explore a menu through six moods.  
**Live website:** https://sevinckadir.github.io/dulcis-in-fundo-mood-menu/  
**Service management:** https://sevinckadir.github.io/dulcis-in-fundo-mood-menu/servis.html

## 1. Restaurant website

The public-facing website is `index.html`. It includes:

- The restaurant identity, logo mark and the story behind the name and logo.
- A mood-based menu with 12 dishes, descriptions, prices and food photographs.
- Restaurant capacity: 12 tables, 48 seats, approximately 150 m² and an estimated 90 guests per day.
- Chef-owner and team information.
- Restaurant atmosphere photographs, including exterior and interior references.
- Location and contact information.
- An embedded 30-second promotional motion film (`promo-film.html`).
- A link to the separate staff service desk.

**Project transparency:** Dulcis in Fundo is a fictional coursework concept. The Lyon address, contact details and chef-owner profile are illustrative placeholders. Capacity and staffing figures are planning estimates. Photographs are visual references and do not represent a real operating venue.

## 2. Service management system

The staff-only demonstration interface is a separate page: `servis.html`.

It supports:
- 12 table records with available, occupied, reserved and cleaning statuses.
- Guest counts, mood notes, assigned servers and table-level order notes.
- Adding, changing quantities and removing menu items from an open table check.
- Payment recording and closing a table service.
- Daily revenue, completed table services, average service duration and revenue per completed table.
- A team view with eight planned employees and three floor servers.
- A service-history view.
- Local browser storage, with an optional Firebase / Cloud Firestore integration.

The service desk is independent from the restaurant menu page. The website links to it, and the service desk links back to the website.

## 3. Run and publish

Both HTML pages are in the repository root and are published through GitHub Pages:

- `index.html` — restaurant website
- `servis.html` — service management
- `promo-film.html` — embedded promotional motion film
- `firebase-config.js` — public Firebase web-app configuration
- `firestore.rules` — suggested Firestore security rules

To publish changes, push or commit them to the `main` branch. In GitHub, open **Settings → Pages** and select **Deploy from a branch**, branch **main**, folder **/(root)**.

## 4. Optional Firebase setup

The service desk works with browser local storage without Firebase. To enable shared cloud data:

1. Open the Firebase project configured in `firebase-config.js`.
2. Enable **Authentication → Google**.
3. Create a **Cloud Firestore** database.
4. Deploy the rules in `firestore.rules` from the Firebase console or Firebase CLI.
5. Add the GitHub Pages domain to Firebase Authentication's authorized domains.

The current rules allow authenticated users to read and write the service-state document. For a real restaurant, restrict access further to approved staff accounts before using real customer or business data. The included project is a classroom demonstration and should use sample data only.

## 5. Group collaborators and submission

If this is a group project, add every group member as a collaborator in **GitHub → Settings → Collaborators**. Collaborator invitations require each member's GitHub username.

Submit the two live HTML links above and the website similarity report. The similarity percentage is calculated by the institution's similarity-checking system; it cannot be guaranteed by the source code or repository. Review the report and cite any external material required by the course.
