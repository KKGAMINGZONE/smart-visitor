# Visitor Management System

## Overview

This is a comprehensive visitor management application built with a modern full-stack architecture. The system handles visitor registration, check-in/check-out processes, visitor tracking, and reporting functionality. It provides a clean, professional interface for managing facility access and maintaining visitor records with real-time statistics and historical data analysis.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development patterns
- **Routing**: Wouter for lightweight client-side routing with five main pages (Dashboard, Register Visitor, Check In/Out, Visitor History, Reports)
- **State Management**: TanStack Query (React Query) for server state management, caching, and synchronization
- **UI Framework**: Radix UI primitives with shadcn/ui components providing accessible, customizable components
- **Styling**: Tailwind CSS with CSS variables for theming, using a neutral color scheme with custom design tokens
- **Form Handling**: React Hook Form with Zod validation for type-safe form management and validation

### Backend Architecture
- **Runtime**: Node.js with Express.js framework for RESTful API endpoints
- **Language**: TypeScript throughout for consistent type safety
- **API Design**: RESTful endpoints following conventional patterns (/api/visitors, /api/visitors/stats, etc.)
- **Error Handling**: Centralized error middleware with structured error responses
- **Development**: Hot reloading with Vite integration and custom logging middleware

### Data Storage Solutions
- **Database**: PostgreSQL configured through Drizzle ORM for type-safe database operations
- **ORM**: Drizzle with Zod schema validation for runtime type checking
- **Connection**: Neon Database serverless PostgreSQL with connection pooling
- **Schema**: Single visitors table with comprehensive fields (ID, contact info, purpose, check-in/out times, status)
- **Migrations**: Drizzle Kit for database schema management and version control

### Database Schema Design
- **Visitor Entity**: Comprehensive visitor record with auto-generated UUID, human-readable visitor ID (VM-YYYY-XXX format), contact information, visit purpose, host assignment, optional company and notes
- **Temporal Tracking**: Separate check-in and check-out timestamps with boolean status flag for current presence
- **Indexing Strategy**: Primary key on UUID with unique constraint on human-readable visitor ID for efficient lookups

### Authentication and Authorization
- **Current State**: No authentication system implemented - open access design
- **Session Management**: Basic session handling prepared with connect-pg-simple for future implementation
- **Security Considerations**: CORS handling and input validation through Zod schemas

### API Architecture
- **Visitor Operations**: Full CRUD operations with specialized endpoints for check-in/out processes
- **Search Functionality**: Text-based search across visitor names, IDs, and host information
- **Statistics Endpoints**: Real-time metrics calculation for dashboard display
- **Data Filtering**: Date range filtering and status-based queries for reporting
- **Response Format**: Consistent JSON responses with proper HTTP status codes

## External Dependencies

### Database Services
- **Neon Database**: Serverless PostgreSQL hosting with automatic scaling and connection pooling
- **Drizzle Kit**: Database toolkit for migrations, introspection, and schema management

### UI and Styling Libraries
- **Radix UI**: Comprehensive set of accessible, unstyled UI primitives for complex components
- **Tailwind CSS**: Utility-first CSS framework with custom configuration and design system
- **Lucide React**: Consistent icon library with extensive symbol coverage
- **Class Variance Authority**: Type-safe utility for building variant-based component APIs

### Development and Build Tools
- **Vite**: Modern build tool with hot module replacement and optimized bundling
- **ESBuild**: Fast JavaScript bundler for production builds
- **TSX**: TypeScript execution environment for development server
- **Replit Plugins**: Integration plugins for enhanced development experience in Replit environment

### Form and Validation
- **React Hook Form**: Performant form library with minimal re-renders
- **Zod**: Runtime type validation with TypeScript integration
- **Hookform Resolvers**: Bridge between React Hook Form and Zod validation

### Utility Libraries
- **Date-fns**: Modern date manipulation library for timestamp formatting and calculations
- **clsx/tailwind-merge**: Utility functions for conditional CSS class management
- **Nanoid**: Secure URL-friendly unique ID generator for session management