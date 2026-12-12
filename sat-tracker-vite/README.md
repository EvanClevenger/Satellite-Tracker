# Satellite Tracker

A web-based satellite tracking application designed to visualize Earth-orbiting satellites using an interactive 3D globe, satellite position data, and observer-based geographic information.

Satellite Tracker is a full-stack application built with React, TypeScript, Node.js, and Express. The application is independently hosted on a Raspberry Pi using Nginx, Cloudflare Tunnel, and systemd-managed services, providing a publicly accessible platform without relying on traditional cloud hosting infrastructure.

## Live Application

- **Application:** https://satellite-tracker.eclev.dev
- **API:** https://api.eclev.dev

## Table of Contents

- Project Overview
- Features
- Technology Stack
- System Architecture
- Infrastructure and Deployment
- API Endpoints
- Security
- Local Development
- Production Deployment
- Future Development
- Project Objectives

## Project Overview

Satellite Tracker provides an interactive interface for discovering and visualizing satellites orbiting Earth. Users can search a satellite catalog, select individual satellites, retrieve position information, and visualize their geographic locations relative to Earth and the observer.

The application integrates the N2YO REST API for satellite position data while maintaining an independent backend responsible for API communication, request handling, and security.

Originally hosted using AWS S3 for frontend delivery, the application has transitioned to a self-hosted infrastructure model to reduce recurring cloud hosting costs, increase infrastructure control, and gain practical experience with production application deployment.

## Features

### Satellite Visualization

- Interactive 3D Earth visualization using Cesium and Resium.
- Satellite position visualization using geographic coordinates.
- Satellite altitude and identification information.
- Observer location visualization through browser geolocation.
- Retrieval of predicted satellite position data through the N2YO API.

### Satellite Discovery

- Searchable satellite catalog.
- Satellite identification using NORAD catalog IDs.
- Virtualized satellite list rendering for improved performance.
- Interactive satellite selection.
- Satellite favorites functionality.

### Backend Services

- REST API for satellite position retrieval.
- GraphQL API for satellite catalog queries.
- Server-side management of external API credentials.
- Request parameter validation.
- Global API rate limiting.
- Client IP identification behind reverse proxies.

### Infrastructure

- Self-hosted frontend and backend on a Raspberry Pi.
- Nginx static file hosting and reverse proxy.
- Permanent Cloudflare Tunnel.
- Custom domain and public HTTPS connectivity.
- Automatic service recovery following system restarts.
- Independent frontend and backend deployment.

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React | Component-based user interface |
| TypeScript | Static typing and application maintainability |
| Vite | Development environment and production bundling |
| Tailwind CSS | Application styling |
| CesiumJS | Interactive 3D Earth visualization |
| Resium | React integration for Cesium |
| React Window | Efficient rendering of large satellite lists |
| Geolocation API | Observer geographic positioning |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript server runtime |
| Express.js | HTTP server and API framework |
| GraphQL | Structured satellite catalog queries |
| REST | Satellite position retrieval |
| N2YO API | External satellite position data |
| dotenv | Environment variable management |
| express-rate-limit | API request limiting |
| CORS | Cross-origin request handling |

### Infrastructure and Networking

| Technology | Purpose |
|---|---|
| Raspberry Pi 3 | Physical application hosting |
| Debian Linux | Server operating system |
| Nginx | Static web hosting and reverse proxy |
| Cloudflare Tunnel | Secure public application connectivity |
| Cloudflare DNS | Domain and DNS management |
| systemd | Persistent service management |
| SSH | Remote server administration |
| SCP | Secure production file transfers |
| Git and GitHub | Source control and version management |

## System Architecture

The application follows a layered architecture that separates frontend presentation, backend processing, external API communication, and infrastructure management.

```mermaid
flowchart TD
    User[Client Browser]
    CF[Cloudflare Edge Network]
    Tunnel[Cloudflare Tunnel]

    subgraph Pi[Raspberry Pi 3]
        Nginx[Nginx - Port 8080]
        Static[React Production Build]
        Express[Express - Port 8001]
        Limiter[Global Rate Limiter]
        GraphQL[GraphQL API]
        REST[REST API]
        Catalog[Satellite Catalog]

        Nginx --> Static
        Nginx --> Express
        Express --> Limiter
        Limiter --> GraphQL
        Limiter --> REST
        GraphQL --> Catalog
    end

    N2YO[External N2YO API]

    User -->|HTTPS| CF
    CF --> Tunnel
    Tunnel -->|Frontend Hostname| Nginx
    Tunnel -->|API Hostname| Express
    REST --> N2YO
```

### Application Request Flow

1. A user accesses the application through the public frontend domain.
2. Cloudflare receives the HTTPS request and forwards it through the permanent Cloudflare Tunnel.
3. Nginx serves the compiled React application and its static assets.
4. Frontend API requests are forwarded to the Express backend through the Nginx reverse proxy.
5. Express applies rate limiting before processing API requests.
6. GraphQL requests retrieve satellite catalog information.
7. REST requests retrieve satellite position data from the N2YO API.
8. The frontend processes the returned data and updates the application interface.

## Infrastructure and Deployment

### Self-Hosted Infrastructure

The application runs on a Raspberry Pi 3 operating Debian Linux. Both frontend and backend services are hosted on the same physical machine while maintaining separate responsibilities.

This architecture eliminates the need for dedicated cloud compute instances or cloud-based static website hosting.

### Service Configuration

| Service | Listening Address | Responsibility |
|---|---|---|
| Nginx | `127.0.0.1:8080` | Frontend hosting and reverse proxy |
| Express | `127.0.0.1:8001` | Backend API services |
| Cloudflared | Outbound connection | Public application connectivity |

Both Nginx and Express are bound to loopback addresses for application traffic. Public requests are routed through Cloudflare Tunnel rather than exposing application ports directly to the internet.

### Domain Routing

| Hostname | Destination |
|---|---|
| `satellite-tracker.eclev.dev` | Nginx frontend server |
| `api.eclev.dev` | Express backend |

A single permanent Cloudflare Tunnel manages both public hostnames.

### Nginx Reverse Proxy

Nginx serves the compiled frontend application and forwards API requests to Express.

| Request Path | Destination |
|---|---|
| `/` | React application |
| `/assets/*` | Static frontend assets |
| `/cesium/*` | Cesium resources |
| `/graphql` | Express GraphQL endpoint |
| `/frontend/*` | Express REST endpoints |

This configuration allows the frontend to use relative API paths, simplifying communication between the application and backend without requiring cross-origin requests during normal frontend operation.

### Service Persistence

Application services are managed through systemd to support automatic startup and recovery following system reboots.

| Service | Responsibility |
|---|---|
| `satellite-tracker.service` | Express backend |
| `cloudflared.service` | Permanent Cloudflare Tunnel |
| `nginx.service` | Frontend hosting and reverse proxy |

### Cloud Hosting Migration

The frontend was previously hosted using AWS S3. The transition to self-hosted infrastructure was implemented to:

- Reduce recurring cloud hosting expenses.
- Maintain greater control over application infrastructure.
- Develop practical Linux server administration experience.
- Implement production networking and reverse proxy configurations.
- Establish reusable infrastructure for future applications.

## API Endpoints

### GraphQL API

```http
POST /graphql
```

Retrieves satellite catalog information, including satellite names and NORAD catalog identifiers.

Example query:

```graphql
query {
  satellites {
    OBJECT_NAME
    NORAD_CAT_ID
  }
}
```

### Satellite Position API

```http
POST /frontend/selectedSat
```

Retrieves satellite position data from the N2YO API using a satellite identifier and observer location.

Example request body:

```json
{
  "id": 25544,
  "observer_lat": 30.2672,
  "observer_lng": -97.7431,
  "observer_alt": 100,
  "seconds": 180
}
```

| Parameter | Description |
|---|---|
| `id` | NORAD satellite catalog identifier |
| `observer_lat` | Observer latitude in degrees |
| `observer_lng` | Observer longitude in degrees |
| `observer_alt` | Observer altitude in meters |
| `seconds` | Duration of predicted position data |

External API requests are processed through the Express backend, preventing the N2YO API key from being exposed directly to the client.

## Security

### API Credential Management

External API credentials are stored in server-side environment variables and are excluded from version control.

The frontend communicates with the Express backend rather than directly accessing authenticated external API endpoints.

### API Rate Limiting

The Express backend implements global rate limiting using `express-rate-limit`.

The current configuration allows:

| Configuration | Value |
|---|---|
| Request limit | 100 requests |
| Time window | 5 minutes |
| Client identification | IP-based |
| IPv6 normalization | Enabled |
| Rate limit response | HTTP 429 |
| Standard rate limit headers | Enabled |

The rate limiter helps protect backend resources from excessive requests and provides an initial layer of protection for external API consumption.

### Trusted Proxy Configuration

Express is configured to trust loopback proxy connections. Nginx preserves Cloudflare-provided visitor IP information when forwarding requests to the backend.

This allows the rate limiter to distinguish between individual clients rather than treating all requests as originating from the local reverse proxy.

Forwarded-header spoofing was tested against the direct Cloudflare-to-Express route to verify that a manually supplied IP address did not override the observed client identity.

### Network Security

- Public HTTPS connectivity through Cloudflare.
- Encrypted Cloudflare Tunnel connections.
- Loopback-bound application services.
- No router port forwarding required for public application access.
- Server-side external API credential management.
- Secure remote administration and file transfers.

## Project Structure

```text
Satellite-Tracker/
└── sat-tracker-vite/
    ├── data/
    ├── hooks/
    │   └── useFavorites.tsx
    ├── public/
    ├── src/
    │   ├── App.tsx
    │   ├── SatelliteList.tsx
    │   ├── GlobeMap.tsx
    │   ├── InfoBanner.tsx
    │   ├── Spinner.tsx
    │   └── index.css
    ├── server/
    │   ├── routes/
    │   │   └── satRoutes.js
    │   ├── index.js
    │   ├── schema.js
    │   ├── package.json
    │   └── package-lock.json
    ├── index.html
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    ├── tsconfig.app.json
    ├── tsconfig.node.json
    └── vite.config.ts
```

## Local Development

### Prerequisites

- Node.js
- npm
- Git
- N2YO API key

### Clone the Repository

```bash
git clone https://github.com/EvanClevenger/Satellite-Tracker.git
cd Satellite-Tracker/sat-tracker-vite
```

### Install Frontend Dependencies

```bash
npm install
```

### Install Backend Dependencies

```bash
cd server
npm install
```

### Configure Environment Variables

Create a `.env` file inside the `server` directory.

```env
PORT=8001
LOOP_BACK=127.0.0.1
N2YO_API_KEY=your_api_key
```

Do not commit the `.env` file or external API credentials to version control.

### Start the Backend

From the `server` directory:

```bash
node index.js
```

### Start the Frontend

From the `sat-tracker-vite` directory, using a separate terminal:

```bash
npm run dev
```

The frontend development server must be configured to proxy API requests to the local Express backend.

## Production Deployment

### Build the Frontend

```bash
npm run build
```

The production build performs TypeScript compilation followed by Vite bundling.

Generated production assets are placed in the `dist` directory.

### Deploy Frontend Assets

Production files are transferred to the Raspberry Pi using SCP and stored in a dedicated Nginx hosting directory:

```text
/var/www/satellite-tracker/
```

The deployment directory contains the compiled application, JavaScript bundles, stylesheets, images, and Cesium resources.

### Backend Deployment

Backend source code is maintained through Git and GitHub. Updates are deployed by pulling the latest repository changes onto the Raspberry Pi and installing updated dependencies when required.

The backend service is restarted using systemd:

```bash
sudo systemctl restart satellite-tracker
```

### Nginx Configuration Validation

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Service Monitoring

Backend logs can be monitored through the systemd journal:

```bash
sudo journalctl -u satellite-tracker -f
```

Service availability can be verified using:

```bash
systemctl is-active satellite-tracker nginx cloudflared
```

## Project Objectives

Satellite Tracker is an ongoing personal software engineering project focused on developing practical experience across the complete application development lifecycle.

The project emphasizes:

- Modern frontend engineering.
- TypeScript application development.
- Component-based architecture.
- REST and GraphQL API development.
- Third-party API integration.
- Backend security and resource management.
- Linux server administration.
- DNS and networking fundamentals.
- Reverse proxy configuration.
- Production application deployment.
- Infrastructure cost optimization.
- System reliability and maintainability.

Rather than relying exclusively on managed hosting platforms, the project incorporates independently managed infrastructure to develop a deeper understanding of how modern web applications operate in production environments.

## Author

**Evan Clevenger**

Software engineering portfolio project focused on full-stack web development, application infrastructure, and satellite data visualization.

