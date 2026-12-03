# 🥛 Milk Delivery Record

A simple record app for milk sellers (doodh walay) and small dairy shops.
It keeps daily milk entries, payments and balances for every home, so there are **no disputes at month end**.

- **Android APK:** `MilkDeliveryRecord.apk` — current version **2.7**
- **Web app:** full web version with the same features (server-backed)
- **Price:** Free to use · Paid membership **Rs 1000/month**
- **Languages:** English + اردو — one tap switches **all** text in the app

---

## Who it is for

- Milk sellers who deliver milk to homes every day
- Small dairy shops with regular home customers
- Anyone who needs a clean monthly milk + payment record per home

## What it does

### Seller app (5 pages, top menu)
| Page | What happens there |
|---|---|
| **Dashboard** | This month's total, homes count, received and balance. Search any customer by name and open their record. |
| **Today** | Every home listed with its daily litres pre-filled. Mark Present / Absent / Extra, then tap **that home's own Save button**. |
| **Homes** | Add / search homes (name, address, phone, daily litres, rate). Each home has **Open Record**, **Copy Customer Link** and **Delete**. |
| **Payments** | Select a home — only that home's summary and payments are shown. Add a payment (amount, date, note). Delete any payment. |
| **Settings** | Default rate, plan, Export Backup (JSON), and the Account section (below). |

### Record per home
- Day-by-day table for the month: date, milk, rate, amount
- Month total litres, total amount, paid, balance
- **📤 Share Record** — full text summary, ready to send
- **Share on WhatsApp** — sends the record to the customer's number
- Delete a single day's entry, or delete the whole home — always with an in-app **Yes, Delete / Cancel** confirmation

### Accounts (Login / Sign Up)
- **Sign Up:** Shop/Seller Name, Phone Number, **Username** (3+ characters, letters/numbers/dot/underscore, unique) and Password
- **Login:** Username + Password (the phone number also works in the username box)
- **Forgot Password:** reset with username/phone + the exact shop name used at sign up
- **Settings → Account:** see and change your login username, **Change Password** (current password required), **Logout**
- **👁 Eye button** on every password field — tap to show, tap again to hide

### Membership
| Plan | Homes | Price |
|---|---|---|
| **Free** | up to 15 homes | Rs 0 |
| **Paid** | up to 300 homes | **Rs 1000/month** |

### Admin Panel
- Open it from the **Admin Login** link on the Login page, or the **Admin Panel** button in Settings
- Default admin login: username `admin`, password `admin123` — **change it after first login** (inside the panel)
- The admin can, for every seller:
  - Switch membership **Free ↔ Paid**
  - **Reset the seller's password**
  - **Activate / Deactivate** the account (deactivated sellers cannot log in)
  - **Delete the seller account** and all its data (with confirmation)
- Admin can also change the admin password and log out

### Language
- Tap **اردو / EN** in the top bar — **every** label, button, placeholder, message and alert switches language, including open pages, records and the Admin Panel

---

## How the data is stored

- **APK:** all data stays **on the phone** (app storage). Uninstalling the app removes it — use **Settings → Export Backup (JSON)** to keep a copy.
- **Web app:** data is stored on the server database, per seller account.
- Installing a newer APK **over** the old one keeps all data (every version is signed with the same key).

## Running the web version locally

The app in this folder is a single static page (`index.html`) plus AdSense-ready pages
(`about.html`, `privacy.html`, `terms.html`, `contact.html`, `ads.txt`).

```bash
# any static server works, for example:
python3 -m http.server 8000
# then open http://localhost:8000
```

Optional settings (AdSense / AdMob IDs, Supabase) live in `config.js` — see `ADSENSE-CHECKLIST.md`.
The hosted web app (server-backed accounts, admin login) is the full version of the same design.

## Building the Android APK

Full steps: `android/BUILD-ANDROID.md`. In short:

1. Copy `index.html` into the Android project's `app/src/main/assets/www/`
2. Build with the Android SDK build-tools (`aapt2` → `d8` → `zipalign` → `apksigner`)
3. **Always sign with the same keystore**, so updates install over the old app and user data survives

App details: package `com.milkdeliveryrecord.app`, min Android 7.0 (API 24), target API 34.

## Going live (owner steps only)

These need the owner's own accounts and cannot be done by anyone else:

- **Play Store:** Google Play developer account ($25 one-time, paid to Google), your own signing key, then upload the AAB — see `PLAY-STORE-LISTING.md`
- **AdSense (web):** your own domain + real contact email on the legal pages, then apply — see `ADSENSE-CHECKLIST.md`
- **Ads in the APK:** use **AdMob** (Google's mobile ad network), not AdSense

## Files in this package

| File | Purpose |
|---|---|
| `index.html` | The complete app (also the APK's inner page) |
| `config.js` | AdSense / AdMob / Supabase slots (empty by default) |
| `manifest.webmanifest`, `service-worker.js` | PWA support |
| `about / privacy / terms / contact.html`, `ads.txt` | AdSense-ready pages (replace name/email with your own) |
| `supabase/schema.sql` | Optional cloud database schema |
| `capacitor.config.json`, `package.json` | Optional Capacitor build route |
| `android/BUILD-ANDROID.md` | APK build instructions |
| `README-DEPLOY.md` | Deployment guide |
| `ADSENSE-CHECKLIST.md` | AdSense approval checklist |
| `PLAY-STORE-LISTING.md` | Ready Play Store listing text |
| `test/simulate-month.js` | Month simulation test (30 days × 5 homes — totals verified exact) |

## Version history

| Version | Highlights |
|---|---|
| 1.0 | First working APK: homes, daily entry, payments, balances |
| 1.1–1.3 | App icon; Payments shows the selected person only; per-home Save button |
| 1.4 | All-English text + اردو language switch; top menu 3 + 2 layout |
| 1.5–1.6 | Search customer by name; Share Record + WhatsApp; delete buttons with confirmation |
| 1.7 | Purchaser view-code block removed from Dashboard |
| 1.8 | Delete bug fixed (in-app confirmation box) |
| 1.9 | Login/Logout, Change Password, Forgot Password reset |
| 2.0 | Separate Login and Sign Up pages, login usernames |
| 2.1 | Admin Panel: memberships, seller password reset, activate/deactivate, delete seller |
| 2.2 | 👁 Eye button on all password fields |
| 2.3 | Admin login hardened (saved default admin, clear error messages, Admin Panel button in Settings) |
| 2.4 | Admin login instructions text removed from the login page |
| 2.5 | Language switch now converts **all** text in the app (EN/اردو) |
| 2.6 | Paid membership price set to **Rs 1000/month** |
| 2.7 | Morning + Evening entries · previous balance carry-forward · outstanding list with WhatsApp reminders · PDF monthly bill (print) · backup restore + CSV export · calendar view · pause/vacation days · Save All + Undo · opening balance + extra charges/discount · edit payment |

---

*Milk Delivery Record — clear records, no disputes.*
