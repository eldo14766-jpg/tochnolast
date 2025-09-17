# CryptoAlerts

## Overview

CryptoAlerts is a gamified quest management system designed as a Telegram mini-app. The application provides an RPG-style interface where users can manage character attributes, complete quests, and track progress through a comprehensive quest system. The app features character progression with XP/leveling, attribute management (physique, mental, success, social, skills), hierarchical quest organization, archive functionality, note-taking capabilities, and admin controls for system configuration.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool for fast development and optimized production builds
- **UI Components**: Comprehensive component library built on Radix UI primitives with shadcn/ui styling system providing accessible, customizable components
- **Styling**: Tailwind CSS with custom CSS variables for theming, supporting both dark and light themes with seamless switching
- **State Management**: TanStack Query (React Query) for server state management, caching, and data synchronization
- **Routing**: Wouter for lightweight client-side routing with minimal bundle impact
- **Animations**: Framer Motion for smooth UI transitions, micro-interactions, and enhanced user experience
- **Form Handling**: React Hook Form with Zod validation for type-safe form management and validation

### Backend Architecture
- **Runtime**: Node.js with Express.js framework providing RESTful API endpoints
- **Language**: TypeScript with ES modules for modern JavaScript features and type safety
- **API Design**: RESTful API architecture with structured route organization and consistent error handling
- **Development Workflow**: Vite integration for hot module replacement during development
- **Error Handling**: Centralized error handling middleware with structured error responses and proper HTTP status codes

### Database Layer
- **ORM**: Drizzle ORM with PostgreSQL dialect for type-safe database operations and migrations
- **Database**: PostgreSQL with Neon serverless database integration for scalable cloud hosting
- **Schema Management**: Drizzle Kit for database migrations, schema management, and version control
- **Storage Pattern**: Interface-based storage abstraction supporting both in-memory and database implementations for flexibility and testing

### Data Models & Schema
- **Profile System**: Single-user profile with character progression including level, XP, cumulative XP, available attribute points, and five core attributes (physique, mental, success, social, skills)
- **Quest Organization**: Hierarchical structure with quest groups containing individual quests, each with configurable XP rewards, attribute point rewards, difficulty rankings (E-SSS), and progress tracking
- **Quest Features**: Advanced quest system supporting recurring quests with configurable frequency (daily, weekly, monthly), deadline management, and multi-step progress tracking
- **Archive System**: Complete quest lifecycle management with archive, restore, and delete operations for completed quests
- **Progress Tracking**: Many-to-many relationship between users and quests tracking completion status, progress values, and archive states
- **Notes System**: Personal note-taking functionality with creation timestamps and content management
- **System Settings**: Global configuration for XP limits, attribute caps, quest reset intervals, and other system-wide parameters

### Authentication & Integration
- **Telegram Integration**: Seamless integration with Telegram Web App SDK for user identification, haptic feedback, and native app features
- **Session Management**: Express session handling with PostgreSQL session store for persistent user sessions
- **Theme Integration**: Automatic theme detection from Telegram app preferences with manual override capability

### User Interface Features
- **Character Visualization**: Custom radar chart component for displaying character attributes in an intuitive visual format
- **Progress Tracking**: Real-time updates for quest completion, XP gain, and attribute changes with smooth animations
- **Responsive Design**: Mobile-first responsive design optimized for Telegram mini-app viewport constraints
- **Admin Panel**: Administrative interface for system settings management, user data modification, and system monitoring
- **Archive Management**: Comprehensive archive system allowing users to review completed quests, restore archived items, and maintain quest history

### Development & Build System
- **Build Tool**: Vite with optimized production builds, code splitting, and asset optimization
- **Type Safety**: Full TypeScript coverage across frontend, backend, and shared schemas with strict type checking
- **Development Environment**: Hot module replacement, error overlays, and development-specific debugging tools
- **Deployment**: Production-ready build system with static asset serving and server-side rendering capabilities

## External Dependencies

### Database Services
- **Neon Database**: Serverless PostgreSQL hosting with automatic scaling and connection pooling
- **Drizzle ORM**: Modern TypeScript ORM for PostgreSQL with migration support and type safety

### Telegram Platform
- **Telegram Web App SDK**: Official SDK for Telegram mini-app integration providing user data, theme information, and platform-specific features
- **Telegram Bot API**: Integration for potential future bot functionality and enhanced user interaction

### UI & Styling Libraries
- **Radix UI**: Comprehensive collection of accessible, unstyled UI primitives for building custom components
- **Tailwind CSS**: Utility-first CSS framework with custom configuration for consistent design system
- **Framer Motion**: Animation library for smooth transitions and interactive elements

### Development Tools
- **Vite**: Next-generation frontend build tool with fast development server and optimized production builds
- **TypeScript**: Type-safe JavaScript development with strict type checking and modern language features
- **React Query**: Powerful data synchronization library for server state management and caching