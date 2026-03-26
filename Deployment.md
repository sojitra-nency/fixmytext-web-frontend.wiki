# Deployment

Docker setup, Dockerfiles, Nginx configuration, and build commands for the frontend.

---

## Docker Setup

The frontend can be deployed independently using Docker, or as part of the full-stack Docker Compose setup.

### Docker Compose Services

```
┌───────────────────────────────────────────┐
│              fixmytext-net                │
│                                           │
│  ┌────────────────────────────────────┐   │
│  │          frontend                  │   │
│  │          :3000 (dev) / :80 (prod)  │   │
│  │                                    │   │
│  │  Dev:  Vite dev server (hot reload)│   │
│  │  Prod: Nginx serving static files  │   │
│  └────────────────────────────────────┘   │
└───────────────────────────────────────────┘
```

### Development

```bash
docker compose --profile dev up --build
```

| Setting | Value |
|---------|-------|
| Image | `node:20-alpine` |
| Port | 3000 |
| Hot reload | Yes (source mounted via volumes) |
| Entry | `npm run dev` |

### Production

```bash
docker compose --profile prod up --build
```

| Setting | Value |
|---------|-------|
| Image | Multi-stage: `node:20-alpine` (build) + `nginx:1.27-alpine` (serve) |
| Port | 80 |
| Static files | Vite build output served by Nginx |
| Restart policy | `unless-stopped` |

---

## Frontend Dockerfile (Production -- Multi-Stage)

**File:** `Dockerfile`

```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder

WORKDIR /app

# Build argument -- VITE_API_URL is baked in at build time
ARG VITE_API_URL=http://localhost:8000
ENV VITE_API_URL=$VITE_API_URL

# Install dependencies first (better layer caching)
COPY package.json package-lock.json ./
RUN npm ci --silent

# Copy source and build
COPY . .
RUN npm run build


# Stage 2: Serve with Nginx
FROM nginx:1.27-alpine AS runtime

# Remove default nginx config
RUN rm /etc/nginx/conf.d/default.conf

# Copy custom nginx config
COPY nginx.conf /etc/nginx/conf.d/app.conf

# Copy production build from stage 1
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Key Points

- **`VITE_API_URL` is a build argument** -- it gets embedded into the JavaScript bundle at build time. To change it, you must rebuild the image.
- **Two-stage build** -- the final image contains only Nginx and static files (no Node.js, no `node_modules`)
- **Layer caching** -- `package.json` and `package-lock.json` are copied first so dependencies are only reinstalled when they change

### Build with Custom API URL

```bash
docker build --build-arg VITE_API_URL=https://api.fixmytext.com -t fixmytext-frontend .
```

---

## Frontend Dockerfile (Development)

**File:** `Dockerfile.dev`

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY . .
RUN npm install

EXPOSE 3000

# Source mounted at runtime via docker-compose volumes
CMD ["npm", "run", "dev"]
```

In development, source directories (`src/`, `public/`, `index.html`) are mounted as volumes so changes trigger Vite's hot module replacement without rebuilding the image.

---

## Nginx Configuration

**File:** `nginx.conf`

```nginx
server {
    listen       80;
    server_name  _;

    # Static files
    root   /usr/share/nginx/html;
    index  index.html;

    # Aggressive caching for hashed static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff2?|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # SPA routing -- serve index.html for all unknown paths
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/json
        application/xml+rss
        image/svg+xml;

    # Security headers
    add_header X-Frame-Options        "SAMEORIGIN"  always;
    add_header X-Content-Type-Options "nosniff"     always;
    add_header X-XSS-Protection       "1; mode=block" always;
    add_header Referrer-Policy        "strict-origin-when-cross-origin" always;
}
```

### Nginx Configuration Details

| Feature | Setting | Purpose |
|---------|---------|---------|
| **SPA routing** | `try_files $uri $uri/ /index.html` | All non-file routes serve `index.html` so React Router handles them |
| **Static caching** | 1-year expiry, `Cache-Control: immutable` | Vite hashes filenames on build, so cached assets are always valid |
| **Gzip** | Level 6, text/JS/JSON/SVG | Reduces transfer size for text-heavy responses |
| **X-Frame-Options** | SAMEORIGIN | Prevents clickjacking |
| **X-Content-Type-Options** | nosniff | Prevents MIME type sniffing |
| **X-XSS-Protection** | 1; mode=block | Legacy XSS protection |
| **Referrer-Policy** | strict-origin-when-cross-origin | Controls referrer header leakage |

---

## Build Commands

### Local Build

```bash
# Install dependencies
npm install

# Development server (hot reload)
npm run dev

# Production build (outputs to dist/)
npm run build

# Preview production build locally
npm run preview
```

### Docker Commands

```bash
# Development with hot reload
docker compose --profile dev up --build

# Production
docker compose --profile prod up --build

# Stop
docker compose --profile dev down
docker compose --profile prod down

# View logs
docker compose logs -f frontend-dev
docker compose logs -f frontend-prod

# Rebuild frontend only
docker compose --profile dev up --build frontend-dev
```

---

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `VITE_API_URL` | **yes** | — | Backend API base URL (e.g., `http://localhost:8000`) |

### Important Notes

- `VITE_*` variables are **baked into the JavaScript bundle at build time** (Vite replaces `import.meta.env.VITE_API_URL` with the literal value)
- Changing `VITE_API_URL` requires a **full rebuild** of the frontend
- In Docker, pass it as a build argument: `--build-arg VITE_API_URL=https://api.example.com`
- In Docker Compose, it is configured in the `build.args` section

---

## Vite Configuration

**File:** `vite.config.js`

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: { port: 3000, host: true },
  preview: { port: 3000 },
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor-export': ['jspdf', 'docx'],
          'vendor-format': ['prettier'],
        },
      },
    },
  },
})
```

### Build Optimization

- **Manual chunks** -- `jspdf`, `docx`, and `prettier` are split into separate chunks so they are only loaded when needed (PDF export, Word export, code formatting)
- **Dev server** -- runs on port 3000 with `host: true` for Docker compatibility

---

## URLs

| Environment | URL |
|-------------|-----|
| Development | http://localhost:3000 |
| Production (Docker) | http://localhost:80 (or behind reverse proxy) |

---

## Production Checklist

- [ ] Set `VITE_API_URL` to production backend URL at build time
- [ ] Verify Nginx security headers are in place
- [ ] Configure SSL/TLS termination (reverse proxy or load balancer in front of Nginx)
- [ ] Ensure backend `ALLOWED_ORIGINS` includes the frontend production domain
- [ ] Test SPA routing (deep links like `/pricing`, `/share/:id` should work)
- [ ] Verify static asset caching (hashed filenames, 1-year expiry)
- [ ] Check gzip compression is enabled for all text-based assets
