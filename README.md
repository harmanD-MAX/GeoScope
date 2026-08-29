# GeoScope Credit

**Location Intelligence Platform for Business Credit Assessment**

<div align="center">

[![Google Maps Platform Hackathon 2025 Winner](https://img.shields.io/badge/Google%20Maps%20Platform%20Hackathon%202025-Winner-4285F4?style=for-the-badge&logo=google-maps&logoColor=white)](https://developers.google.com/profile/badges/events/gmp/hackathon/2025?u=110687617829643686175)
[![Google Maps Platform Awards](https://img.shields.io/badge/Google%20Maps%20Platform%20Awards-Nominee%20%26%20Winner-EA4335?style=for-the-badge&logo=google&logoColor=white)](https://mapsplatform.google.com/awards/nominees/geoscope/)
[![Devpost Submission](https://img.shields.io/badge/Devpost-Project%20Submission-003E54?style=for-the-badge&logo=devpost&logoColor=white)](https://devpost.com/software/geoscope)

</div>

---

![Geocred Architecture](https://i.postimg.cc/v8kjYXfr/Untitled-2025-06-16-1946.png)

---

## What is GeoScope Credit?

GeoScope Credit is a location intelligence platform that analyzes commercial locations using Google Maps Platform APIs and mathematical scoring algorithms. It calculates a comprehensive **GeoScore (0-100)** to help entrepreneurs, investors, and lenders assess location quality, foot traffic potential, transit accessibility, safety indices, and market saturation.

### Key Features

- **Real-time Location Scoring** — Weighted multi-factor evaluation with transparent mathematical formulas.
- **Interactive 3D Maps** — Google Earth-style 3D building visualization with 45° tilt controls.
- **Comprehensive Analytics** — Hourly traffic trends, weekly footfall projections, and commercial stability metrics.
- **Transit Accessibility** — Multi-modal transit analysis (bus, train, subway stations within radius).
- **Safety Assessment** — Infrastructure-based security index with emergency service proximity scoring.
- **Competition Analysis** — Multi-zone distance-weighted market saturation analysis.
- **Responsive Design** — Dark mode UI with real-time feedback and PDF reporting capabilities.

---

## Scoring Algorithm

GeoScope calculates a weighted composite score across four core factors:

```
GeoScore = (FootTraffic × 30%) + (Safety × 20%) + (Competition × 25%) + (Accessibility × 25%)
```

### Scoring Factors

| Factor | Weight | Description | Calculation Method |
|--------|--------|-------------|-------------------|
| **Foot Traffic** | 30% | Pedestrian activity and customer flow | Proximity-weighted decay model around commercial hubs |
| **Safety Index** | 20% | Security and safety infrastructure | Positive indicators vs. risk factors with base score of 70 |
| **Competition** | 25% | Market saturation and competitor density | Multi-zone distance-weighted density analysis |
| **Accessibility** | 25% | Public transportation connectivity | Logarithmic transit variety bonus |

---

## Technology Stack

### Frontend
- **Next.js 14** — App Router & Server Components
- **TypeScript** — Type-safe architecture
- **Tailwind CSS** — Modern styling
- **Framer Motion** — Micro-animations & transitions
- **Shadcn/ui** — Component system

### Backend & Mapping APIs
- **Google Maps Platform**
  - Maps JavaScript API (3D buildings & overlays)
  - Places API (nearby search, autocomplete & place details)
  - Geocoding API (address resolution & reverse geocoding)
  - Directions API (transit analysis)
- **Next.js API Routes** — Serverless route handlers with fallback engine

### Visualization
- **Chart.js & Recharts** — Analytical dashboards
- **Three.js** — 3D spatial models and report previews

---

## Setup & Installation

### Prerequisites
- Node.js 18+
- Google Maps Platform API key (optional — built-in fallback engine provides mock data if API key is not configured)
- Git

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/sicaario/geoscope-credit.git
   cd geoscope-credit
   ```

2. **Install dependencies**
   ```bash
   npm install --legacy-peer-deps
   ```

3. **Configure Environment Variables (Optional)**
   
   Copy `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```
   
   Set your Google Maps API key:
   ```env
   GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
   NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
   ```

4. **Enable Google Maps APIs** (if using custom key):
   - Maps JavaScript API
   - Places API (New)
   - Geocoding API
   - Directions API

5. **Start Development Server**
   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Project Structure

```
geoscope-credit/
├── app/                    # Next.js 14 App Router
│   ├── analysis/          # Location analysis & scoring dashboard
│   ├── docs/              # Documentation & architecture page
│   ├── api/               # Serverless API routes
│   └── globals.css        # Global CSS design tokens
├── components/            # React components
│   ├── ui/                # UI component library
│   ├── map-view.tsx       # Interactive Google Maps & 3D view
│   ├── 3d-visualization.tsx # Three.js visualizations
│   └── location-autocomplete.tsx # Address search & geolocation
├── lib/                   # Utilities & algorithms
│   ├── location-store.ts  # Scoring engine & formulas
│   ├── mock-data.ts       # Fallback mock data provider
│   ├── google-maps.ts     # Maps loader
│   └── utils.ts           # Class merge helpers
└── public/                # Static assets
```

---

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/geocode` | GET | Convert addresses to coordinates |
| `/api/autocomplete` | GET | Address autocomplete suggestions |
| `/api/places` | GET | Find nearby businesses and POIs |
| `/api/transit` | GET | Retrieve public transit stations |
| `/api/place-details` | GET | Detailed place information |
| `/api/reverse-geocode` | GET | Convert coordinates to formatted address |

---

## License

This project is open source and available under the [MIT License](LICENSE).
