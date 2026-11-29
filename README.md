# React Document Educate JavaScript Frontend

Showing processed raw knowledge output collected on my Grob and Deal Digital Laboratory, designed to develop AI.

## Website Intent

A mobile-first documentation website that displays processed knowledge documents (PDF) collected by the Grob and Deal Digital Laboratory, used for Business Intelligence and AI development.

## Features

- **PDF display**: View documents directly in the browser
- **Mobile first design**: Optimized for phone, responsive to desktop
- **File listing**: List all documents with title, date, and category
- **Hero section**: Main headline and introduction to the lab
- **Introduction section**: What Grob and Deal Digital Laboratory is
- **Business Intelligence usage document**: How documents are used for BI and AI development
- **Footer**: Contact, links, copyright

## Tech Stack

| Library | Usage |
| --- | --- |
| Vite | Build tool and dev server, fast hot reload |
| ReactJS | UI components, state, routing |
| Bootstrap | Mobile-first layout, grid, components |
| React Router DOM | Page navigation |
| React PDF | PDF display in browser |
| Bootstrap Icons | Icons for file list, download, search |

## Project Structure

```
react-document-educate-javascript-frontend/
├── index.html                     # HTML entry point loaded by Vite
├── package.json                   # Project metadata, scripts, dependencies
├── vite.config.js                 # Vite configuration (React plugin, dev server)
├── README.md                      # This file
├── public/                        # Static assets served as-is
│   ├── documents/
│   │   ├── sample.pdf             # Sample PDF document
│   │   └── documents.json         # Document metadata (title, date, category)
│   └── favicon.ico                # Site favicon
└── src/
    ├── main.jsx                   # App entry: router setup, Bootstrap imports
    ├── App.jsx                    # App shell: Navbar, routes, Footer
    ├── App.css                    # App-level styles
    ├── index.css                  # Global styles
    ├── assets/
    │   └── logo.png               # Laboratory logo
    ├── components/
    │   ├── Navbar.jsx             # Top navigation bar
    │   ├── Hero.jsx               # Hero section with headline
    │   ├── Introduction.jsx       # About the Grob and Deal Digital Laboratory
    │   ├── FileList.jsx           # Document list (title, date, category)
    │   ├── PdfViewer.jsx          # In-browser PDF viewer (react-pdf)
    │   ├── BusinessIntelligence.jsx # How documents feed BI and AI development
    │   └── Footer.jsx             # Contact, links, copyright
    ├── pages/
    │   ├── Home.jsx               # Home page (Hero + Introduction + FileList + BI)
    │   └── DocumentDetail.jsx     # Single document page with PDF viewer
    ├── data/
    │   └── documents.js           # Document data helpers / source
    └── utils/
        └── formatDate.js          # Date formatting utility
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Install

```bash
npm install
```

### Run in development

```bash
npm run dev
```

Open the URL shown in the terminal (default: `http://localhost:5173`). With `host: true` in `vite.config.js`, the dev server is also reachable from other devices on your network, handy for testing the mobile-first layout on a phone.

### Build for production

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

## Pages and Routes

| Route | Page | Description |
| --- | --- | --- |
| `/` | Home | Hero, Introduction, FileList, Business Intelligence |
| `/document/:id` | DocumentDetail | PDF viewer for a single document |

## Remote Coding Helper
- Mistral Vibe
- Replit

## License

Copyright (c) Faizal Nurul Firdaus. All rights reserved.
