# Premium Digital Portfolio Platform for a Medical Specialist

This is a modern, highly interactive, and visually appealing portfolio website tailored for a medical specialist (e.g., Neurologist, Surgeon). It focuses on building trust, showcasing expertise, and providing a seamless experience for patients.

## Features Implemented

- **Dynamic Hero Section**: Full-screen modern layout with animated specialty text rotation, interactive CTA buttons, and professional profile presentation.
- **Doctor Profile Dashboard**: Interactive statistics showing years of experience, patient counts, surgeries completed, and success rates with scroll-triggered counters.
- **Interactive Career Timeline**: Vertical scroll-animated timeline displaying educational and professional milestones.
- **Dynamic Services Section**: Filterable service categories with animated cards and detailed modal popups for each service.
- **Appointment Booking Experience**: Frontend-only appointment form with calendar picker, time slots, and success confirmation modal.
- **Patient Testimonials**: Auto-sliding testimonial carousel with touch-swipe support and rating visualization.
- **Medical Articles & Insights**: Blog section with category filtering and interactive cards.
- **Awards & Certifications Gallery**: Interactive showcase of achievements with hover effects.
- **FAQ System**: Expandable accordion design for common patient queries.
- **Contact & Location**: Modern contact layout.
- **Theme Management**: Dark mode and Light mode with user preference saved in Local Storage.
- **Animations & Performance**: Smooth scroll progress indicators, scroll-triggered animations using Framer Motion, and fully responsive layout (Mobile First).

## Folder Structure

```
src/
├── assets/         # Static assets (images, icons)
├── components/     # Reusable React components
│   ├── Appointment/# Booking system components
│   ├── Articles/   # Blog and insights components
│   ├── Awards/     # Certifications gallery
│   ├── common/     # Shared components (Navbar, Footer, SectionHeader)
│   ├── Contact/    # Contact and map section
│   ├── FAQ/        # Accordion FAQ components
│   ├── Hero/       # Hero section with text rotation
│   ├── Services/   # Filterable services cards
│   ├── Stats/      # Animated statistics
│   ├── Team/       # Specialized team showcase
│   ├── Testimonials/# Auto-sliding carousel
│   └── Timeline/   # Career timeline
├── context/        # React context (ThemeContext for Dark/Light mode)
├── hooks/          # Custom React hooks (e.g., useScrollAnimation)
├── layouts/        # Page layouts (MainLayout)
├── pages/          # Main route components (Home)
├── App.jsx         # Main application root
├── index.css       # Tailwind CSS directives and custom variables
└── main.jsx        # React DOM render entry
```

## Technologies Used

- **React.js 19**: Frontend UI library for building component-based interfaces.
- **Vite**: Ultra-fast build tool and development server.
- **Tailwind CSS**: Utility-first CSS framework for rapid and responsive styling.
- **Framer Motion**: Production-ready animation library for smooth scroll animations, transitions, and modals.
- **React Icons**: Comprehensive icon library for UI elements.
- **clsx / tailwind-merge**: Utilities for dynamic classname construction and collision resolution.

## Future Improvements

- **Backend Integration**: Connect the appointment booking system to a Node.js/Express or Firebase backend to manage real schedules and patient data.
- **Authentication**: Add a protected dashboard for the doctor to manage blog posts, approve appointments, and update services.
- **Internationalization (i18n)**: Add multi-language support (e.g., English and Nepali) to serve a wider demographic of patients.
- **SEO Enhancements**: Implement React Helmet for dynamic meta tags and improved search engine visibility for individual blog articles.
- **Performance**: Implement lazy loading for images and code splitting for heavier components to further reduce initial load times.
