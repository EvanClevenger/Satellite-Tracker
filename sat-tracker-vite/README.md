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

Retrieves satellite position data from the N2YO
