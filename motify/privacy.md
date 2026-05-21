# MOTify: Privacy Policy

**Last updated: 21 May 2026**  
**Developer: Osirisborn Studio**  
**App: MOTify: MOT Reminder & Tracker**  
**Package: com.osirisborn.mottracker**

---

## 1. Overview

MOTify is a UK MOT expiry tracker. All data is stored on your device. We do not operate a backend server, database, or analytics service. We do not collect, store, or share your personal data with third parties.

---

## 2. Data we collect

### 2.1 Vehicle registration marks (VRMs)

You enter vehicle registration marks (VRMs) to look up MOT history. A VRM is personal data under UK GDPR because it can be used to identify the registered keeper of a vehicle via DVLA records.

**What we do with your VRM:**
- Store it on your device in a local SQLite database (visible only to you and the app)
- Send it to our Cloudflare Worker proxy to make an anonymised DVSA API lookup on your behalf

**What we do NOT do:**
- Store your VRM on any server (the Cloudflare Worker processes the request and discards it immediately -- no logs, no database)
- Share your VRM with any third party beyond the DVSA government API
- Associate your VRM with your identity, device ID, or any other personal data

### 2.2 MOT history

MOT test dates, results, mileage, and defects returned by the DVSA API are stored locally in an SQLite database on your device. This data is not transmitted anywhere.

### 2.3 Notification reminders

If you enable reminders, we schedule local push notifications on your device. These are delivered entirely on-device. We do not use a push notification server.

Notification content includes MOT expiry dates and vehicle registrations. Notifications are marked lockscreenVisibility: PRIVATE so they are not visible on your lock screen without unlocking your device.

---

## 3. Data we do NOT collect

- Name, email address, or any identity information
- Location data
- Device identifiers (IMEI, Android ID, advertising ID)
- Crash reports or analytics
- Browsing or usage behaviour
- Payment details (if you purchase Premium, payment is handled by Google Play -- we receive no card data)

---

## 4. Third-party services

| Service | Purpose | Data sent | Stores data? |
|---------|---------|-----------|-------------|
| DVSA MOT History API (gov.uk) | MOT history lookup | Vehicle registration | No -- lookup only |
| Cloudflare Workers | Proxy for DVSA API key protection | Vehicle registration | No -- request only, no logs |
| Google Play Billing | Premium purchase (one-time GBP2.99) | Payment handled by Google | Google privacy policy applies |
| RevenueCat | Premium entitlement management | Anonymous user ID, purchase receipt, app version/platform | Yes -- anonymised purchase data only. [RevenueCat Privacy Policy](https://www.revenuecat.com/privacy) |

---

## 5. Data retention

All your data lives in the app private SQLite database on your device. It is deleted when you:
- Use Delete all vehicles and data in Settings
- Uninstall MOTify

We have no access to your data and no ability to delete it on your behalf.

---

## 6. Children's privacy

MOTify is not directed at children under 13. We do not knowingly collect data from children.

---

## 7. Your rights under UK GDPR

Because we do not store your data on any server, standard data subject requests (access, erasure, portability) are fulfilled by uninstalling the app or using the in-app delete function.

If you have a question about privacy, contact: osirisborn.studio@gmail.com

---

## 8. Changes to this policy

If we make material changes, we will update the Last updated date above and note the changes in the Play Store release notes.

---

## 9. Contact

**Osirisborn Studio**  
Email: osirisborn.studio@gmail.com  
App: MOTify: MOT Reminder & Tracker  
Package: com.osirisborn.mottracker
