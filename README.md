# Sachin Kumar | Frontend Developer

> A high-performance, responsive web application built with a modern frontend stack.

## 💡 About the Project

This project is built with developer experience and performance in mind. It utilizes a highly modular component architecture and strict typing to ensure a robust, scalable, and SEO-friendly web presence.

### 🚀 Tech Stack & Features

- 🔥 **Framework:** [Next.js](https://nextjs.org) (App/Pages Router)
- 🎨 **Styling:** [Tailwind CSS](https://tailwindcss.com) with PostCSS integration
- 🎉 **Language:** [TypeScript](https://www.typescriptlang.org) with Strict Mode enabled
- ✏️ **Code Quality:** ESLint (NextJS Core Web Vitals config) & Prettier
- 🦊 **Git Hooks:** Husky & Lint-staged for pre-commit formatting
- 🤖 **SEO:** Pre-configured metadata, JSON-LD, and Open Graph tags
- ⚙️ **Optimization:** Bundler Analyzer, Minified HTML/CSS, Cache busting

## 📂 Project Structure

The project follows an atomic design principle, separating logical components from templates and pages.

```text
.
├── public               # Static assets (images, favicons)
├── src
│   ├── background       # Background UI components
│   ├── button           # Reusable button components
│   ├── cta              # Call-to-action sections
│   ├── feature          # Feature showcase components
│   ├── footer           # Footer layout
│   ├── hero             # Hero section components
│   ├── layout           # Main layout wrappers
│   ├── navigation       # Navbar and routing components
│   ├── pages            # Next.js route pages
│   ├── styles           # Global CSS and Tailwind directives
│   ├── templates        # Page templates combining atomic components
│   └── utils            # Helper functions and configurations
├── tailwind.config.js   # Tailwind design system config
└── tsconfig.json        # TypeScript configuration