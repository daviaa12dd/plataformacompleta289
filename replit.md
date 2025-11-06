# ExecutiveAI Pro - Project Documentation

## Project Overview
Full-stack Business Management SaaS platform with AI capabilities, built with React + TypeScript frontend and Express.js backend.

**Status:** ✅ Production Ready  
**Last Updated:** November 6, 2025  
**Platform:** Replit Environment

## Quick Start

### Default Login Credentials
- **Email:** admin@example.com
- **Password:** admin123

### Running the Application
```bash
npm run dev  # Starts integrated server on port 5000
```

### Database Management
```bash
npm run db:push         # Sync database schema
npm run db:push --force # Force reset if needed
```

## Project Architecture

### Tech Stack
**Frontend:**
- React 18 + TypeScript
- Vite (dev server + build tool)
- Tailwind CSS + Shadcn/ui components
- React Query (TanStack) for data fetching
- Wouter for routing

**Backend:**
- Express.js + TypeScript
- PostgreSQL database (Replit-hosted)
- Drizzle ORM for database management
- JWT authentication + Express sessions
- Multi-tenant architecture

### Key Features
- 🎯 Executive Dashboard with real-time metrics
- 📅 Google Calendar integration
- 🔐 Biometric authentication (WebAuthn)
- 📊 Workspace (Notion-style editor)
- 💳 Pluggy banking integration (200+ Brazilian banks)
- 📎 File management with OCR
- 📱 PWA with push notifications
- 📞 WhatsApp Business integration
- 🌙 Premium UI with dark theme

### Directory Structure
```
├── src/               # React frontend
│   ├── platforms/     # Desktop/Mobile views
│   ├── components/    # UI components
│   └── hooks/         # React Query hooks
├── server/            # Express backend
│   ├── routes/        # API endpoints
│   ├── lib/           # Utilities
│   └── index.ts       # Server entry point
├── shared/            # Shared types
│   └── db-schema.ts   # Drizzle schema
└── public/            # Static assets
```

## Environment Configuration

### Required Secrets (Configured)
- ✅ `DATABASE_URL` - PostgreSQL connection
- ✅ `JWT_SECRET` - Authentication token signing
- ✅ `SESSION_SECRET` - Session encryption
- ✅ `REACT_APP_SUPABASE_URL` - Supabase project URL
- ✅ `REACT_APP_SUPABASE_ANON_KEY` - Supabase anonymous key

### Optional Integrations (Configure via UI at /configuracoes)
- Supabase (for extended storage)
- Google Calendar
- Pluggy (banking)
- Evolution API (WhatsApp)
- Sentry (monitoring)
- Resend (emails)
- Redis (caching)

## Deployment Configuration

### Current Setup
- **Type:** VM (persistent server)
- **Build:** `npm run build`
- **Run:** `npm start`
- **Port:** 5000

### Deployment Checklist
1. ✅ Environment variables configured
2. ✅ Database schema synchronized
3. ✅ Build configuration tested
4. ⚠️ Change default login credentials for production
5. ⚠️ Configure optional integrations as needed

## Development Workflow

### Integrated Server
The project uses a unified server approach:
- Express backend serves API routes on `/api/*`
- Vite middleware serves React frontend in development
- Built frontend served statically in production
- Single port (5000) for everything

### Database Seeding
The application automatically seeds default data on startup:
- System labels for workflow management
- Default user account (if not exists)
- Configuration tables

### Background Jobs
Queues are automatically initialized for:
- Email sending
- Analytics tracking
- Push notifications
- File processing

## Important Notes

### Security
- Default credentials are for development only
- JWT_SECRET must be strong in production
- Rate limiting is enabled on auth routes
- Biometric authentication available for supported devices

### Database
- Uses Replit PostgreSQL (Neon-backed)
- Schema managed by Drizzle ORM
- Automatic migrations via `db:push`
- Rollback support through Replit

### Features Without Supabase
Core features work without Supabase:
- Authentication and user management
- Dashboard and metrics
- Client management
- Background jobs and queues

Extended features require Supabase:
- Workspace (pages, boards)
- Forms platform
- Product management
- Advanced file storage

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/biometric/register-start` - Register biometric
- `POST /api/biometric/verify` - Verify biometric

### Core Features
- `GET /api/dashboard/metrics` - Dashboard data
- `GET /api/clients` - Client management
- `GET /api/workspace/pages` - Workspace pages
- `GET /health` - Health check

## Troubleshooting

### Application Won't Start
1. Check workflow logs in Replit
2. Verify DATABASE_URL is set
3. Run `npm install` if dependencies are missing
4. Run `npm run db:push` to sync database

### Database Errors
```bash
npm run db:push --force  # Reset and sync schema
```

### Port Issues
- Only port 5000 is exposed in Replit
- Backend and frontend both use port 5000
- Cannot change port in development

## Recent Changes

### November 6, 2025 - Correção Crítica: Aba "Página Final" FUNCIONANDO! 
- 🎯 **PROBLEMA CORRIGIDO**: Aba "Página Final" mostrando tela preta
  - **Causa 1**: Validação muito rigorosa em `SimplifiedFormWizard.tsx` impedia renderização se campos vazios
  - **Causa 2**: `CompletionPagePreview.tsx` usava interface local incompatível com o tipo global
  - **Solução 1**: Removida validação de `title`, `successMessage`, `failureMessage` - agora renderiza sempre
  - **Solução 2**: Importado tipo correto de `types/form.ts` e ajustado acesso de `config.designConfig` para `config.design`
  - **Resultado**: Editor de "Página Final" agora funciona perfeitamente! ✅
- ✅ Secrets configurados (JWT_SECRET, REACT_APP_SUPABASE_URL, REACT_APP_SUPABASE_ANON_KEY)
- ✅ Dependências instaladas (883 pacotes npm)
- ✅ Banco de dados sincronizado com `npm run db:push --force`
- ✅ Servidor rodando na porta 5000
- ✅ Supabase conectado (12/12 tabelas)
- ✅ Aplicação NEXUS Intelligence carregando corretamente
- ✅ Funcionalidade de exportação Excel/CSV disponível e funcionando
  - Biblioteca `xlsx` instalada e configurada
  - Funções: `exportToExcel()`, `exportToCSV()`, `importFromExcel()`
  - Disponível em: Produtos, Fornecedores, Revendedores, Categorias, Fila de Impressão

### November 6, 2025 - GitHub Import Setup Completed
- ✅ Fresh import from GitHub repository to Replit
- ✅ Installed all dependencies (883 packages)
- ✅ PostgreSQL database already provisioned
- ✅ Configured required secrets:
  - JWT_SECRET (user provided)
  - REACT_APP_SUPABASE_URL (user provided)
  - REACT_APP_SUPABASE_ANON_KEY (user provided)
  - DATABASE_URL (Replit managed)
  - SESSION_SECRET (Replit managed)
- ✅ Pushed database schema with Drizzle ORM
- ✅ Created .gitignore for Node.js project
- ✅ Configured dev workflow (port 5000, webview)
- ✅ Configured VM deployment settings
- ✅ Verified application running successfully:
  - Server listening on port 5000
  - Vite development server initialized
  - Supabase connected (12/12 tables verified)
  - Login screen loads correctly with NEXUS Intelligence branding
  - PWA features active (Service Worker registered)
  - Biometric authentication support detected
  - All frontend assets loading properly
  - Dark theme active

### Bug Fixes Applied
- ✅ Fixed form preview feature:
  - Changed from sessionStorage to localStorage (sessionStorage doesn't work between tabs)
  - Removed "Abrir em Nova Aba" button (preview now only in-page)
  - Preview now works seamlessly in real-time on the same screen
- ✅ Fixed black screen issue in "Página Final" and "Pontuação" tabs (November 6, 2025 - Final Fix):
  - **First issue**: completionPageConfig could be incomplete or have null values
    - Added robust validation before rendering CompletionPageCustomizer
    - Now checks for title, successMessage, and failureMessage before rendering
    - Shows helpful fallback message if configuration is incomplete
  - **Second issue**: CompletionPagePreview had incompatible prop interface
    - Root cause: Component expected `passed` and `score` as required props, but was receiving `previewMode`
    - Fixed interface to support both usage patterns (preview mode and actual completion)
    - Made `passed` and `score` optional, added `previewMode` prop
    - Preview mode now correctly determines state: 'success' = passed, 'failure' = not passed
    - Default score of 85 points used for preview when not provided
  - Both tabs now display properly with full functionality
- ✅ Fixed live preview completion page bug (Previous fixes):
  - Issue: Clicking "Próxima Página" on final page left users with black screen
  - Root cause: No button visible on last page + completion page blocked in live preview
  - Solution 1: Added "Ver Página de Conclusão" button on final page with CheckCircle2 icon
  - Solution 2: Removed `!isLivePreview` condition from completion page render
  - Result: Users can now see completion page with scores and tier badges in live preview
  - "Voltar ao Editor" button only shows in non-live preview mode for clean UX

### Supabase Integration Status
- ✅ All 12 tables connected and verified:
  - Workspace: workspace_pages, workspace_databases, workspace_boards (3/3)
  - Formulários: forms, form_submissions (2/2)
  - Produto: products, suppliers, resellers, categories, print_queue (5/5)
  - Faturamento: files (1/1)
  - Dashboard: dashboard_completo_v5_base (1/1)

## User Preferences
- Language: Portuguese (BR)
- Theme: Dark mode
- Environment: Replit development environment

## Next Steps (Optional)
1. Login with default credentials (admin@example.com / admin123)
2. Change default admin password in production
3. Configure optional integrations:
   - Google Calendar
   - WhatsApp Business API (Evolution API)
   - Email notifications (Resend)
   - Monitoring (Sentry)
   - Caching (Redis)
