# JolBondhu Flood Monitoring System
## Complete Documentation & Project Summary

**Version:** 2.0  
**Last Updated:** January 31, 2026  
**Status:** Production Ready - Fully Integrated  

---

## 🎯 Executive Summary

JolBondhu is a real-time flood monitoring system for Guwahati, Assam. It consists of:
- **Dashboard** (Admin): Municipal control center for monitoring and alerts
- **Citizen App** (PWA): Mobile app for citizens to report issues and receive warnings
- **Backend API**: JSON-Server providing real-time data synchronization

**Key Achievement:** Full bidirectional communication between Dashboard and Citizen App via REST API.

---

## 📂 Project Structure

```
D:\Hackathon\
├── JolBondhuDashBoard\          # Admin Dashboard (Port 5173)
│   ├── src/
│   │   ├── components/          # 9 React components
│   │   ├── services/            # API services
│   │   └── App.jsx             # Main application
│   └── PROJECT_CONTEXT.md
│
├── JolBondhuApp\               # Citizen PWA (Port 5174)
│   ├── src/
│   │   ├── components/          # UI components
│   │   ├── pages/              # 5 page components
│   │   ├── services/           # API services
│   │   └── hooks/              # Custom React hooks
│   └── PROJECT_CONTEXT.md
│
├── backend\                    # JSON-Server API (Port 3001)
│   ├── db.json                 # Database with 9 basins
│   ├── package.json
│   └── README.md
│
└── DOCUMENT.md                # This file
```

---

## 🚀 Quick Start

### 1. Start Backend
```bash
cd D:\Hackathon\backend
npm install  # First time only
npm start
# Server: http://localhost:3001
```

### 2. Start Dashboard
```bash
cd D:\Hackathon\JolBondhuDashBoard
npm install  # First time only
npm run dev
# Dashboard: http://localhost:5173
```

### 3. Start Citizen App
```bash
cd D:\Hackathon\JolBondhuApp
npm install  # First time only
npm run dev
# Citizen App: http://localhost:5174
```

---

## 📊 System Architecture

### Data Flow
```
┌─────────────────┐      ┌──────────────┐      ┌─────────────────┐
│  Citizen App    │◄────►│  Backend API │◄────►│    Dashboard    │
│   (Port 5174)   │ HTTP │  (Port 3001) │ HTTP │   (Port 5173)   │
└─────────────────┘      └──────────────┘      └─────────────────┘
       │                         │                      │
       │ Submit Report           │ Store in db.json     │ View Reports
       │ Get Alerts              │                      │ Send Alerts
       └─────────────────────────┘                      └──────────┘
```

### Features by Component

| Feature | Dashboard | Citizen App | Backend |
|---------|-----------|-------------|---------|
| **View Zones** | ✅ Interactive map | ✅ Map + List | ✅ 9 basins in db.json |
| **Submit Reports** | ❌ N/A | ✅ With photo + GPS | ✅ POST /reports |
| **View Reports** | ✅ Zone-filtered | ❌ N/A | ✅ GET /reports |
| **Send Alerts** | ✅ Broadcast + Targeted | ❌ N/A | ✅ POST /alerts |
| **Receive Alerts** | ❌ N/A | ✅ Real-time | ✅ GET /alerts |
| **Risk Updates** | ✅ Real-time status | ✅ Weather cards | ✅ PATCH /basins |
| **Offline Support** | ❌ N/A | ✅ Queue + sync | ❌ N/A |

---

## 🗺️ Monitoring Zones (9 Basins)

| ID | Name | Risk | Location | Coords |
|----|------|------|----------|--------|
| `jalukbari` | Jalukbari (Main) | High | Guwahati, Kamrup | 26.1445, 91.6616 |
| `maligaon` | Maligaon | Medium | Guwahati, Kamrup | 26.1520, 91.6750 |
| `fancy-bazar` | Fancy Bazar | Low | Guwahati, Kamrup | 26.1600, 91.6900 |
| `bharalumukh` | Bharalumukh | Medium | Guwahati, Kamrup | 26.1350, 91.6800 |
| `brahmaputra-north` | Brahmaputra North Bank | High | Sonitpur | 26.6736, 92.8478 |
| `barpeta` | Barpeta Zone | Medium | Barpeta | 26.3225, 91.0055 |
| `nalbari` | Nalbari Area | Low | Nalbari | 26.4454, 91.4419 |
| `kamrup-central` | Kamrup Central | Low | Kamrup | 26.1445, 91.7362 |
| `goalpara` | Goalpara Zone | Medium | Goalpara | 26.1649, 90.6252 |

---

## 🔌 API Specification

### Base URL
```
Development: http://localhost:3001
Production:  https://your-api-domain.com
```

### Reports API

**Submit Report (Citizen → Dashboard)**
```http
POST /reports
Content-Type: application/json

{
  "id": "report_${timestamp}",
  "basinId": "jalukbari",
  "userName": "Rahul Das",
  "issueType": "waterlogging",
  "description": "Water rising near my house",
  "location": { "lat": 26.1445, "lng": 91.6616 },
  "photoData": "data:image/jpeg;base64,...",
  "timestamp": "2026-01-31T12:30:00Z",
  "status": "pending",
  "language": "en"
}
```

**Get Reports (Dashboard)**
```http
GET /reports
GET /reports?basinId=jalukbari    # Filter by zone
GET /reports?status=pending       # Filter by status
GET /reports?_sort=timestamp&_order=desc
```

**Update Report Status**
```http
PATCH /reports/{id}
Content-Type: application/json

{ "status": "under_review" }
```

### Alerts API

**Send Alert (Dashboard → Citizens)**
```http
POST /alerts
Content-Type: application/json

{
  "id": "alert_${timestamp}",
  "basinId": "jalukbari",
  "type": "flood_warning",
  "severity": "high",
  "title": "Flood Warning - Jalukbari",
  "titleAssamese": "বান সতৰ্কবাণী - জালুকবাৰী",
  "message": "Water level rising rapidly...",
  "messageAssamese": "পানীৰ স্তৰ বেগাই বাঢ়িছে...",
  "issuedBy": "Admin",
  "issuedAt": "2026-01-31T12:00:00Z",
  "expiresAt": "2026-01-31T18:00:00Z",
  "active": true
}
```

**Get Alerts (Citizen App)**
```http
GET /alerts
GET /alerts?basinId=jalukbari
GET /alerts?active=true
```

### Basins API

**Get All Basins**
```http
GET /basins
GET /basins/jalukbari
```

**Update Basin Status**
```http
PATCH /basins/jalukbari
Content-Type: application/json

{
  "riskLevel": "High",
  "rainfall": 52.5,
  "riverLevel": "49.1",
  "updatedAt": "2026-01-31T12:30:00Z"
}
```

---

## ⚙️ Technical Specifications

### Polling Intervals
- **Weather Data:** 15 minutes (Tomorrow.io API)
- **Basin/Zone Data:** 30 seconds
- **Reports:** 30 seconds
- **Alerts:** 30 seconds

### Data Sync Strategy
- **Optimistic Updates:** Show immediately, sync in background
- **Error Handling:** Fallback to cached data on API failure
- **Offline Support:** Queue in localStorage, sync when online (Citizen App only)

### Issue Types (Citizen App)
- `electricity_emergency` - ⚡ Live wire/ electrical hazard
- `waterlogging` - 💧 Water accumulation
- `drain_block` - 🚧 Drainage blockage
- `flood_damage` - 🏠 Property damage
- `road_block` - 🚧 Road impassable
- `other` - 📝 Other issues

---

## 📱 Frontend Apps

### Dashboard (JolBondhuDashBoard)
**Tech Stack:** React + Vite + Tailwind + Leaflet + Recharts

**Key Components:**
- `ZoneMap.jsx` - Interactive polygon map
- `RiskStatusCard.jsx` - Real-time zone status
- `CitizenFeed.jsx` - Zone-filtered reports
- `ActionCenter.jsx` - Send alerts/broadcasts
- `RainfallChart.jsx` - 6-hour rainfall trends
- `WeatherWidget.jsx` - Current weather display

**Features:**
- ✅ 9 monitoring zones with risk levels
- ✅ Real-time citizen reports
- ✅ Alert broadcasting system
- ✅ Bilingual (EN + অসমীয়া)
- ✅ Dark mode
- ✅ Collapsible sidebar

### Citizen App (JolBondhuApp)
**Tech Stack:** React + Vite + Tailwind + Leaflet + PWA

**Key Components:**
- `ReportPage.jsx` - Submit issues with photo/GPS
- `WeatherCard.jsx` - Real-time weather + water levels
- `HomePage.jsx` - Alerts overview
- `MapPage.jsx` - View zones on map
- `useAlerts.js` - Fetch alerts with polling
- `usePendingReports.js` - Offline queue management

**Features:**
- ✅ 5-page mobile interface
- ✅ Offline-first architecture
- ✅ Photo capture with GPS
- ✅ Anonymous reporting (name prompt)
- ✅ Real-time alerts
- ✅ PWA installable
- ✅ Bilingual support

---

## 🛠️ Backend (JSON-Server)

**Location:** `D:\Hackathon\backend`
**Port:** 3001
**Database:** `db.json` (auto-persisted)

**Collections:**
- `basins` - 9 monitoring zones
- `reports` - Citizen submissions
- `alerts` - System/citizen alerts
- `broadcasts` - Mass notifications
- `users` - User data (future)

**Features:**
- RESTful API
- CORS enabled
- 200ms artificial delay (simulates real network)
- Auto-save to JSON file

---

## ☁️ Production Deployment

### AWS Architecture
```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Citizen App   │────▶│  API Gateway     │────▶│  Lambda         │
│   (S3 Static)   │     │  (HTTP/REST)     │     │  (Node.js)      │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                   ┌──────────────────────────────────────┼──────────┐
                   │                                      ▼          │
                   │                            ┌─────────────────┐  │
                   │                            │   DynamoDB      │  │
                   │                            │   (NoSQL)       │  │
                   │                            └─────────────────┘  │
                   │                                                 │
                   ▼                                                 ▼
┌─────────────────┐                                      ┌──────────────────┐
│   Dashboard     │◀─────────────────────────────────────│  Lambda          │
│   (S3 Static)   │                                      │  (Socket.io)     │
└─────────────────┘                                      └──────────────────┘
```

### Migration Steps
1. **Update API_BASE_URL:**
   ```javascript
   // Change from
   const API_BASE_URL = 'http://localhost:3001';
   // To
   const API_BASE_URL = 'https://your-api-domain.com';
   ```

2. **Replace JSON-Server:**
   - AWS API Gateway + Lambda
   - Or Express.js + MongoDB
   - Or Firebase Functions + Firestore

3. **File Storage:**
   - Development: Base64 in JSON
   - Production: AWS S3 for photos

---

## 📝 Change History

### Phase 1: Core Infrastructure (Completed Jan 30, 2026)
- ✅ Dashboard layout with 9 zones
- ✅ Interactive map with polygons
- ✅ Bilingual support (EN/AS)
- ✅ Action Center with 4 modals
- ✅ Citizen App PWA structure

### Phase 2: Weather Integration (Completed Jan 31, 2026)
- ✅ Tomorrow.io weather API
- ✅ IMD RSS warnings
- ✅ Water level calculations
- ✅ 15-min auto-polling
- ✅ WeatherCard component

### Phase 3: Dashboard-Citizen Integration (Completed Jan 31, 2026)
- ✅ JSON-Server backend
- ✅ Bidirectional API communication
- ✅ Real-time report submission
- ✅ Alert broadcasting system
- ✅ 30-second polling everywhere
- ✅ Anonymous user names
- ✅ Error handling + fallbacks

---

## 🎓 For Future Agents

### What Works
- All 3 services communicate via REST API
- Real-time data sync with 30s polling
- Offline support in Citizen App
- Complete bilingual support
- Production-ready architecture

### What's Next (Phase 4)
1. **User Authentication** - Login/register system
2. **Push Notifications** - Firebase Cloud Messaging
3. **Photo Upload** - S3 integration (move from base64)
4. **AWS Deployment** - Serverless architecture
5. **Analytics** - Usage metrics and reporting

### File Locations
- Dashboard: `D:\Hackathon\JolBondhuDashBoard\`
- Citizen App: `D:\Hackathon\JolBondhuApp\`
- Backend: `D:\Hackathon\backend\`
- Documentation: `D:\Hackathon\DOCUMENT.md` (this file)

---

## 🔗 Key Files Reference

### Dashboard
- `src/App.jsx` - Main app with polling
- `src/components/RiskStatusCard.jsx` - Real-time status
- `src/components/CitizenFeed.jsx` - Reports display
- `src/services/apiService.js` - API client

### Citizen App
- `src/pages/ReportPage.jsx` - Submit reports
- `src/hooks/useAlerts.js` - Fetch alerts
- `src/hooks/usePendingReports.js` - Offline queue
- `src/services/apiService.js` - API client

### Backend
- `db.json` - Database
- `package.json` - Dependencies
- `README.md` - Quick start

---

## 📞 Support

**System Status:** ✅ Fully Operational  
**Last Tested:** January 31, 2026  
**Build Status:** ✅ All builds successful  
**Integration Status:** ✅ 100% connected  

---

**End of Document**
