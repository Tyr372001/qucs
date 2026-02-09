# QuCS - Quantum Computing & Security Workshop Website

<div align="center">

![QuCS Banner](https://img.shields.io/badge/QuCS-Quantum%20Computing%20%26%20Security-blue?style=for-the-badge)
![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react)
![Vite](https://img.shields.io/badge/Vite-5.4.2-646CFF?style=for-the-badge&logo=vite)
![TailwindCSS](https://img.shields.io/badge/Tailwind-3.4.1-38B2AC?style=for-the-badge&logo=tailwind-css)

**A Five Day Workshop on Quantum Computing & Security**  
*@ Central University of Tamilnadu*

[Live Demo](#) • [Documentation](#features) • [Report Bug](#contributing)

</div>

---

## 📋 Table of Contents

- [About The Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running Locally](#running-locally)
- [Project Structure](#project-structure)
- [Components Overview](#components-overview)
- [Customization](#customization)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)
- [Acknowledgments](#acknowledgments)

---

## 🎯 About The Project

**QuCS** is a modern, responsive website designed for a **Five-Day Workshop on Quantum Computing & Security** organized by **IITM C DOT Samgnya Technologies Foundation** (under the National Quantum Mission, DST) and **Central University of Tamilnadu**.

The website showcases the complete workshop schedule spanning from **March 9-13, 2026**, featuring renowned speakers from prestigious institutions across India, covering topics from quantum fundamentals to advanced security applications.

### 🌟 Workshop Dates
**March 9-13, 2026** | **Central University of Tamilnadu**

### 🎓 Organized By
- **IITM C DOT Samgnya Technologies Foundation** (National Quantum Mission, DST)
- **Central University of Tamilnadu**

---

## ✨ Features

### 🎨 Design & UI/UX
- ✅ **Mobile-First Responsive Design** - Optimized for all screen sizes
- ✅ **Smooth Animations** - Powered by Framer Motion
- ✅ **Interactive Elements** - Hover effects, scroll animations, and transitions
- ✅ **Modern Glassmorphism** - Backdrop blur and transparency effects
- ✅ **Gradient Text Effects** - Animated gradients for visual appeal
- ✅ **Accessibility** - ARIA labels and semantic HTML

### 📱 Sections
- **Hero Section** - Eye-catching landing with animated title and famous Feynman quote
- **About Section** - Workshop overview and objectives
- **Schedule/Timeline** - Interactive 5-day schedule with session details
- **Speakers Section** - Showcasing expert speakers with their credentials
- **Gallery** - Event photos and moments (if applicable)
- **Contact Section** - Registration and inquiry information

### 🔧 Technical Features
- ⚡ **Lightning Fast** - Built with Vite for optimal performance
- 🎭 **Lazy Loading** - Video and image optimization
- 📊 **SEO Optimized** - Meta tags and semantic structure
- 🌐 **Cross-Browser Compatible** - Works on all modern browsers
- 📦 **Modular Components** - Reusable and maintainable code
- 🎬 **Background Video** - Desktop-optimized with mobile fallback

---

## 🛠️ Tech Stack

### Core Technologies
- **[React 18.3.1](https://react.dev/)** - UI library
- **[Vite 5.4.2](https://vitejs.dev/)** - Build tool and dev server
- **[TailwindCSS 3.4.1](https://tailwindcss.com/)** - Utility-first CSS framework

### Libraries & Tools
- **[Framer Motion 11.11.17](https://www.framer.com/motion/)** - Animation library
- **[React Router DOM 6.28.0](https://reactrouter.com/)** - Client-side routing
- **[Lucide React 0.469.0](https://lucide.dev/)** - Icon library
- **[React Icons 5.3.0](https://react-icons.github.io/react-icons/)** - Additional icons

### Development Tools
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v18.0.0 or higher)
- **npm** (v9.0.0 or higher) or **yarn**

Check your versions:
```bash
node --version
npm --version
```

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/qucs-workshop.git
   cd qucs-workshop
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

### Running Locally

1. **Start the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

2. **Open your browser**
   Navigate to `http://localhost:5173`

3. **Build for production**
   ```bash
   npm run build
   # or
   yarn build
   ```

4. **Preview production build**
   ```bash
   npm run preview
   # or
   yarn preview
   ```

---

## 📁 Project Structure

```
qucs-workshop/
├── public/
│   ├── hero_bg_Loop_3.mp4      # Hero background video
│   ├── lab-wallpaper.jpg       # Mobile fallback image
│   └── favicon.ico
├── src/
│   ├── assets/
│   │   ├── iitmcdotlogo.png    # IITM C DOT logo
│   │   └── cutnlogo.png        # CUTN logo
│   ├── components/
│   │   ├── Header.jsx          # Floating header with logos
│   │   ├── HeroSection.jsx     # Hero landing section
│   │   ├── AboutSection.jsx    # Workshop overview
│   │   ├── TeamPreview.jsx     # Schedule/Timeline
│   │   ├── SpeakersSection.jsx # Speaker profiles
│   │   ├── Gallery.jsx         # Photo gallery
│   │   └── ContactSection.jsx  # Contact/Registration
│   ├── hooks/
│   │   └── useInView.js        # Intersection Observer hook
│   ├── App.jsx                 # Main application component
│   ├── main.jsx                # Application entry point
│   └── index.css               # Global styles
├── .gitignore
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
└── README.md
```

---

## 🧩 Components Overview

### Header.jsx
- **Floating institutional logos** (IITM C DOT & CUTN)
- **Animated glow effects** and pulse rings
- **Responsive layout** - Stacked on mobile, horizontal on desktop
- **Scroll-aware** - Fades out on scroll

### HeroSection.jsx
- **Animated title** - "QuCS" with gradient effects
- **Background video** (desktop) with image fallback (mobile)
- **Famous Feynman quote** with shine effect
- **Scroll indicator** animation

### TeamPreview.jsx
- **5-day interactive schedule**
- **Session cards** with speaker information
- **Modal view** for detailed day schedules
- **Color-coded themes** for each day

### SpeakersSection.jsx
- **Speaker profiles** with credentials
- **Institution affiliations**
- **Hover effects** and animations

---

## 🎨 Customization

### Changing Colors

Edit `tailwind.config.js` to customize the color scheme:
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#06b6d4',    // Cyan
        secondary: '#3b82f6',  // Blue
        accent: '#8b5cf6',     // Purple
      }
    }
  }
}
```

### Updating Content

1. **Workshop Details** - Edit `HeroSection.jsx`
2. **Schedule** - Modify the `scheduleData` array in `TeamPreview.jsx`
3. **Speakers** - Update speaker information in `SpeakersSection.jsx`
4. **Logos** - Replace images in `src/assets/`

### Adding New Sections

Create a new component in `src/components/` and import it in `App.jsx`:
```jsx
import NewSection from './components/NewSection';

function App() {
  return (
    <>
      {/* ... other sections ... */}
      <NewSection />
    </>
  );
}
```

---

## 🌐 Deployment

### Deploying to Vercel

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Ready for deployment"
   git push origin main
   ```

2. **Deploy on Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Import your GitHub repository
   - Click "Deploy"

### Deploying to Netlify

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy**
   - Go to [netlify.com](https://netlify.com)
   - Drag and drop the `dist` folder
   - Or connect your GitHub repository

### Deploying to GitHub Pages

1. **Install gh-pages**
   ```bash
   npm install --save-dev gh-pages
   ```

2. **Update package.json**
   ```json
   {
     "homepage": "https://yourusername.github.io/qucs-workshop",
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     }
   }
   ```

3. **Update vite.config.js**
   ```javascript
   export default defineConfig({
     base: '/qucs-workshop/',
     // ... rest of config
   })
   ```

4. **Deploy**
   ```bash
   npm run deploy
   ```

---

## 🤝 Contributing

Contributions are what make the open source community amazing! Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines
- Follow the existing code style
- Use meaningful commit messages
- Test your changes thoroughly
- Update documentation as needed

---

## 📄 License

Distributed under the MIT License. See `LICENSE` file for more information.

---

## 📞 Contact

**Workshop Organizers:**
- **IITM C DOT Samgnya Technologies Foundation**
- **Central University of Tamilnadu**

**Project Maintainer:**
- Your Name - [@yourtwitter](https://twitter.com/yourtwitter)
- Email: your.email@example.com

**Project Link:** [https://github.com/yourusername/qucs-workshop](https://github.com/yourusername/qucs-workshop)

---

## 🙏 Acknowledgments

### Workshop Speakers
Special thanks to all the distinguished speakers participating in this workshop from:
- IBM India
- SRM Institute of Science and Technology
- IIITDM Kurnool
- Anuthantra Private Limited
- Presidency University
- Coimbatore Institute of Technology
- NISER Bhubaneswar
- SASTRA University
- IIT Madras
- IIIT Kottayam
- SETS India Chennai
- IIIT Dharwad
- And many more prestigious institutions

### Inspiration
> *"Nature isn't classical, and if you want to make a simulation of nature, you'd better make it quantum mechanical."*  
> — **Richard Feynman**

### Resources & Libraries
- [React Documentation](https://react.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Framer Motion](https://www.framer.com/motion/)
- [Vite](https://vitejs.dev/)
- [Lucide Icons](https://lucide.dev/)

---

<div align="center">

### ⭐ Star this repo if you found it helpful!

Made with ❤️ for the Quantum Computing Community

**QuCS 2026** | Empowering the Next Generation of Quantum Technologists

</div>
