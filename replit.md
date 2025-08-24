# Replit.md

## Overview

This is a blockchain-based certificate verification system built as a full-stack web application. The system allows universities to issue digital certificates on the blockchain and enables recruiters/employers to verify the authenticity of these certificates. The application provides a user-friendly interface for certificate issuance, verification through QR codes, and transaction history tracking.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development practices
- **UI Library**: Shadcn/ui components built on Radix UI primitives for consistent, accessible design
- **Styling**: Tailwind CSS for utility-first styling with custom design tokens
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Forms**: React Hook Form with Zod validation for type-safe form handling

### Backend Architecture
- **Runtime**: Node.js with Express.js framework for RESTful API endpoints
- **Language**: TypeScript for full-stack type safety
- **Data Storage**: In-memory storage implementation with interface for future database integration
- **Blockchain Integration**: Simulated Web3 interactions with Ethereum/Polygon testnet support
- **API Design**: RESTful endpoints for certificate operations, verification, and transaction management

### Database Design
- **ORM**: Drizzle ORM configured for PostgreSQL with schema-first approach
- **Schema**: Three main entities - Users (universities), Certificates, and Transactions
- **Relationships**: Foreign key relationships between users and certificates, certificates and transactions
- **Validation**: Zod schemas for runtime type validation and data integrity

### Blockchain Integration
- **Network**: Polygon Mumbai testnet for cost-effective testing
- **Wallet**: MetaMask integration for Web3 wallet connectivity
- **Smart Contracts**: Solidity contract interface for certificate issuance and verification
- **Transaction Management**: Gas estimation, transaction status tracking, and blockchain explorer integration

### Authentication & Authorization
- **Role-based Access**: University accounts with special privileges for certificate issuance
- **Wallet Authentication**: Web3 wallet-based authentication system
- **Session Management**: Express session handling with PostgreSQL session store

### Development Environment
- **Build Tool**: Vite for fast development and optimized production builds
- **Development Server**: Hot module replacement and error overlay for enhanced DX
- **Code Quality**: TypeScript strict mode, ESLint configuration, and consistent formatting
- **Path Mapping**: Absolute imports with @ aliases for clean code organization

## External Dependencies

### Blockchain & Web3
- **@neondatabase/serverless**: PostgreSQL serverless database connection
- **Web3 Libraries**: ethers.js/web3.js for blockchain interactions (referenced but not explicitly installed)
- **MetaMask**: Browser wallet integration for transaction signing

### UI & Design System
- **Radix UI**: Comprehensive set of accessible UI primitives
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens
- **Lucide React**: Icon library for consistent iconography
- **React Hook Form**: Performance-focused form library with validation

### Backend Services
- **PostgreSQL**: Primary database for persistent data storage
- **Drizzle ORM**: Type-safe database operations and migrations
- **Express Session**: Session management with PostgreSQL backing store
- **Crypto-js**: Cryptographic operations for certificate hashing

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type safety across the entire stack
- **Replit Integration**: Custom plugins for Replit development environment
- **PostCSS**: CSS processing with Tailwind and Autoprefixer

### Testing & Quality
- **React Testing Library**: Component testing utilities (referenced in package)
- **Date-fns**: Date manipulation and formatting utilities
- **Class Variance Authority**: Type-safe component variants