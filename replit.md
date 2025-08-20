# Overview

Ishchi-Admin Topshiriqlar Tizimi is a comprehensive task management system designed for workers and administrators. The application enables efficient task assignment, tracking, and management with role-based access control. Built as a full-stack web application, it provides a modern interface for creating, updating, and monitoring tasks while offering administrative capabilities for user management and system oversight.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client-side application is built with React 18 and TypeScript, utilizing Vite as the build tool for fast development and optimized production builds. The UI framework leverages shadcn/ui components with Radix UI primitives, styled using Tailwind CSS for consistent and responsive design. State management is handled through TanStack Query (React Query) for server state synchronization and caching, while client-side routing uses Wouter for lightweight navigation.

## Backend Architecture
The server-side implementation uses Express.js with TypeScript, providing a RESTful API architecture. The application supports dual storage options: an in-memory storage system for development/testing and PostgreSQL with Drizzle ORM for production environments. The backend handles user authentication, task management, and administrative operations through well-defined API endpoints.

## Data Layer
Database schema is defined using Drizzle ORM with TypeScript-first approach, ensuring type safety across the application. The schema includes three main entities: users (with role-based access), tasks (with status and priority tracking), and task comments (for collaboration). The system supports both PostgreSQL for production deployments and in-memory storage for development environments.

## UI/UX Design System
The interface implements a cohesive design system using shadcn/ui components with customized styling for task management contexts. Status and priority indicators use color-coded badges, while the layout provides responsive navigation with dashboard, task management, and admin panel views. The system includes dark/light mode support and accessibility considerations.

## Form Handling and Validation
Form management utilizes React Hook Form integrated with Zod for schema validation, ensuring data integrity and user experience consistency. The validation layer extends from shared schemas, providing type-safe forms across user creation, task management, and administrative functions.

## Development and Build Process
The application uses a monorepo structure with shared TypeScript schemas between client and server. Development workflow includes hot module replacement via Vite, TypeScript checking, and production builds optimized for deployment on platforms like Replit and Vercel.

# External Dependencies

## UI and Styling
- **shadcn/ui**: Component library built on Radix UI primitives
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide React**: Icon library for consistent iconography
- **class-variance-authority**: Utility for component variant management

## State Management and Data Fetching
- **TanStack Query**: Server state management and caching
- **React Hook Form**: Form handling and validation
- **Zod**: Schema validation library

## Database and ORM
- **Drizzle ORM**: TypeScript-first ORM for database operations
- **PostgreSQL**: Production database (via @neondatabase/serverless)
- **Neon Database**: Serverless PostgreSQL hosting

## Development and Build Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type system for JavaScript
- **ESBuild**: JavaScript bundler for production builds

## Deployment Platforms
- **Replit**: Primary deployment platform with specific configurations
- **Vercel**: Alternative deployment option with serverless functions

## Date and Time Handling
- **date-fns**: Date utility library for formatting and manipulation

## Session and Authentication
- **connect-pg-simple**: PostgreSQL session store for Express sessions
- **Express Session**: Session management middleware