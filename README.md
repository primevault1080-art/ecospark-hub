# EcoSpark Hub

An internal hub website for **EcoSpark Innovations**. It helps the team see what equipment is available, who has it, and where company files are kept.

- **Live site:** -
- **Built by:** Arya Weligodapola, Dharmapala Vidyalaya Pannipitiya

## What it does

EcoSpark Hub has three pages that share one navigation bar and one dark design.

### Home (`index.html`)
- Greeting and quick stats: items tracked, available, in use, and files organized
- **Check gear** and **Find a file** shortcuts
- **Out right now**: who has which item and for how many days
- Pinned files and recently opened files

### Inventory (`inventory.html`)
- Item cards with a category icon, location, and a green **Available** or orange **In use** badge
- Search by name, category, location, or person
- Status and category filters, plus live counters
- **Check out** asks who is taking the item and records the date, so the card shows "In use by Priya since 21 Dec 2026"
- Add, edit, and delete items

### Files (`files.html`)
- Folders: Project Docs, Design Notes, Guides, and Meeting Notes
- Breadcrumb trail (for example, Home › Design Notes)
- Search across all file names and tags, and filter by tag
- Grid and list views, and sorting by date, name, or type
- Pin favorites, a recently opened section, and a dropdown to move files between folders
- Add and delete file entries

### Design and usability
- Responsive layout: cards reflow from several columns to one, and the menu collapses on phones
- Large tap targets, visible keyboard focus, and labeled inputs
- Press `/` on the Inventory or Files page to jump to the search bar
- Short confirmation messages when something changes

## Tech

- HTML, CSS, and JavaScript only. There are **no frameworks, no build step, and no dependencies to install**.
- Data is saved in the browser with `localStorage`.
- Files in the Files page are demo records (name, folder, tag, date), not real uploads.

## How to run it locally

### Option A: open the files directly
1. Download or clone this repository.
   - To clone: `git clone https://github.com/primevault1080-art/ecospark-hub.git`
   - Or click **Code → Download ZIP** on GitHub, then unzip the folder.
2. Open the `ecospark-hub` folder.
3. Double-click `index.html`. It opens in your default browser.
4. Use the navigation bar to move between Home, Inventory, and Files.

There are no dependencies, so there is nothing to install.

### Option B: run a small local server (recommended)
Some browsers store saved data separately for each file when pages are opened straight from a folder. A local server makes all three pages share the same saved data, as they do on the live site.

1. Install [Python 3](https://www.python.org/downloads/) if you don't have it.
2. Open a terminal in the project folder.
3. Run: `python -m http.server 8000`
   - On some systems, use `python3` instead of `python`.
4. Open `http://localhost:8000` in your browser.
5. Press `Ctrl + C` in the terminal to stop the server.

You can also use the **Live Server** extension in VS Code: right-click `index.html` and choose **Open with Live Server**.

## Project structure

```
ecospark-hub/
├── index.html       Home dashboard
├── inventory.html   Inventory tracker
├── files.html       File and document organizer
└── README.md        This file
```

Each page contains its own CSS and JavaScript, so any page can be opened on its own.

## Notes on the data

- Sample items and files load the first time you visit.
- Your changes are saved in your browser only. They are not shared between devices or visitors.
- Use **Reset to sample data** at the bottom of the Inventory or Files page to start over.

## Browser support

Works in current versions of Chrome, Edge, Firefox, and Safari, on desktop and mobile.

## How this was built

I built EcoSpark Hub with HTML, CSS, and JavaScript.

## Hosting

The site is hosted on GitHub Pages at https://primevault1080-art.github.io/ecospark-hub/ .
