# ClipCraft - AI Video Highlight Creator

## Overview

ClipCraft is an AI-powered video editing application that transforms long-form videos into short, viral-ready clips. The platform automates highlight detection using AI to identify key moments, scene changes, audio peaks, and action sequences. Users can upload videos (via file or URL), review AI-detected highlights, edit them in an intuitive timeline interface, and export optimized clips for social media platforms like TikTok, Instagram Reels, and YouTube Shorts.

The application is designed for content creators who need to quickly extract engaging moments from longer videos without manual scrubbing through footage.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Tooling**
- **React 18** with TypeScript for component-based UI development
- **Vite** as the build tool and dev server for fast hot module replacement
- **Wouter** for client-side routing (lightweight alternative to React Router)
- **TanStack Query** for server state management, caching, and data fetching

**UI Component System**
- **shadcn/ui** components built on Radix UI primitives
- **Tailwind CSS** for styling with custom design tokens
- **Class Variance Authority (CVA)** for type-safe component variants
- Design system follows modern video editing tool aesthetics (CapCut, Veed.io inspiration)
- Dark mode primary theme with carefully calibrated color palette for video editing

**State Management Pattern**
- Server state handled by TanStack Query with optimistic updates
- Local component state via React hooks
- No global state management library (relies on React Query cache)

**Key User Flows**
1. Landing page → Upload video (file or URL)
2. Video processing → AI highlight detection
3. Editor interface → Select/trim/arrange highlights
4. Export → Download or share to social platforms

### Backend Architecture

**Server Framework**
- **Express.js** on Node.js for RESTful API endpoints
- **Middleware pattern** for logging, error handling, and request processing
- Custom Vite integration for SSR-ready dev environment

**File Upload Strategy**
- **Multer** middleware for multipart form data handling
- 500MB file size limit for video uploads
- Allowed formats: MP4, MOV, AVI
- Files stored in `uploads/` directory (temporary storage pattern)

**Data Storage**
- **In-memory storage** via `MemStorage` class (development/prototype pattern)
- Database-ready interface defined in `IStorage` contract
- Drizzle ORM configured for PostgreSQL migration path
- Schema supports:
  - Users (authentication ready)
  - Videos (source tracking, processing status)
  - Highlights (AI-detected moments with confidence scores)
  - Projects (highlight compilations for export)

**AI Highlight Detection**
- Currently mock implementation generating simulated highlights
- Returns highlights with: start/end times, confidence scores, types (scene_change, audio_peak, action, speech_detection)
- Designed for future integration with actual video analysis services

**API Design Pattern**
- RESTful endpoints following resource-based URL structure
- POST `/api/videos/upload` - File upload with multipart/form-data
- GET `/api/videos/:id` - Fetch video metadata
- GET `/api/videos/:id/highlights` - Retrieve AI-detected highlights
- POST `/api/projects` - Create highlight compilation
- POST `/api/projects/:id/export` - Generate exportable video

### External Dependencies

**Database**
- **Neon PostgreSQL** via `@neondatabase/serverless` driver
- Connection configured through `DATABASE_URL` environment variable
- Drizzle ORM for schema management and type-safe queries
- Migration system (`drizzle-kit`) for schema versioning

**UI Component Libraries**
- **Radix UI** - Accessible, unstyled component primitives (26+ components including Dialog, Dropdown, Slider, Tabs, Toast)
- **Lucide React** - Icon system
- **React Icons** - Social platform icons (TikTok, Instagram, YouTube)

**Form Handling**
- **React Hook Form** with `@hookform/resolvers` for validation
- **Zod** schema validation with `drizzle-zod` integration

**Planned Integrations** (not yet implemented)
- Video processing API for actual AI analysis
- Cloud storage for uploaded videos and exports (currently local filesystem)
- Social media platform APIs for direct sharing (TikTok, Instagram, YouTube)
- Video transcoding service for multiple format exports

**Development Tools**
- **Replit plugins** for runtime error overlay, cartographer, dev banner
- **TSX** for TypeScript execution in development
- **ESBuild** for production server bundling