# Pocket Arcade Studios - Developer Portal

Welcome to the official developer portal codebase for **Pocket Arcade Studios**, an independent game development studio dedicated to crafting clean, high-performance, and privacy-first mobile mini-games (including Sudoku, Memory Match, Tic Tac Toe, and 2048).

This is a modern, responsive web application built with **React 19** and **Vite 8** featuring interactive canvas animations, audio feedback, glassmorphic styling, and seamless device responsiveness.

---

## 🚀 Key Features

*   **Interactive Particle Background**: High-performance HTML5 canvas particle grid that responds to cursor interaction.
*   **Audio Feedback System**: Click, hover, and modal transition sound effects to enhance user engagement.
*   **Privacy-First Architecture**: Built-in COPPA & GDPR compliant Privacy Policy outlining zero-tracking guarantees.
*   **AdMob app-ads.txt Integration**: Fully configured `app-ads.txt` file served from the web root to authorize Google AdMob monetization.
*   **Fully Responsive Layout**: Premium CSS glassmorphism components optimized for desktop, tablet, and mobile browsers.

---

## 🛠 Tech Stack & Tools

*   **Core Framework**: [React 19](https://react.dev/) (Functional components & hooks)
*   **Build Tool**: [Vite 8](https://vite.dev/) (For ultra-fast dev server and optimized production bundles)
*   **Styling**: Vanilla CSS with custom utility variables & dynamic responsive grid design
*   **Icons**: [Lucide React](https://lucide.dev/)
*   **Linter**: [Oxlint](https://github.com/oxc-project/oxc) (High-performance code quality analysis tool)

---

## 📁 Project Structure

```text
├── public/                 # Static assets copied directly to build root
│   ├── assets/             # Game banners, badges, and company branding logos
│   ├── app-ads.txt         # Google AdMob seller authorization file (dynamically served)
│   ├── favicon.svg         # Tab icon
│   └── icons.svg           # Sprite vector graphics
│
├── src/
│   ├── assets/             # Font weights and internal asset imports
│   ├── components/         # Reusable React components for each section
│   │   ├── HeroSection.jsx
│   │   ├── GamesSection.jsx
│   │   ├── AboutSection.jsx
│   │   ├── FAQSection.jsx
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── InteractiveBackground.jsx # Canvas grid engine
│   │   ├── PlayableDemoSection.jsx
│   │   ├── PrivacyPolicyModal.jsx
│   │   ├── ScrollToTop.jsx
│   │   └── ContactSection.jsx
│   │
│   ├── utils/              # Client-side sound effects and custom react hooks
│   │   ├── soundEffects.js
│   │   └── useScrollReveal.js
│   │
│   ├── App.jsx             # Main container bringing all sections together
│   ├── main.jsx            # Entry point for React 19 rendering
│   └── index.css           # Global custom CSS rules, animations, and color design tokens
│
├── vite.config.js          # Vite configurations
└── package.json            # Scripts & project dependencies
```

---

## ⚙️ Configuration & AdMob Setup

The developer website serves the mandatory Google `app-ads.txt` file at the root level to establish advertising ownership of your mobile applications.

### Google `app-ads.txt`
The file is located at [public/app-ads.txt](file:///d:/Project/psa/psa-frontend/public/app-ads.txt) and contains:
```text
google.com, pub-2857903622287662, DIRECT, f08c47fec0942fa0
```
*   **pub-2857903622287662**: Pocket Arcade Studios' verified AdMob Publisher ID.
*   **f08c47fec0942fa0**: Google's fixed AdExchange identifier.

When deploying the production bundle, this file is placed at `https://<your-developer-domain>/app-ads.txt`. Ensure this exact URL is declared under the **Developer Website** field of your Google Play Store store listings.

---

## 💻 Developer Guide

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation
Clone the repository, navigate to the folder, and install all dependencies:
```bash
npm install
```

### Running Locally
To launch the development server with Hot Module Replacement (HMR):
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

### Linting
To check the codebase for syntax guidelines and perform quick static analysis using Oxlint:
```bash
npm run lint
```

### Build for Production
To bundle and optimize the application assets for live server hosting:
```bash
npm run build
```
This generates an optimized static bundle inside the `dist` directory.

### Preview Production Build
To spin up a local preview server for the built project inside `dist`:
```bash
npm run preview
```
