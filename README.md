# Alex Rivers — Modern Web Developer Portfolio

A sleek, responsive, and high-performance personal portfolio website built with pure semantic HTML5, modern Vanilla CSS3, and modular Vanilla JavaScript. Designed specifically for web developers to showcase projects, skills, engineering background, and contact details with rich animations and interactive UI components.

---

## 🚀 Live Demo & Repository

- **GitHub Repository**: [https://github.com/zohn-25/codeorbittech-task-personal-portfolio.git]

---

## 🛠️ Technologies Used

- **HTML5**: Semantic markup, OpenGraph metadata, SEO optimization, and WCAG accessibility standards.
- **CSS3 (Vanilla)**:
  - Custom CSS Design System with CSS variables and design tokens
  - Modern Glassmorphism & Neon Gradient accents
  - Responsive Grid & Flexbox layouts
  - Keyframe animations, hover micro-interactions, and custom scrollbars
  - Media queries for Mobile (<640px), Tablet (641px–1024px), and Desktop (>1024px)
- **JavaScript (ES6+ Vanilla)**:
  - Dynamic typewriter animation in the Hero header
  - Interactive project & skills category filtering
  - Interactive project detail modal popup with backdrop dismissal
  - Contact form with real-time field validation, loading spinner, and toast notifications
  - One-click copy email to clipboard utility
  - Sticky glassmorphism header with active section scroll-spy
  - Responsive mobile hamburger navigation drawer
- **Icons & Typography**:
  - **Fonts**: Google Fonts (*Outfit*, *Plus Jakarta Sans*, *Fira Code*)
  - **Icons**: RemixIcon CDN
  - **Graphics**: Resolution-independent vector SVG illustrations & mockups

---

## 📂 Project Structure

```
personal-portfolio/
├── index.html                   # Main semantic HTML structure & sections
├── README.md                    # Project documentation and setup guide
├── css/
│   └── style.css                # Custom design system, styling, animations & queries
├── js/
│   └── main.js                  # Pure JavaScript interactivity & logic
└── assets/
    └── images/
        ├── avatar.svg           # Developer portrait vector illustration
        ├── project-1.svg        # DevPulse analytics platform mockup
        ├── project-2.svg        # CloudSphere e-commerce store mockup
        ├── project-3.svg        # NexusUI component library mockup
        └── project-4.svg        # TaskFlow Kanban sprint board mockup
```

---

## 💻 Setup & Installation Instructions

No build steps or package installations are required! You can run this project directly in any browser.

### Option 1: Direct File Open
Simply double-click `index.html` or open it with your favorite web browser (Chrome, Firefox, Safari, Edge).

### Option 2: Run with a Local Server (Recommended)

#### Using Python:
```bash
# Python 3
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

#### Using Node.js / npx:
```bash
# Using serve
npx serve .

# Or using http-server
npx http-server . -p 8000
```

#### Using VS Code / IDE:
Use the **Live Server** extension and click **"Go Live"** from the bottom status bar.

---

## 🎨 Sections Included

1. **Header & Navigation**: Brand logo, smooth-scroll menu, resume CTA, and responsive mobile drawer.
2. **Hero Section**: Glowing availability badge, animated role typewriter, value proposition, quick stats, and social links.
3. **About Me**: Developer story, location & status badges, and 4 engineering pillars.
4. **Skills Matrix**: Categorized tech stack tabs (Frontend, Backend, Tools) with animated proficiency bars.
5. **Featured Projects**: Filterable project gallery with live preview modal dialogs and source links.
6. **Experience & Milestones**: Chronological timeline of roles and measurable achievements.
7. **Contact & Connect**: Direct copyable contact cards and an interactive validated contact form with toast feedback.
8. **Footer**: Quick navigation links, copyright, and smooth back-to-top floating button.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
