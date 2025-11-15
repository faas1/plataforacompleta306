# ExecutiveAI Pro - Replit Project State

## Project Overview
Full-stack Business Management SaaS platform with AI integration, Executive Dashboard, WhatsApp Business, Notion-style Workspace, and multi-tenant support.

**Status:** ✅ Running Successfully  
**Last Updated:** November 14, 2025  
**Platform:** Optimized for Replit

## Recent Fixes (November 14, 2025)
### Supabase Integration Fully Fixed
Fixed critical bugs preventing forms and workspace data from displaying:
- ✅ Fixed `supabaseClient.ts` - Now fetches encrypted credentials from `supabase_config` table instead of empty `app_settings`
- ✅ Fixed `workspaceStorage.ts` - Removed nonexistent `theme_id` column references causing PGRST204 errors
- ✅ Fixed `formularios/utils/supabaseClient.ts` - FormPoller now correctly uses encrypted credentials
- ✅ **Result:** All 12 Supabase tables connected successfully (workspace, forms, products, suppliers, files, dashboard)

### Impact
- Forms platform now displays data from Supabase when configured via `/configuracoes`
- Workspace pages, boards, and databases sync correctly with Supabase
- Products, suppliers, and categories load from Supabase
- No more credential mismatch errors

## Initial Import Setup (November 14, 2025)
Successfully imported from GitHub and configured for Replit environment:
- ✅ Dependencies installed (npm install)
- ✅ Database schema synchronized (npm run db:push)
- ✅ JWT_SECRET configured in Replit Secrets
- ✅ Development server running on port 5000
- ✅ Deployment configured (VM with build/run scripts)
- ✅ Frontend verified and working (login page loading correctly)

## Tech Stack

### Frontend
- React 18 + TypeScript + Vite
- Tailwind CSS + Radix UI + Shadcn/ui
- React Query (TanStack) for data fetching
- Wouter for routing
- Dark theme with glassmorphism UI

### Backend
- Express.js + TypeScript
- PostgreSQL with Drizzle ORM
- JWT + Session-based authentication
- Multi-tenant architecture
- Background job queues

### Build System
- Vite 5 for frontend bundling
- tsx for TypeScript execution
- Integrated dev server (Vite + Express on same port)

## Current Configuration

### Environment Variables (Required)
- ✅ `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- ✅ `JWT_SECRET` - JWT signing key (configured in Secrets)
- ✅ `SESSION_SECRET` - Session signing key (auto-configured by Replit)

### Optional Integrations
All optional integrations can be configured via UI at `/configuracoes`:
- Supabase (form submissions sync)
- Google Calendar (calendar integration)
- WhatsApp Business (Evolution API)
- Pluggy (Brazilian banking integration)
- Redis (caching - Upstash recommended)
- Sentry (error monitoring)
- Resend (email service)

## Project Structure

```
├── src/                    # Frontend React application
│   ├── platforms/          # Desktop/Mobile specific code
│   ├── components/         # Reusable UI components
│   ├── hooks/              # React Query hooks & custom hooks
│   └── lib/                # Utilities and configurations
├── server/                 # Backend Express API
│   ├── routes/             # API route handlers
│   ├── lib/                # Server utilities
│   ├── middleware/         # Express middleware
│   ├── services/           # Business logic services
│   ├── formularios/        # Forms platform
│   └── index.ts            # Server entry point
├── shared/                 # Shared TypeScript types
│   └── db-schema.ts        # Drizzle ORM schema
└── public/                 # Static assets
```

## Development

### Running the Application
```bash
npm run dev              # Start development server (port 5000)
```

The workflow is configured to automatically run `npm run dev` which:
1. Validates required secrets
2. Starts Express backend on 0.0.0.0:5000
3. Starts Vite dev server (integrated)
4. Initializes background job queues
5. Auto-syncs Supabase data (if configured)

### Database Management
```bash
npm run db:push          # Sync database schema
npm run db:push --force  # Force reset schema (destructive)
```

The database schema is automatically created on first run. Includes:
- Users and authentication tables
- Multi-tenant client tables
- WhatsApp labels and messages
- Form submissions
- Workspace pages (Notion-style)
- Banking transactions (Pluggy)
- Google Calendar events
- File uploads and metadata

### Available Scripts
```bash
npm run build            # Build for production
npm start                # Start production server
npm run lint             # Run ESLint
npm run preview          # Preview production build
```

## Deployment Configuration

### Current Setup
- **Type:** VM (persistent server)
- **Build:** `npm run build` (compiles Vite + TypeScript)
- **Run:** `npm start` (production Express server)
- **Port:** 5000

### Pre-Deploy Checklist
1. ✅ DATABASE_URL configured
2. ✅ JWT_SECRET set in Secrets
3. ✅ SESSION_SECRET configured
4. ⚠️ Optional: Configure integrations via `/configuracoes`
5. ⚠️ Production: Update default admin credentials

### Default Admin Login
**Email:** admin@example.com  
**Password:** Check server logs on first startup (auto-generated)

⚠️ **Security Note:** Change these credentials immediately after first login!

## Key Features

### Core Platform
- 🎯 Executive Dashboard with real-time metrics
- 🔐 Biometric Authentication (WebAuthn)
- 📊 Notion-style Workspace (rich editor, databases, kanban)
- 👥 Multi-tenant client management
- 📁 File Management with OCR support

### Integrations
- 📅 Google Calendar sync
- 💳 Pluggy Banking (200+ Brazilian banks)
- 📱 WhatsApp Business API (Evolution API)
- 🏷️ Automatic WhatsApp Labels (syncs from Supabase forms)
- 📧 Email notifications (Resend)
- 🔔 Push notifications (PWA)

### WhatsApp Auto-Labeling System
- Automatically creates 7 default labels
- Syncs form submissions from Supabase
- Background job runs every 2 minutes
- Color-coded labels for form status tracking
- Works even without Supabase (local-only mode)

## Architecture Notes

### Port Configuration
- Frontend: 0.0.0.0:5000 (Vite dev server)
- Backend: localhost:5000 (Express API, integrated with Vite)
- Production: Single server handles both frontend + backend

### Vite Configuration
- **IMPORTANT:** `allowedHosts: ['all']` is configured
- Required for Replit's iframe proxy to work
- HMR configured for Replit domains
- Host set to 0.0.0.0 for external access

### Database
- PostgreSQL via Replit's built-in database
- Drizzle ORM for type-safe queries
- Automatic migrations on first run
- Multi-tenant data isolation

### Background Jobs
Four queues running automatically:
1. **emails** - Send transactional emails
2. **analytics** - Track events
3. **notifications** - Push notifications
4. **data-processing** - File uploads, form sync

### Caching Strategy
- In-memory cache by default (node-cache)
- Redis optional for distributed caching
- Cloudflare cache headers configured
- Smart compression middleware

## Performance Optimizations

### Free Tier Friendly
- Lazy loading for platform-specific code
- Code splitting (React vendor, UI vendor chunks)
- Cloudflare-optimized cache headers
- Smart compression (gzip/brotli)
- Rate limiting on auth endpoints
- LRU cache for API responses

### Monitoring
- Automatic limit monitoring (5min intervals)
- Service status tracking (Redis, Supabase)
- Bandwidth usage alerts
- Error tracking via Sentry (optional)

## Security

### Development Mode
- Uses default JWT_SECRET (from Secrets)
- Session secret auto-generated
- Rate limiting: 5 requests per 15 minutes on auth
- CORS enabled for development

### Production Mode
- ⚠️ **REQUIRED:** Set strong JWT_SECRET
- ⚠️ **REQUIRED:** Set strong SESSION_SECRET
- ⚠️ **REQUIRED:** Change default admin password
- Rate limiting enforced
- HTTPS required for secure cookies
- Bcrypt password hashing

## Troubleshooting

### Server Won't Start
1. Check DATABASE_URL is set
2. Verify JWT_SECRET in Secrets
3. Check workflow logs for errors
4. Run `npm install` if dependencies missing

### Database Errors
```bash
npm run db:push --force  # Reset database schema
```

### Frontend Not Loading
1. Verify workflow is running
2. Check port 5000 is not blocked
3. Verify Vite config has `allowedHosts: ['all']`
4. Check browser console for errors

### Integration Issues
- All integrations are optional
- Configure via `/configuracoes` in the UI
- Credentials stored in PostgreSQL database
- Fallback to Secrets if database config missing

## Recent Changes (Import Setup)

### Completed Setup Steps
1. ✅ Created `.gitignore` for Node.js project
2. ✅ Verified PostgreSQL database connection
3. ✅ Configured JWT_SECRET in Replit Secrets
4. ✅ Installed all npm dependencies
5. ✅ Ran database migrations (`npm run db:push`)
6. ✅ Configured workflow for dev server on port 5000
7. ✅ Verified application loads successfully
8. ✅ Configured deployment settings (VM mode)

### What's Working
- ✅ Frontend loads with login page
- ✅ Backend API responding
- ✅ Database connected and migrated
- ✅ Vite HMR working
- ✅ Background jobs initialized
- ✅ Auto-labeling system ready
- ✅ Multi-tenant architecture active

### Known Non-Issues
- ⚠️ Supabase not configured (optional - configure via UI)
- ⚠️ Redis not configured (optional - improves performance)
- ⚠️ Service worker error in dev (expected, works in production)
- ℹ️ Default admin password shown in server logs

## Next Steps for User

1. **Login to the application**
   - Check server logs for auto-generated admin password
   - Login with: admin@example.com

2. **Configure Optional Integrations** (if needed)
   - Navigate to `/configuracoes`
   - Add Supabase credentials for form sync
   - Add WhatsApp Evolution API for messaging
   - Add Google Calendar for calendar sync
   - Add Pluggy for banking integration

3. **Customize Your Instance**
   - Change admin password in settings
   - Update company name and branding
   - Configure user permissions
   - Set up automated workflows

4. **Deploy to Production** (when ready)
   - Click "Deploy" button in Replit
   - Ensure all Secrets are set for production
   - Update admin credentials
   - Test all integrations

## Support Resources

- **README.md** - Quick start guide and feature overview
- **DOCUMENTATION.md** - Complete technical documentation
- **QUICK_START_WHATSAPP_LABELS.md** - WhatsApp labeling setup
- **GUIA_EXPORT_OTIMIZADO.md** - Credit-saving export guide

## Project Status

**✅ Import Complete - Application Ready to Use!**

The application is now fully configured and running in the Replit environment. All core features are operational, and optional integrations can be configured as needed through the admin interface.
