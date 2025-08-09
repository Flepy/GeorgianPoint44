# Georgian Point Restaurant Website

## Overview

This is a restaurant website for Georgian Point, a Georgian cuisine restaurant located in Baku, Azerbaijan. The application is built as a modern full-stack web application showcasing the restaurant's authentic Georgian dishes, ambiance, and services. The website features a sophisticated dark theme with gold accents, presenting menu items, gallery images, contact information, and restaurant details in an elegant single-page application format.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes (August 2025)

- **Multilingual Support**: Added support for English, Russian, and Azerbaijani languages with complete translations
- **Contact Information**: Updated phone number to +994 51 700 70 75
- **Vercel/Netlify Deployment**: Configured project for easy deployment on both Vercel and Netlify platforms with proper build settings
- **Client Separation**: Created separate client configuration for static site deployment
- **Dependency Fix**: Removed problematic tw-animate-css package causing build failures - using standard tailwindcss-animate instead
- **Netlify Configuration**: Added netlify.toml with optimized build settings and SPA redirect rules

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development practices
- **Routing**: Wouter for lightweight client-side routing
- **Styling**: Tailwind CSS with custom design system featuring dark theme, gold accents, and Georgian Point branding
- **UI Components**: Radix UI primitives with shadcn/ui components for consistent, accessible interface elements
- **State Management**: TanStack Query for server state management and data fetching
- **Build Tool**: Vite for fast development and optimized production builds
- **Typography**: Custom font integration with Playfair Display (serif) and Inter (sans-serif)

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript for full-stack type safety
- **API Design**: RESTful API structure with `/api` prefix for all endpoints
- **Request Handling**: Express middleware for JSON parsing, URL encoding, and request logging
- **Error Handling**: Centralized error handling middleware with status code management
- **Development**: Hot reload with Vite integration in development mode

### Data Storage Solutions
- **Database**: PostgreSQL as the primary database
- **ORM**: Drizzle ORM for type-safe database operations and schema management
- **Schema**: Shared schema definitions between client and server in TypeScript
- **Migrations**: Drizzle Kit for database schema migrations
- **In-Memory Storage**: MemStorage implementation for development and testing with user management capabilities

### Authentication and Authorization
- **User Schema**: Basic user model with id, username, and password fields
- **Storage Interface**: Abstracted storage layer supporting user creation, retrieval by ID and username
- **Session Management**: Prepared for session-based authentication (connect-pg-simple dependency present)

### External Dependencies
- **Database Provider**: Neon Database (@neondatabase/serverless) for serverless PostgreSQL
- **UI Framework**: Comprehensive Radix UI component library for accessible primitives
- **Form Handling**: React Hook Form with Zod resolvers for type-safe form validation
- **Date Handling**: date-fns library for date manipulation and formatting
- **Icons**: Lucide React for consistent iconography throughout the application
- **Development Tools**: ESBuild for production bundling, tsx for development execution
- **Styling**: PostCSS with Autoprefixer for CSS processing
- **Carousel**: Embla Carousel for image galleries and content sliders

The architecture follows a monorepo structure with clear separation between client, server, and shared code, enabling efficient development and deployment while maintaining type safety across the entire stack.