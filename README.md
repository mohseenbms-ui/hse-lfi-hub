# HSE LFI Hub — Learning From Incidents
## Company HSE Safety Platform

A full Progressive Web App (PWA) for sharing Learning From Incidents (LFI) across your organization.

---

## 📱 What's Included

| Feature | Details |
|---|---|
| LFI Feed | All incidents with severity, source, tags, read rates |
| Incident Detail | Full what/cause/lessons/actions view |
| Employee Feedback | Mandatory feedback recorded with name, role, timestamp |
| Push Notifications | Alerts for all employees from CEO to site workers |
| HSE Dashboard | Stats, category breakdown, engagement by level |
| Audit Export | PDF/Excel export for client audit submission |
| New LFI Form | Post new incidents with full details |
| User Profiles | Role-based access (Worker / Supervisor / HSE / CEO) |
| Offline Mode | Works without internet via Service Worker |
| PWA Install | Add to home screen on iPhone and Android |

---

## 🚀 How to Deploy (3 Steps)

### Option A — Free Hosting (Netlify)
1. Go to https://netlify.com and create a free account
2. Drag and drop this entire folder onto the Netlify dashboard
3. Your app is live at a URL like: https://hse-lfi-hub.netlify.app
4. Share the URL with all employees — they can add it to their home screen

### Option B — Your Own Web Server
1. Upload all files to your web server (Apache/Nginx)
2. Make sure HTTPS is enabled (required for PWA install and push notifications)
3. Access via your company domain

### Option C — Internal Company Portal
- Host on your company's intranet
- Link from your company email/Teams/WhatsApp
- No app store needed

---

## 📲 How Employees Install on Their Phone

### iPhone:
1. Open Safari and go to the app URL
2. Tap the Share button (box with arrow)
3. Tap "Add to Home Screen"
4. Tap "Add" — app icon appears on home screen

### Android:
1. Open Chrome and go to the app URL
2. Tap the 3-dot menu
3. Tap "Install App" or "Add to Home Screen"
4. Done — app installs instantly

---

## 🔧 Making It Your Own

### Change Company Name
In `index.html`, find "HSE LFI Hub" and replace with your company name.

### Add Your Logo
Replace the shield SVG in the `<header>` section with your company logo.

### Real Push Notifications
To send real push notifications to employees' phones, connect:
- **Firebase Cloud Messaging (FCM)** — free, handles iOS + Android
- **OneSignal** — easier setup, free tier available
- Both integrate with a simple JavaScript SDK

### Real Database
To store incidents and feedback permanently:
- **Firebase Firestore** — free tier, real-time, easy setup
- **Supabase** — open source Firebase alternative
- **Your own SQL database** — connect via a REST API

### Email Notifications
- **SendGrid** or **Mailchimp** — trigger emails when new LFI is posted
- **Microsoft Power Automate** — if your company uses Microsoft 365

---

## 👥 User Roles

| Role | Can View | Can Post LFI | Can See Dashboard |
|---|---|---|---|
| Site Worker | ✅ | ❌ | ❌ |
| Supervisor | ✅ | ✅ | ❌ |
| HSE Manager | ✅ | ✅ | ✅ |
| CEO | ✅ | ✅ | ✅ |

---

## 📋 Files Structure

```
hse-lfi-app/
├── index.html          — Main app shell
├── manifest.json       — PWA configuration
├── sw.js               — Service worker (offline support)
├── css/
│   └── app.css         — All styles
├── js/
│   ├── data.js         — All incident and user data
│   └── app.js          — All app logic
└── icons/
    ├── icon-192.png    — App icon (home screen)
    └── icon-512.png    — App icon (splash screen)
```

---

## 🔒 Security Notes

- For production, add authentication (company email login via Azure AD or Google Workspace)
- All feedback data should be stored on a secure server, not just in browser memory
- Consider GDPR/data protection requirements for employee feedback storage
- HTTPS is mandatory for PWA installation and push notifications

---

## 📞 Next Steps

1. **Deploy** using one of the options above
2. **Test** on your own phone first
3. **Share the URL** with your HSE team for review
4. **Connect a real database** for production use
5. **Add real notification** integration
6. **Train HSE staff** on posting LFIs

---

Built for HSE Learning From Incidents · Version 2.0
