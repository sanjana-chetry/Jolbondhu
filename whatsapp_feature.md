# WhatsApp Notification Feature - Implementation Guide

## Overview
This document provides complete implementation details for the WhatsApp notification system in JolBondhu. When citizens submit flood reports, all registered users receive instant WhatsApp notifications.

---

## Twilio Account Credentials

### Account Information
```
Twilio Account SID: YOUR_TWILIO_ACCOUNT_SID
Twilio Auth Token: YOUR_TWILIO_AUTH_TOKEN
Twilio WhatsApp Number: YOUR_TWILIO_WHATSAPP_NUMBER
```

### Registered Notification Recipients
```
Phone Number: +917577042390
User Name: Admin User
Registration Date: 2026-02-02T20:07:42.023Z
```

> **IMPORTANT**: This is a Twilio WhatsApp Sandbox number. Recipients must send `join burst-easy` to `+14155238886` on WhatsApp before receiving messages.

---

## Architecture Overview

### System Flow
```mermaid
graph LR
    A[Citizen App] -->|POST /reports| B[Backend Server]
    B -->|Save to db.json| C[JSON-Server]
    C -->|router.render hook| D[Notification Logic]
    D -->|Query registered users| E[db.json]
    E -->|Phone numbers| F[Twilio Service]
    F -->|Send WhatsApp| G[Recipients]
```

### Component Breakdown

1. **Frontend (JolBondhuApp)**: Citizen submits report with location, issue type, description
2. **Backend (server.js)**: Receives POST request, saves to database
3. **router.render Hook**: Intercepts successful creation (201 status)
4. **Notification Logic**: Fetches registered users, formats message
5. **Twilio Service**: Sends WhatsApp messages via Twilio API

---

## File Structure

```
Backend/
├── .env                          # Twilio credentials
├── server.js                     # Main server with notification hooks
├── services/
│   └── twilioService.js         # WhatsApp messaging logic
├── db.json                       # Database with notification_users collection
├── testReport.js                 # Test script for verification
└── registerAdmin.js              # User registration script
```

---

## Implementation Details

### 1. Environment Configuration

**File**: `Backend/.env`

```env
TWILIO_ACCOUNT_SID=YOUR_TWILIO_ACCOUNT_SID
TWILIO_AUTH_TOKEN=YOUR_TWILIO_AUTH_TOKEN
TWILIO_PHONE_NUMBER=YOUR_TWILIO_WHATSAPP_NUMBER
PORT=3001
```

### 2. Twilio Service Module

**File**: `Backend/services/twilioService.js`

```javascript
const twilio = require('twilio');
require('dotenv').config();

const client = twilio(
    process.env.TWILIO_ACCOUNT_SID,
    process.env.TWILIO_AUTH_TOKEN
);

async function sendWhatsAppNotification(phoneNumber, message) {
    try {
        // Auto-format for WhatsApp
        const to = phoneNumber.startsWith('whatsapp:') 
            ? phoneNumber 
            : `whatsapp:${phoneNumber}`;
        
        const from = `whatsapp:${process.env.TWILIO_PHONE_NUMBER}`;

        const msg = await client.messages.create({
            body: message,
            from: from,
            to: to
        });

        console.log(`WhatsApp Notification sent to ${phoneNumber}: ${msg.sid}`);
        return msg.sid;
    } catch (error) {
        console.error(`Failed to send WhatsApp to ${phoneNumber}:`, error.message);
        throw error;
    }
}

async function broadcastNotifications(phoneNumbers, message) {
    const promises = phoneNumbers.map(phone => 
        sendWhatsAppNotification(phone, message)
    );
    
    try {
        await Promise.all(promises);
    } catch (error) {
        console.error('Some notifications failed:', error);
    }
}

module.exports = {
    sendWhatsAppNotification,
    broadcastNotifications
};
```

**Key Features**:
- Auto-formats phone numbers with `whatsapp:` prefix
- Handles both individual and broadcast messaging
- Error handling with detailed logging
- Uses Twilio Sandbox number for testing

### 3. Server Configuration

**File**: `Backend/server.js`

```javascript
const express = require('express');
const jsonServer = require('json-server');
const path = require('path');
require('dotenv').config();

const { broadcastNotifications } = require('./services/twilioService');

const server = jsonServer.create();
const router = jsonServer.router(path.join(__dirname, 'db.json'));
const middlewares = jsonServer.defaults();

const PORT = process.env.PORT || 3001;

// Use json-server middlewares (includes body-parser)
server.use(middlewares);

// Custom route for user registration
server.post('/register-notification', (req, res) => {
    try {
        const { name, phone } = req.body;
        if (!name || !phone) {
            return res.status(400).json({ error: 'Name and phone required' });
        }

        const db = router.db;
        const users = db.get('notification_users');

        // Check if already registered
        const existing = users.find({ phone }).value();
        if (existing) {
            return res.status(200).json({ 
                message: 'User already registered', 
                user: existing 
            });
        }

        // Create new user
        const newUser = {
            id: Date.now(),
            name,
            phone,
            registeredAt: new Date().toISOString()
        };

        users.push(newUser).write();
        res.status(201).json({ 
            message: 'Registration successful', 
            user: newUser 
        });
    } catch (err) {
        console.error('Registration Error:', err);
        res.status(500).json({ error: err.message });
    }
});

// Hook into successful POST requests
router.render = (req, res) => {
    const data = res.locals.data;
    
    if (res.statusCode === 201) {
        try {
            const db = router.db;
            const recipients = db.get('notification_users').value() || [];
            const phoneNumbers = recipients.map(u => u.phone);

            if (phoneNumbers.length > 0) {
                // Handle /alerts endpoint
                if (req.path === '/alerts' && req.method === 'POST') {
                    if (req.body.channels?.includes('sms')) {
                        const message = `JolBondhu ALERT: ${req.body.title}\n${req.body.message}`;
                        console.log(`Broadcasting alert to ${phoneNumbers.length} users...`);
                        broadcastNotifications(phoneNumbers, message);
                    }
                }
                
                // Handle /reports endpoint
                if (req.path === '/reports' && req.method === 'POST') {
                    const basins = db.get('basins').value() || [];
                    const basin = basins.find(b => b.id === req.body.basinId);
                    
                    const locationText = basin 
                        ? basin.name 
                        : (req.body.location 
                            ? `${req.body.location.lat.toFixed(4)}, ${req.body.location.lng.toFixed(4)}` 
                            : 'Unknown');
                    
                    const message = `JolBondhu CITIZEN REPORT

Issue: ${req.body.issueType || 'Unknown Issue'}
Location: ${locationText}
Reported by: ${req.body.userName || 'Anonymous'}

Details: ${req.body.description || 'No description provided'}

Check the app for more information.`;

                    console.log(`Notifying ${phoneNumbers.length} users about new citizen report...`);
                    broadcastNotifications(phoneNumbers, message);
                }
            }
        } catch (error) {
            console.error('Notification error:', error);
        }
    }
    
    res.jsonp(data);
};

server.use(router);

server.listen(PORT, () => {
    console.log(`JolBondhu Backend running on port ${PORT}`);
});
```

**Critical Implementation Notes**:

1. **Use `jsonServer.create()`** instead of `express()` to avoid body-parser conflicts
2. **router.render hook** executes AFTER successful database write (201 status)
3. **Async notifications** don't block the response to the client
4. **Error handling** ensures one failed notification doesn't break others

### 4. Database Schema

**File**: `Backend/db.json`

```json
{
  "notification_users": [
    {
      "id": 1770062862023,
      "name": "Admin User",
      "phone": "+917577042390",
      "registeredAt": "2026-02-02T20:07:42.023Z"
    }
  ],
  "basins": [...],
  "reports": [...],
  "alerts": [...]
}
```

**Schema Details**:
- `notification_users`: Collection of registered recipients
- `id`: Timestamp-based unique identifier
- `phone`: E.164 format with country code (+91 for India)
- `registeredAt`: ISO 8601 timestamp

---

## Frontend Integration

### User Registration (JolBondhuApp)

**File**: `JolBondhuApp/src/pages/AlertsPage.jsx`

Add settings modal for user registration:

```javascript
const registerForNotifications = async (name, phone) => {
    try {
        const response = await fetch('http://localhost:3001/register-notification', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ name, phone })
        });
        
        const data = await response.json();
        
        if (response.ok) {
            alert('Successfully registered for WhatsApp notifications!');
        } else {
            alert(`Error: ${data.error}`);
        }
    } catch (error) {
        console.error('Registration failed:', error);
        alert('Failed to register. Please try again.');
    }
};
```

### Report Submission

**File**: `JolBondhuApp/src/pages/ReportPage.jsx`

Ensure reports include all required fields:

```javascript
const submitReport = async (reportData) => {
    const payload = {
        basinId: reportData.basinId,
        issueType: reportData.issueType,
        description: reportData.description,
        photoData: reportData.photoData || null,
        location: {
            lat: reportData.location.lat,
            lng: reportData.location.lng,
            accuracy: reportData.location.accuracy
        },
        timestamp: new Date().toISOString(),
        userName: reportData.userName || 'Anonymous'
    };

    const response = await fetch('http://localhost:3001/reports', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
    });

    return response.json();
};
```

---

## Testing & Verification

### 1. Manual Registration Test

**File**: `Backend/registerAdmin.js`

```javascript
async function registerUser() {
    try {
        const response = await fetch('http://localhost:3001/register-notification', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                name: 'Admin User',
                phone: '+917577042390'
            })
        });

        const data = await response.json();
        console.log('✅ Registration Response:', data);
    } catch (error) {
        console.error('❌ Error:', error.message);
    }
}

registerUser();
```

**Run**: `node registerAdmin.js`

### 2. Report Submission Test

**File**: `Backend/testReport.js`

```javascript
async function submitTestReport() {
    try {
        const testReport = {
            basinId: 'jalukbari',
            issueType: 'Waterlogging',
            description: 'Test report for WhatsApp notification verification',
            photoData: null,
            location: { lat: 26.1445, lng: 91.6616, accuracy: 50 },
            timestamp: new Date().toISOString(),
            userName: 'Test User'
        };

        const response = await fetch('http://127.0.0.1:3001/reports', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(testReport)
        });

        if (!response.ok) {
            const text = await response.text();
            console.error('❌ Error Response:', text);
            return;
        }

        const data = await response.json();
        console.log('✅ Report submitted successfully!');
        console.log('Report ID:', data.id);
        console.log('📱 Check your WhatsApp for the notification!');
    } catch (error) {
        console.error('❌ Error:', error.message);
    }
}

submitTestReport();
```

**Run**: `node testReport.js`

### 3. Expected Server Logs

```
Notifying 1 users about new citizen report (Waterlogging)...
POST /reports 201 106.248 ms - 385
WhatsApp Notification sent to +917577042390: SMfdc26c7fc89208356df71662280753ee
```

### 4. Expected WhatsApp Message

```
JolBondhu CITIZEN REPORT

Issue: Waterlogging
Location: Jalukbari (Main)
Reported by: Test User

Details: Test report for WhatsApp notification verification

Check the app for more information.
```

---

## Troubleshooting Guide

### Issue 1: "stream is not readable" Error

**Cause**: Duplicate body-parser middleware conflict

**Solution**: Use `jsonServer.create()` instead of `express()`, and rely on json-server's built-in body-parser

### Issue 2: Messages Not Received

**Checklist**:
1. ✅ Verify Twilio credentials in `.env`
2. ✅ Confirm phone number is registered in `notification_users`
3. ✅ Check recipient joined Sandbox: send `join burst-easy` to `+14155238886`
4. ✅ Verify phone number format: `+[country code][number]` (e.g., `+917577042390`)
5. ✅ Check server logs for Twilio API errors

### Issue 3: Server Crashes on Large db.json

**Cause**: Base64 photo data makes db.json too large (5MB+)

**Solutions**:
- Store photos in separate file system or cloud storage
- Reference photos by URL/path instead of embedding
- Implement photo compression before storage

### Issue 4: Port Already in Use

**Solution**:
```bash
# Windows
taskkill /F /IM node.exe

# Linux/Mac
killall node
```

---

## Deployment Considerations

### Production Twilio Setup

1. **Upgrade from Sandbox**: 
   - Request WhatsApp Business API access from Twilio
   - Get approved WhatsApp Business Profile
   - Update `TWILIO_PHONE_NUMBER` to approved number

2. **Environment Variables**:
   ```env
   TWILIO_ACCOUNT_SID=<production_sid>
   TWILIO_AUTH_TOKEN=<production_token>
   TWILIO_PHONE_NUMBER=<approved_whatsapp_number>
   ```

3. **Security**:
   - Never commit `.env` to version control
   - Use environment-specific `.env` files
   - Rotate auth tokens periodically

### Scaling Considerations

1. **Rate Limiting**: Twilio has message rate limits
   - Implement queue system for large broadcasts
   - Use batch processing for 100+ recipients

2. **Error Handling**:
   - Retry failed messages with exponential backoff
   - Log failed deliveries to separate collection
   - Implement admin dashboard for delivery status

3. **Database Optimization**:
   - Index `notification_users` by phone number
   - Archive old reports to prevent db.json bloat
   - Consider migrating to PostgreSQL/MongoDB for production

---

## Dependencies

### Backend
```json
{
  "dependencies": {
    "twilio": "^5.3.7",
    "dotenv": "^17.2.3",
    "json-server": "^0.17.4",
    "cors": "^2.8.5"
  }
}
```

### Installation
```bash
cd Backend
npm install twilio dotenv json-server cors
```

---

## API Reference

### POST /register-notification

Register a user for WhatsApp notifications.

**Request**:
```json
{
  "name": "John Doe",
  "phone": "+917577042390"
}
```

**Response (201)**:
```json
{
  "message": "Registration successful",
  "user": {
    "id": 1770062862023,
    "name": "John Doe",
    "phone": "+917577042390",
    "registeredAt": "2026-02-02T20:07:42.023Z"
  }
}
```

**Response (200 - Already Registered)**:
```json
{
  "message": "User already registered",
  "user": { ... }
}
```

### POST /reports

Submit a citizen report (triggers WhatsApp notifications).

**Request**:
```json
{
  "basinId": "jalukbari",
  "issueType": "Waterlogging",
  "description": "Severe flooding on Main Road",
  "photoData": null,
  "location": {
    "lat": 26.1445,
    "lng": 91.6616,
    "accuracy": 50
  },
  "timestamp": "2026-02-03T01:47:00.000Z",
  "userName": "Citizen Name"
}
```

**Response (201)**:
```json
{
  "id": 9,
  "basinId": "jalukbari",
  "issueType": "Waterlogging",
  ...
}
```

### POST /alerts

Broadcast an admin alert (triggers WhatsApp if SMS channel enabled).

**Request**:
```json
{
  "title": "Flood Warning",
  "message": "Heavy rainfall expected. Stay alert.",
  "channels": ["sms", "push"],
  "severity": "high"
}
```

---

## Future Enhancements

1. **Two-Way Communication**: Allow users to reply to notifications
2. **Rich Media**: Send images/videos via WhatsApp
3. **Delivery Tracking**: Track read receipts and delivery status
4. **User Preferences**: Allow users to customize notification types
5. **Multi-Language**: Send notifications in user's preferred language
6. **Scheduled Messages**: Queue messages for optimal delivery times

---

## Quick Start Checklist

For a future agent implementing this feature:

- [ ] Copy `.env` file with Twilio credentials
- [ ] Install dependencies: `npm install twilio dotenv json-server cors`
- [ ] Create `services/twilioService.js` with WhatsApp logic
- [ ] Update `server.js` to use `jsonServer.create()`
- [ ] Add `router.render` hook for notifications
- [ ] Add `notification_users` collection to `db.json`
- [ ] Create `/register-notification` endpoint
- [ ] Test with `registerAdmin.js` script
- [ ] Verify with `testReport.js` script
- [ ] Confirm WhatsApp message delivery
- [ ] Update frontend with registration UI

---

**Last Updated**: 2026-02-03  
**Tested With**: Twilio WhatsApp Sandbox  
**Production Ready**: Requires WhatsApp Business API approval
