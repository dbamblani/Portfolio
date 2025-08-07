# Overview

This is a full-stack portfolio website application built with React and Express.js that showcases DevOps engineering and data analysis expertise. The application features an interactive 3D portfolio presentation with modern UI components, displaying professional experience, technical skills, projects, and contact information. The frontend uses React Three Fiber for immersive 3D graphics and animations, while the backend provides a RESTful API structure ready for potential user management and data persistence.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

**Framework**: React 18 with TypeScript running on Vite for fast development and optimized production builds.

**3D Graphics Engine**: React Three Fiber (@react-three/fiber) with Three.js for rendering interactive 3D scenes, including particle systems, floating geometric objects, and immersive visual effects. The 3D components are modular and include particle fields, floating cubes, and skill spheres.

**UI Component System**: Comprehensive component library built on Radix UI primitives with custom styling through Tailwind CSS. Includes over 40 pre-built components (buttons, forms, dialogs, navigation, etc.) following modern design patterns and accessibility standards.

**Animation System**: Framer Motion for page transitions, scroll-triggered animations, and interactive element states. Includes both 2D animations for UI elements and 3D animations through framer-motion-3d for Three.js objects.

**State Management**: React Query (@tanstack/react-query) for server state management with built-in caching, synchronization, and error handling. Local state managed through React hooks.

**Styling**: Tailwind CSS with custom configuration for portfolio-specific design tokens, including color schemes, typography scales, and component variants. PostCSS for additional processing.

## Backend Architecture

**Server Framework**: Express.js with TypeScript providing RESTful API endpoints. Currently implements basic user management structure with extensible CRUD operations.

**Development Setup**: Hot reload development server with Vite integration for seamless full-stack development experience.

**API Structure**: Modular routing system with dedicated storage abstraction layer supporting both in-memory and database implementations.

**Error Handling**: Centralized error handling middleware with structured error responses and logging.

## Data Storage Solutions

**Database Schema**: Drizzle ORM with PostgreSQL dialect configured for user management. Schema includes user authentication fields (username, password) with extensible structure for additional entities.

**Storage Abstraction**: Interface-based storage layer (`IStorage`) allowing easy switching between in-memory storage (development) and PostgreSQL (production). Currently implements user CRUD operations with room for expansion.

**Migration System**: Drizzle Kit configured for database schema migrations with automatic generation from TypeScript schema definitions.

## External Dependencies

**Database**: Neon Database (@neondatabase/serverless) for PostgreSQL hosting with serverless scaling capabilities.

**Fonts**: Inter font family (@fontsource/inter) for consistent typography across the application.

**Development Tools**: 
- TSX for TypeScript execution in development
- ESBuild for production bundling
- Replit-specific error overlay for enhanced debugging

**3D Assets**: GLSL shader support through vite-plugin-glsl for custom visual effects and materials.

**Session Management**: Connect-pg-simple for PostgreSQL-backed session storage (configured but not actively implemented).

**Utilities**: Various utility libraries including date-fns for date manipulation, nanoid for ID generation, and clsx/class-variance-authority for conditional styling.