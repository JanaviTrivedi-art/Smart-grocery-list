<div align="center">
  <h1>Goodthings</h1>
  <p><strong>A calmer way to manage your kitchen.</strong></p>
  <p>Keep track of pantry stock, spot food that needs using, and plan your next grocery run — all in one responsive app.</p>
  <p>
    <a href="#screenshots">Screenshots</a> ·
    <a href="#features">Features</a> ·
    <a href="#getting-started">Getting started</a>
  </p>
</div>

---

## Overview

Goodthings is a lightweight grocery and pantry manager designed for everyday use. It brings pantry inventory, expiry reminders, low-stock suggestions, and a reusable shopping list into one simple interface.

The app is local-first: your pantry and list are saved in your browser, so the demo works without an account, database, or external service.

## Screenshots

<table>
  <tr>
    <td width="50%">
      <strong>01 · Overview dashboard</strong><br>
      <img src="public/images/01-overview-dashboard.jpeg" alt="Goodthings overview dashboard with pantry counts, restock suggestions, and grocery list" width="100%">
    </td>
    <td width="50%">
      <strong>02 · Pantry inventory</strong><br>
      <img src="public/images/02-pantry-inventory.jpeg" alt="Pantry inventory with quantities and freshness statuses" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>03 · Add a pantry item</strong><br>
      <img src="public/images/03-add-pantry-item.jpeg" alt="Form for adding a pantry item, quantity, unit, category, and expiry date" width="100%">
    </td>
    <td width="50%">
      <strong>04 · Pantry item added</strong><br>
      <img src="public/images/04-pantry-item-added.jpeg" alt="Pantry inventory after adding an item" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>05 · Grocery list</strong><br>
      <img src="public/images/05-grocery-list.jpeg" alt="Grocery list with items ready for the next shopping trip" width="100%">
    </td>
    <td width="50%">
      <strong>06 · Add a grocery item</strong><br>
      <img src="public/images/06-add-grocery-item.jpeg" alt="Form for adding an item to the grocery list" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>07 · Grocery list detail</strong><br>
      <img src="public/images/07-grocery-list-detail.png" alt="Grocery list with item quantities and picked-up count" width="100%">
    </td>
    <td width="50%"></td>
  </tr>
</table>

## Features

- **Pantry inventory:** Add, edit, and remove items with quantity, unit, category, and optional expiry date.
- **Freshness at a glance:** Identify expired items, items expiring soon, and items with no expiry date.
- **Low-stock reminders:** Get simple restock suggestions when pantry quantities are running low.
- **Grocery list:** Add items manually, update quantities, and mark items as bought or unbought.
- **Quick restocking:** Add a pantry suggestion to the grocery list directly.
- **Local persistence:** Changes remain saved after refreshing the page in the same browser.
- **Demo reset:** Restore the sample pantry and list at any time.
- **Responsive interface:** Navigate and manage items on desktop and narrow mobile screens.

## Getting started

### Requirements

- Node.js 20.9 or newer
- npm

### Run the development app

```bash
npm install
npm run dev
```

Local link for my current setup: [http://localhost:3001](http://localhost:3001).

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run lint` | Check the project with ESLint |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |

## Project structure

```text
src/
  app/                 Next.js route, layout, and global styles
  components/          Grocery and pantry experience
public/
  images/              Project screenshots
```

## Data and privacy

Pantry and grocery-list data are stored in the browser's local storage. They are specific to the current browser and device and are not synced to an account or server. Clearing browser storage removes saved app data; **Reset demo** restores the sample data.

## Built with

- Next.js
- React
- TypeScript
- Tailwind CSS

---

<div align="center">
  <sub>Thoughtful kitchen tracking, with less waste and more wonderful.</sub>
</div>
