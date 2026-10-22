Welcome to the ATLAS---Wisdom-Base wiki!

# 🌍 ATLAS — The Infinite Knowledge Library

> *An elite, editorial, all-in-one knowledge and learning web application designed for curiosity-driven study, interdisciplinary exploration, and intellectual growth.*

![Atlas Banner](https://images.unsplash.com/photo-1516979187457-637abb4f9353?auto=format&fit=crop&w=1200&q=80)

## ✨ Overview

**Atlas** is a sophisticated digital workspace that bridges the gap between a digital encyclopedia, a personal study dashboard, and an interactive university. Built with a restrained, academic aesthetic, it prioritizes typography, readability, and modular information architecture over cluttered UI elements.

Whether you want to explore advanced quantum physics, study philosophical frameworks, test your understanding through interactive quizzes, or manage your personal notes and flashcards, Atlas provides a seamless, distraction-free environment.

👉 **Live Demo:** [https://atlas-wisdom-base.base44.app](https://atlas-wisdom-base.base44.app)

---

## 🚀 Key Features

*   📚 **Comprehensive Subject Library:** Deep hierarchical categorization spanning Mathematics, Natural Sciences, Computer Science, Philosophy, Economics, Humanities, and Advanced Frontiers.
*   🛤️ **Structured Learning Paths:** Guided educational tracks with progress tracking and estimated study milestones.
*   🧠 **Interactive Quizzes & Flashcards:** Test comprehension with immediate feedback, detailed explanations, and review decks.
*   📝 **Local-First Personal Knowledge Base:** Create, edit, tag, and pin study notes with full JSON data export and import capabilities.
*   🌓 **Refined Design System:** Immersive light and dark modes built with a warm editorial color palette, clean typography, and responsive layouts.
*   ⚡ **Zero-Backend Architecture:** Runs entirely client-side using local TypeScript/JSON data files and browser `localStorage` for fast, private, and offline-resilient performance.

---

## 🛠️ Tech Stack

*   **Framework:** React (with Vite)
*   **Language:** TypeScript
*   **Styling:** Tailwind CSS
*   **Icons:** Lucide React
*   **State & Persistence:** React Hooks + Browser `localStorage`

---

## 📂 Project Structure

```text
src/
├── components/
│   ├── layout/         # Navigation, sidebar, topbar, mobile nav
│   ├── dashboard/      # Home dashboard & quick stats
│   ├── subjects/       # Subject library & detail views
│   ├── topics/         # Topic explorer & content reader
│   ├── learningPaths/  # Guided curriculum tracks
│   ├── quizzes/        # Interactive quiz engine & scoring
│   ├── flashcards/     # Deck review & card flipping
│   ├── notes/          # Personal knowledge base & markdown export
│   └── analytics/      # Learning progress & activity tracking
├── data/               # Modular static content (subjects, topics, quizzes, resources)
├── hooks/              # Custom storage and state hooks
├── lib/                # Search utilities, persistence helpers, progress calculators
├── types/              # TypeScript interfaces and type definitions
└── styles/             # Global styling and design tokens