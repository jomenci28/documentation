# RWECS Device Link - Self-Hosting Migration Guide

> Complete documentation for migrating this project to a self-hosted environment.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [System Requirements](#system-requirements)
3. [Architecture Overview](#architecture-overview)
4. [Step 1: Clone Repository](#step-1-clone-repository)
5. [Step 2: Set Up Supabase Project](#step-2-set-up-supabase-project)
6. [Step 3: Apply Database Migrations](#step-3-apply-database-migrations)
7. [Step 4: Import Existing Data](#step-4-import-existing-data)
8. [Step 5: Deploy Edge Functions](#step-5-deploy-edge-functions)
9. [Step 6: Configure Environment Variables](#step-6-configure-environment-variables)
10. [Step 7: Build and Deploy Frontend](#step-7-build-and-deploy-frontend)
11. [Step 8: Recreate Users](#step-8-recreate-users)
12. [Post-Migration Checklist](#post-migration-checklist)
13. [Troubleshooting](#troubleshooting)

---

## Project Overview

**RWECS Device Link** is a web application for managing wearable devices used in sports analytics. It allows users to:

- Associate BLE devices with user accounts
- Map dorsal numbers to devices for events/competitions
- Generate QR codes for device identification
- View device analytics and information

### Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | React 18 + TypeScript + Vite |
| Styling | Tailwind CSS + shadcn/ui |
| Backend | Supabase (PostgreSQL + Auth + Edge Functions) |
| State Management | TanStack Query |
| Routing | React Router v6 |

---

## System Requirements

### Development Environment

- **Node.js**: v18.0.0 or higher (v20 LTS recommended)
- **npm**: v9.0.0 or higher (or Bun/Yarn)
- **Git**: v2.30.0 or higher

### Supabase Requirements

- Supabase account (free tier works for development)
- Supabase CLI v1.150.0 or higher

### Production Server Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| CPU | 1 vCPU | 2 vCPU |
| RAM | 512 MB | 1 GB |
| Storage | 1 GB | 5 GB |
| OS | Ubuntu 20.04+ / Debian 11+ | Ubuntu 22.04 LTS |

### Supported Hosting Platforms

- **Static Hosting**: Vercel, Netlify, Cloudflare Pages, AWS S3 + CloudFront
- **Container**: Docker, Kubernetes
- **Traditional**: Nginx, Apache

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      FRONTEND (React)                        │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   Auth UI   │ │ Device Mgmt │ │   Dorsal Mapper (QR)    │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     SUPABASE BACKEND                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │  Auth API   │ │ PostgreSQL  │ │    Edge Functions       │ │
│  │  (JWT)      │ │  Database   │ │  (create-admin-user)    │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## Step 1: Clone Repository

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Navigate to project directory
cd YOUR_REPO_NAME

# Install dependencies
npm install
```

---

## Step 2: Set Up Supabase Project

### 2.1 Create Supabase Account & Project

1. Go to [https://supabase.com](https://supabase.com)
2. Sign up or log in
3. Click "New Project"
4. Configure:
   - **Name**: `rwecs-device-link` (or your preference)
   - **Database Password**: Generate a strong password (save it!)
   - **Region**: Choose closest to your users
5. Wait for project to be provisioned (~2 minutes)

### 2.2 Get Project Credentials

From your Supabase Dashboard → Settings → API:

| Credential | Location | Usage |
|------------|----------|-------|
| `Project URL` | API Settings | `VITE_SUPABASE_URL` |
| `anon/public key` | API Settings | `VITE_SUPABASE_PUBLISHABLE_KEY` |
| `service_role key` | API Settings | Edge Functions (keep secret!) |
| `Project Reference ID` | General Settings | `VITE_SUPABASE_PROJECT_ID` |

### 2.3 Install Supabase CLI

```bash
# Using npm
npm install -g supabase

# Or using Homebrew (macOS)
brew install supabase/tap/supabase

# Verify installation
supabase --version
```

### 2.4 Link to Your Project

```bash
# Login to Supabase
supabase login

# Link to your project (replace with your project reference ID)
supabase link --project-ref YOUR_PROJECT_REF_ID
```

---

## Step 3: Apply Database Migrations

The database schema is defined in `supabase/migrations/`. Apply all migrations:

```bash
# Push all migrations to your Supabase project
supabase db push
```

### Database Schema Overview

#### Tables

| Table | Description |
|-------|-------------|
| `profiles` | User profile information (linked to auth.users) |
| `user_roles` | Role assignments (admin, user) |
| `devices` | Device registry and associations |
| `mapping_sessions` | Dorsal mapping event sessions |
| `dorsal_assignments` | Dorsal-to-device mappings |

#### Enum Types

```sql
-- User roles enum
CREATE TYPE public.app_role AS ENUM ('admin', 'user');
```

#### Key Functions

```sql
-- Check if user has a specific role (used in RLS policies)
public.has_role(user_id UUID, role app_role) → BOOLEAN

-- Automatically update updated_at timestamp
public.update_updated_at_column() → TRIGGER

-- Create profile and assign default role on user signup
public.handle_new_user() → TRIGGER
```

#### Row-Level Security (RLS)

All tables have RLS enabled with policies ensuring:
- Users can only access their own data
- Admins have full access to all data
- Proper INSERT/UPDATE/DELETE restrictions

---

## Step 4: Import Existing Data

### 4.1 Create Migration Data File

Create a file named `migration_data.sql` with the following content:

```sql
-- =============================================
-- RWECS DATA MIGRATION SCRIPT
-- Generated: 2026-01-21
-- =============================================

-- IMPORTANT: Run this AFTER applying schema migrations
-- IMPORTANT: Users must be recreated first (see Step 8)

-- Note: The UUIDs below reference the original user IDs.
-- You will need to update these to match the new user IDs
-- after recreating users in the new Supabase project.

-- =============================================
-- DEVICES
-- =============================================
INSERT INTO devices (id, user_id, associated_at, created_at, updated_at, device_name, device_code) VALUES 
('675d6fff-2b68-4fcc-92bf-8a82067fef88'::uuid, '3d2ece70-9bc9-4b7e-97cd-b4b4bc87ab50'::uuid, '2025-12-18 16:31:32.014+00'::timestamptz, '2025-12-18 16:31:31.695654+00'::timestamptz, '2025-12-18 16:31:31.695654+00'::timestamptz, 'RWECS- 46', '150'),
('6aa14d88-7bc4-44b1-8b3b-1e9d7846e671'::uuid, '3d2ece70-9bc9-4b7e-97cd-b4b4bc87ab50'::uuid, '2025-12-18 16:34:04.035+00'::timestamptz, '2025-12-18 16:34:03.894285+00'::timestamptz, '2025-12-18 16:34:03.894285+00'::timestamptz, 'RWECS- 4F', '159');

-- =============================================
-- MAPPING SESSIONS
-- =============================================
INSERT INTO mapping_sessions (id, user_id, created_at, updated_at, session_name) VALUES 
('a417b870-dcc1-4a98-83b2-9e126aa0ee71'::uuid, '3d2ece70-9bc9-4b7e-97cd-b4b4bc87ab50'::uuid, '2025-11-21 10:33:37.787609+00'::timestamptz, '2025-11-21 10:33:37.787609+00'::timestamptz, 'Test'),
('6ab5069d-8fc7-424e-8731-2888161d9d0c'::uuid, '3d2ece70-9bc9-4b7e-97cd-b4b4bc87ab50'::uuid, '2025-11-21 11:53:21.421647+00'::timestamptz, '2025-11-21 11:53:21.421647+00'::timestamptz, 'Madrid 2025');

-- =============================================
-- DORSAL ASSIGNMENTS
-- =============================================
INSERT INTO dorsal_assignments (id, session_id, dorsal_number, right_foot_device, left_foot_device, created_at, updated_at) VALUES 
('cbdeb2be-4eb6-40e3-8067-c13b7ef83d1b'::uuid, '6ab5069d-8fc7-424e-8731-2888161d9d0c'::uuid, '1010', 151, NULL, '2025-11-21 11:55:24.078929+00'::timestamptz, '2025-11-21 11:55:24.078929+00'::timestamptz),
('939f7d58-efed-4feb-9f86-62a54575a3cf'::uuid, '6ab5069d-8fc7-424e-8731-2888161d9d0c'::uuid, '110', 51, NULL, '2025-11-21 11:56:29.41206+00'::timestamptz, '2025-11-21 11:56:29.41206+00'::timestamptz),
('096b1477-2337-4c47-a2ae-39f7f5bbfdca'::uuid, '6ab5069d-8fc7-424e-8731-2888161d9d0c'::uuid, '12', 51, NULL, '2025-11-21 11:57:30.032602+00'::timestamptz, '2025-11-21 11:57:30.032602+00'::timestamptz),
('cb9b6172-fdf8-499e-b96b-3d611c5bde97'::uuid, '6ab5069d-8fc7-424e-8731-2888161d9d0c'::uuid, '13', 51, NULL, '2025-11-21 11:58:26.088467+00'::timestamptz, '2025-11-21 11:58:26.088467+00'::timestamptz),
('81d8dcdb-924a-4bff-9999-f6e5c6983e43'::uuid, '6ab5069d-8fc7-424e-8731-2888161d9d0c'::uuid, '1015', 150, NULL, '2025-11-21 16:02:19.767705+00'::timestamptz, '2025-11-21 16:02:19.767705+00'::timestamptz),
('1e6178e0-33da-4f46-a69b-353b3a2d034c'::uuid, '6ab5069d-8fc7-424e-8731-2888161d9d0c'::uuid, '1016', 150, 155, '2025-11-21 16:04:48.860717+00'::timestamptz, '2025-11-21 16:04:50.866837+00'::timestamptz);
```

### 4.2 Run Migration

Execute the SQL in Supabase Dashboard → SQL Editor, or via CLI:

```bash
# Using psql (requires database connection string)
psql "postgresql://postgres:[PASSWORD]@db.[PROJECT_REF].supabase.co:5432/postgres" -f migration_data.sql
```

---

## Step 5: Deploy Edge Functions

### 5.1 Edge Function: `create-admin-user`

This function creates admin users with email confirmation bypassed.

Location: `supabase/functions/create-admin-user/index.ts`

### 5.2 Deploy Functions

```bash
# Deploy all edge functions
supabase functions deploy create-admin-user

# Verify deployment
supabase functions list
```

### 5.3 Set Function Secrets

The edge function requires the `SUPABASE_SERVICE_ROLE_KEY`:

```bash
# Set secrets for edge functions
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

---

## Step 6: Configure Environment Variables

### 6.1 Create `.env` File

Create a `.env` file in the project root:

```env
# Supabase Configuration
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_anon_public_key
VITE_SUPABASE_PROJECT_ID=YOUR_PROJECT_REF
```

### 6.2 Environment Variables Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_SUPABASE_URL` | Supabase project URL | `https://abcdefgh.supabase.co` |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Public anon key | `eyJhbGci...` |
| `VITE_SUPABASE_PROJECT_ID` | Project reference ID | `abcdefgh` |

---

## Step 7: Build and Deploy Frontend

### 7.1 Build for Production

```bash
# Build the application
npm run build

# Output will be in the 'dist' folder
```

### 7.2 Deployment Options

#### Option A: Vercel (Recommended)

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Set environment variables in Vercel Dashboard
# Project Settings → Environment Variables
```

#### Option B: Netlify

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod --dir=dist

# Or connect via Netlify Dashboard for automatic deploys
```

#### Option C: Nginx (Self-Hosted)

```bash
# Copy dist folder to server
scp -r dist/* user@server:/var/www/rwecs/

# Nginx configuration
sudo nano /etc/nginx/sites-available/rwecs
```

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/rwecs;
    index index.html;

    # Handle SPA routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
}
```

```bash
# Enable site and restart Nginx
sudo ln -s /etc/nginx/sites-available/rwecs /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### Option D: Docker

Create a `Dockerfile`:

```dockerfile
# Build stage
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Create `nginx.conf`:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

```bash
# Build and run
docker build -t rwecs-app .
docker run -p 80:80 rwecs-app
```

---

## Step 8: Recreate Users

### Important Notes

- **User passwords cannot be exported** from Supabase Auth
- **User UUIDs will change** when recreated
- Users must either:
  1. Sign up again with new passwords
  2. Use password reset flow
  3. Be created via Edge Function (admins)

### 8.1 Existing Users Reference

| Email | Role | Notes |
|-------|------|-------|
| `admin@rwecs.eu` | admin | Primary admin account |
| `josep.mencion@gmail.com` | admin | Admin user |
| `javier.rosell@upc.edu` | user | Regular user |

### 8.2 Create Admin Users

Use the `create-admin-user` Edge Function:

```bash
curl -X POST 'https://YOUR_PROJECT_REF.supabase.co/functions/v1/create-admin-user' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_ANON_KEY' \
  -d '{
    "email": "admin@rwecs.eu",
    "password": "SECURE_PASSWORD_HERE",
    "fullName": "Admin RWECS"
  }'
```

### 8.3 Update Data References

After creating users, update the `user_id` references in your migrated data to match the new UUIDs.

---

## Post-Migration Checklist

### Security

- [ ] Verify all RLS policies are active (`supabase db lint`)
- [ ] Confirm `service_role` key is not exposed in frontend
- [ ] Test authentication flows (signup, login, logout)
- [ ] Verify admin-only features are protected

### Functionality

- [ ] Test device association flow
- [ ] Test dorsal mapper QR scanning
- [ ] Verify data persistence
- [ ] Test multi-language support (ES, CA, EN)

### Performance

- [ ] Enable caching on static assets
- [ ] Configure CDN if needed
- [ ] Test page load times

### Monitoring

- [ ] Set up error tracking (Sentry, etc.)
- [ ] Configure uptime monitoring
- [ ] Set up database backup schedule in Supabase

---

## Troubleshooting

### Common Issues

#### 1. CORS Errors

**Symptom**: API calls fail with CORS errors

**Solution**: Verify your domain is added to Supabase → Settings → API → CORS

#### 2. Authentication Not Working

**Symptom**: Users can't sign up or log in

**Solution**: 
- Check Auth settings in Supabase Dashboard
- Verify `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` are correct

#### 3. RLS Policy Errors

**Symptom**: "Row level security policy violation" errors

**Solution**:
```sql
-- Check RLS is enabled
SELECT tablename, rowsecurity FROM pg_tables WHERE schemaname = 'public';

-- Review policies
SELECT * FROM pg_policies WHERE schemaname = 'public';
```

#### 4. Edge Function Deployment Fails

**Symptom**: Function deployment errors

**Solution**:
```bash
# Remove lock file and retry
rm supabase/functions/deno.lock
supabase functions deploy create-admin-user
```

#### 5. SPA Routing 404s

**Symptom**: Direct URLs return 404

**Solution**: Configure your web server to serve `index.html` for all routes (see Nginx config above)

---

## Support & Resources

- **Supabase Documentation**: [https://supabase.com/docs](https://supabase.com/docs)
- **Supabase CLI Reference**: [https://supabase.com/docs/reference/cli](https://supabase.com/docs/reference/cli)
- **React Documentation**: [https://react.dev](https://react.dev)
- **Vite Documentation**: [https://vitejs.dev](https://vitejs.dev)

---

## Appendix A: Complete File Structure

```
project-root/
├── public/
│   ├── dorsal-mapper-offline.html    # Offline QR mapper
│   ├── dorsal-mapper-offline-en.html # English version
│   └── favicon.ico
├── src/
│   ├── assets/                        # Images and static files
│   ├── components/
│   │   ├── admin/                     # Admin components
│   │   │   ├── DorsalMapper.tsx       # Dorsal-device mapping
│   │   │   └── QRGenerator.tsx        # QR code generation
│   │   ├── analytics/                 # Chart components
│   │   └── ui/                        # shadcn/ui components
│   ├── hooks/                         # Custom React hooks
│   ├── i18n/                          # Translations
│   ├── integrations/supabase/         # Supabase client & types
│   ├── pages/                         # Route pages
│   ├── utils/                         # Utility functions
│   │   ├── deviceUtils.ts             # BLE address calculation
│   │   └── analyticsUtils.ts          # Analytics helpers
│   ├── App.tsx                        # Main app component
│   └── main.tsx                       # Entry point
├── supabase/
│   ├── functions/
│   │   └── create-admin-user/         # Edge function
│   │       └── index.ts
│   ├── migrations/                    # Database migrations
│   └── config.toml                    # Supabase configuration
├── .env                               # Environment variables (create)
├── package.json                       # Dependencies
├── tailwind.config.ts                 # Tailwind configuration
├── vite.config.ts                     # Vite configuration
└── MIGRATION_GUIDE.md                 # This file
```

---

## Appendix B: BLE Address Calculation

The application calculates BLE addresses for devices using this formula:

```typescript
// Base address: 08:01:4E:2A:XX:YY
// Where XX:YY = 0xEB00 + serialNumber

const BASE_BLE_ADDRESS = [0x08, 0x01, 0x4E, 0x2A];
const BASE_LAST_TWO_BYTES = 0xEB00;

function getBLEAddress(serialNumber: number): string {
  const fullValue = BASE_LAST_TWO_BYTES + serialNumber;
  const penultimateByte = (fullValue >> 8) & 0xFF;
  const lastByte = fullValue & 0xFF;
  
  const address = [...BASE_BLE_ADDRESS, penultimateByte, lastByte];
  return address.map(byte => 
    byte.toString(16).toUpperCase().padStart(2, '0')
  ).join(':');
}

// Examples:
// Device 255 (RWECS-73) → 08:01:4E:2A:EB:FF
// Device 256 (RWECS-74) → 08:01:4E:2A:EC:00
// Device 350 (RWECS-9Q) → 08:01:4E:2A:EC:5E
```

---

*Document Version: 1.0*  
*Last Updated: January 2026*
