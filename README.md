<div align="center">
  <br />
    <a href="https://www.youtube.com/watch?v=E-fdPfRxkzQ" target="_blank">
      <img src="public/images/readme.png" alt="Project Banner">
    </a>
  <br />

  <div>
    <img src="https://img.shields.io/badge/-Three.js-black?style=for-the-badge&logo=three.js&logoColor=white" />
    <img src="https://img.shields.io/badge/-GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=white" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
  </div>

  <h3 align="center">Interactive 3D Portfolio Website</h3>

   <div align="center">
     Build this project step by step with our detailed tutorial on YouTube. Join our community!
    </div>
</div>

## 📋 Table of Contents

1. 🎯 [Overview](#overview)
2. 🤖 [Introduction](#introduction)
3. ⚙️ [Tech Stack](#tech-stack)
4. 🏗️ [Architecture](#architecture)
5. 🔋 [Features](#features)
6. 🤸 [Quick Start](#quick-start)
7. 📖 [Project Structure](#project-structure)
8. 🔗 [Assets & Resources](#links)
9. 🚀 [Next Steps](#more)

## 🎯 <a name="overview">Overview</a>

This is a modern, interactive 3D portfolio website designed for showcasing your work. Whether you're a developer or designer, this project demonstrates professional web development with immersive 3D animations and smooth interactions.

**Perfect for:**
- Developers building portfolio sites
- Designers showcasing creative work
- Freelancers establishing online presence
- Students learning advanced web technologies

## 🤖 <a name="introduction">Introduction</a>

The 3D Portfolio is a cutting-edge personal website featuring:
- Animated 3D scenes with smooth camera transitions
- Interactive model showcases
- Fully responsive design
- Professional animations and micro-interactions

Need help? Join our active community of 50k+ members on Discord for support and collaboration.


## ⚙️ <a name="tech-stack">Tech Stack</a>

| Category | Technology | Purpose |
|----------|-----------|---------|
| **3D Graphics** | Three.js | 3D scene rendering |
| **React 3D** | React Three Fiber | Three.js integration with React |
| **3D Models** | Drei | Pre-built 3D components |
| **Animations** | GSAP | Advanced scroll & interaction animations |
| **Styling** | Tailwind CSS | Responsive UI design |
| **Build Tool** | Vite | Fast project bundling |
| **Framework** | React 19 | UI component library |

## 🏗️ <a name="architecture">Architecture</a>

### System Diagram

```
┌─────────────────────────────────────────┐
│         User Interface (UI)             │
│      Tailwind CSS + React Components    │
└────────────────┬────────────────────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
┌───▼──┐   ┌────▼─────┐ ┌───▼──────┐
│ GSAP │   │ React 3D │ │ Three.js │
│Scroll│   │  Fiber   │ │ Rendering│
└──────┘   └────┬─────┘ └──────────┘
                │
         ┌──────▼──────┐
         │ 3D Models   │
         │ (Drei/GLB)  │
         └─────────────┘
```

### Component Structure

```
App
├── Header/Navigation
├── Hero Section (3D Model)
├── About Section
├── Projects Section (3D Showcases)
├── Contact Section (Form with EmailJS)
└── Footer
```

### Data Flow

| Component | Input | Processing | Output |
|-----------|-------|-----------|--------|
| 3D Scene | Model data | Three.js render | Visual display |
| GSAP | Scroll events | Animation timeline | Animated transitions |
| EmailJS | Form data | Email service | Sent message |
| Tailwind | CSS classes | Style compilation | Responsive layout |

## 🔋 <a name="features">Features</a>

### Visual & Interactive
✨ Animated 3D models with reveal effects  
✨ Realistic lighting and shadow effects  
✨ Smooth scroll-triggered animations (GSAP)  
✨ Micro-interactions for enhanced UX  

### Technical
⚡ Responsive design (mobile, tablet, desktop)  
⚡ Mobile-optimized 3D rendering  
⚡ Clean, reusable component architecture  
⚡ Performance optimized  

### Content Sections
📄 About section with personal narrative  
📄 Projects showcase with 3D interactions  
📄 Contact form with email integration  
📄 Multi-section responsive layout  

## 🤸 <a name="quick-start">Quick Start</a>

### Prerequisites

Ensure you have installed:
- [Git](https://git-scm.com/) - Version control
- [Node.js](https://nodejs.org/en) - JavaScript runtime
- [npm](https://www.npmjs.com/) - Package manager

### Setup Instructions

**1. Install dependencies**
```bash
npm install
```

**2. Configure environment variables**

Create `.env` file in project root:
```env
VITE_APP_EMAILJS_SERVICE_ID=your_service_id
VITE_APP_EMAILJS_TEMPLATE_ID=your_template_id
VITE_APP_EMAILJS_PUBLIC_KEY=your_public_key
```

Get credentials from [EmailJS](https://www.emailjs.com/)

**3. Run the project**
```bash
npm run dev
```

Visit `http://localhost:5173/` in your browser

## 📖 <a name="project-structure">Project Structure</a>

```
3d-portfolio/
├── src/
│   ├── components/       # React components
│   ├── models/           # 3D model files (GLB)
│   ├── assets/           # Images, icons
│   ├── styles/           # Global styles
│   └── App.jsx           # Main component
├── public/
│   └── images/           # Documentation images
├── .env                  # Environment variables
├── package.json          # Dependencies
└── vite.config.js        # Vite configuration
```

## 🔗 <a name="links">Assets & Resources</a>

Access all project resources, 3D models, and code snippets:

<a href="https://jsm.dev/pfolio25-kit" target="_blank">
  <img src="public/images/readme-video-kit.png" alt="Video Kit Banner">
</a>

## 🚀 <a name="more">Next Steps</a>

### Learning Resources

Expand your skills with advanced courses covering detailed explanations, advanced features, and hands-on exercises:

<a href="https://beta.jsmastery.pro/" target="_blank">
  <img src="public/images/readme-bottom.png" alt="Learning Resources">
</a>

### What You'll Learn

- Advanced 3D graphics programming
- React performance optimization
- Animation techniques
- Professional web design patterns
- Full-stack development practices

