# Knowledge Base App

A pixel-accurate React + Tailwind CSS implementation of the Worcspace Knowledge Base UI — built as a front-end developer assignment.

---

## 📸 Screenshots

| Screen 1 – Knowledge Base Home | Screen 2 – Create New Modal |
|---|---|
| Grid of knowledge base cards with sidebar and header | Right-side drawer with form fields |

---

## 🛠️ Tech Stack

- **React 18** (functional components + hooks)
- **Tailwind CSS** (utility-first styling)
- **Lucide React** (icon library)

---

## 📁 Folder Structure

```
knowledge-base-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Header.jsx          # Top navigation bar
│   │   ├── Sidebar.jsx         # Left navigation sidebar
│   │   ├── KnowledgeBasePage.jsx  # Main page with grid + search
│   │   ├── KnowledgeCard.jsx   # Individual card component
│   │   ├── CreateModal.jsx     # "Create New" drawer/modal
│   │   └── Pagination.jsx      # Bottom pagination controls
│   ├── App.jsx                 # Root layout
│   ├── index.js                # React entry point
│   └── index.css               # Tailwind directives + global styles
├── tailwind.config.js
├── package.json
└── README.md
```

## ✅ Features Implemented

- [x] Pixel-accurate UI from Figma design
- [x] Responsive layout with fixed Header + Sidebar
- [x] Knowledge Base card grid (3 columns)
- [x] Search bar to filter cards
- [x] **"Create New" button** — opens right-side drawer
- [x] Create form with Name, Description, Vector Store, LLM Embedding Model
- [x] New cards appear in the grid after creation
- [x] Three-dot menu on each card (Edit / Delete options)
- [x] Pagination controls with rows-per-page selector
- [x] Primary color: `#4F46E5`, Secondary: `#1E1B4B`
- [x] Clean component-based architecture
- [x] Reusable components with proper naming conventions

---

## 🎨 Design Tokens

| Token | Value |
|---|---|
| Primary Color | `#4F46E5` |
| Secondary / Dark | `#1E1B4B` |
| Font | Inter |
| Border Radius | `rounded-md` (6px) |
| Card Border | `border-gray-200` |
