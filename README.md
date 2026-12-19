<div align="center">

<img src="docs/images/logo.png" alt="Athr logo" width="120" />

# Athr · أثر

**A complete, privacy-first Islamic companion app built with Flutter.**
Quran, Tafsir, Hadith, Athkar, prayer times with Adhan, a Salawat reminder, Qibla, Zakat, and the Hijri calendar, in Arabic and English.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![State](https://img.shields.io/badge/state-BLoC%20%2F%20Cubit-8A2BE2)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20iOS-3DDC84)
![Privacy](https://img.shields.io/badge/tracking-none-0F4C3A)
![Version](https://img.shields.io/badge/version-1.0.0-0F4C3A)
![Google Play](https://img.shields.io/badge/Google%20Play-coming%20soon-414141?logo=googleplay)

[العربية](#نبذة-بالعربية) · [Features](#features) · [Architecture](#architecture) · [Privacy Policy](https://faressallam75.github.io/athr-atzkar/privacy/)

</div>

> This repository is the public showcase for Athr. The source code is maintained in a private repository.

---

## Table of Contents

1. [Overview](#overview)
2. [Screenshots](#screenshots)
3. [Features](#features)
4. [Tech Stack](#tech-stack)
5. [Architecture](#architecture)
6. [How It Works](#how-it-works)
7. [Permissions](#permissions)
8. [Privacy](#privacy)
9. [Data Sources & Attribution](#data-sources--attribution)
10. [Known Limitations](#known-limitations)
11. [Roadmap](#roadmap)
12. [Contact](#contact)
13. [License](#license)
14. [نبذة بالعربية](#نبذة-بالعربية)

---

## Overview

**Athr** (Arabic: *أثر*, "trace") brings the daily tools of a Muslim's life into one fast, clean app. Its core is designed to work **offline**:

- The **Quran text** ships inside the app (Tanzil Uthmani), rendered in the *Amiri Quran* font.
- **Prayer times** and the **Qibla direction** are calculated **on the device** with astronomical formulas. Your location never leaves your phone.
- **Adhan notifications** are scheduled locally up to 30 days ahead and refreshed daily in the background.
- An optional **"Send blessings upon the Prophet ﷺ" reminder** plays a recorded salawat every 15, 30, or 60 minutes, even when the app is closed.

Online content (Tafsir, recitation audio, Hadith, Duas, Names of Allah, Hijri calendar, Zakat info) is fetched from [Ummah API](https://ummahapi.com/api/docs) and cached on the device, so anything you've opened once stays available without a connection.

There are no accounts, no ads, no analytics, and no Firebase.

---

## Screenshots

| Quran reader | Tafsir (Ibn Kathir) | Ayah actions | Settings |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/quran_reader.png" width="200"/> | <img src="docs/screenshots/quran_tafsir.png" width="200"/> | <img src="docs/screenshots/ayah_actions.png" width="200"/> | <img src="docs/screenshots/settings.png" width="200"/> |

---

## Features

### 📖 Quran
- The full Mushaf, **bundled offline**: the official Tanzil Uthmani text in the Amiri Quran font, with a Basmala header per surah.
- A surah index with metadata and **resume where you left off**.
- **Tafsir Ibn Kathir** for any ayah, with correct bidirectional Arabic/English rendering.
- **Ayah-by-ayah recitation audio** with a selectable default reciter.
- Per-ayah actions: bookmark, share, copy, play, tafsir.
- An adjustable Arabic text size.
- **Ayah of the day** on the home screen: a curated verse with a short tafsir (Al-Muyassar in Arabic, Saheeh International in English) that changes each time the app starts.
- **Mutashabihat**: similar verses, including a random-verse mode for memorization review.

### 🕌 Prayer Times & Adhan
- Prayer times are **calculated on the device**, with no network needed.
- **22 calculation methods** (Umm Al-Qura by default, plus Egyptian, MWL, ISNA, Karachi, Gulf, Kuwait, Qatar, Dubai, Turkey Diyanet, JAKIM, and more).
- **Adhan notifications** for all 5 prayers, each with its own short Adhan alert sound (bundled as `.caf` on iOS):
  - Android: scheduled **30 days** ahead with exact alarms, and refreshed daily by a background job.
  - iOS: scheduled **12 days** ahead (60 notifications), within the system's limit of 64 pending notifications.
- Changing the calculation method or location **reschedules the Adhan instantly**.
- Follows the device's time zone.
- A live countdown to the next prayer on the home screen.

### 🔔 Salawat Reminder (صلِّ على النبي ﷺ)
- A recorded "صلِّ على النبي ﷺ" that plays every **15, 30, or 60 minutes**.
- **Off by default.** Turn it on and choose the interval in Settings.
- It's one repeating local notification, so it keeps working **with the app closed** and uses a single iOS slot.
- It has its own custom sound on Android and iOS (`.caf`), on a separate notification channel from the Adhan.
- Rescheduling the Adhan never cancels the reminder.
- If exact alarms aren't allowed (Android 14+), it falls back to approximate timing instead of failing.

### 🧭 Qibla
- A compass-based Qibla finder.
- The Qibla bearing is calculated **locally**, so your location isn't sent anywhere.

### 📿 Athkar & Duas
- Morning, evening, and situational athkar, grouped by category.
- A daily athkar target tracker.

### 📚 Hadith
- Browse the major Hadith collections and their narrations.

### ✨ Asma-ul-Husna & Islamic Names
- The 99 Names of Allah with their meanings and details.
- A dictionary of Arabic-origin Islamic names.

### 💰 Zakat Calculator
- A **correct Nisab-based calculation** using 85 g of gold or 595 g of silver at 2.5%.
- Decimal-safe input.
- **12 currencies**: SAR (default), EGP, USD, EUR, GBP, AED, KWD, QAR, BHD, OMR, JOD, TRY.

### 🗓️ Hijri Calendar
- Today's Hijri date, which auto-refreshes at midnight.
- The Islamic months and upcoming Islamic events.

### ⚙️ App
- **Arabic and English** with full RTL/LTR switching.
- Light and dark themes.
- Offline awareness, with a local cache for every online feature.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Flutter 3.x · Dart 3.x |
| State management | BLoC / Cubit · Equatable |
| Dependency injection | get_it |
| Networking | Dio · dartz (`Either<Failure, T>`) |
| Local storage / cache | Hive |
| Prayer & Qibla math | adhan_dart |
| Notifications | flutter_local_notifications · timezone |
| Background jobs | workmanager (Android) |
| Location & compass | geolocator · geocoding · flutter_compass |
| Audio | just_audio |
| CI | Codemagic |

---

## Architecture

Athr follows a layered **Clean Architecture** with unidirectional data flow:

```mermaid
flowchart LR
    UI[Presentation<br/>Screens & Widgets] -->|calls| C[Business Logic<br/>Cubits]
    C -->|emits States| UI
    C --> R[Data<br/>Repositories]
    C --> S[Core Services<br/>local engines]
    R --> D[Dio Client]
    D --> API[(Ummah API)]
    R <--> H[(Hive Cache)]
    S --> PC[Prayer Calculator]
    S --> TQ[Bundled Quran Text]
    S --> BG[Background Adhan Refresh]
    PC --> N[Local Notifications]
    DR[Salawat Reminder] --> N
    S --> DR
    BG --> PC
```

**Principles**

- **Local first.** Anything that can be computed or bundled is: the Quran text, prayer times, the Qibla direction, and the Adhan schedule. The network is only used for content.
- **Cache then network.** Online content is served from the local cache when it's valid, and fetched only when it isn't.
- **Safe state.** Cubits never emit after they're closed, and they release their timers and listeners.
- **Typed errors.** Failures are returned as values and shown as friendly, localized messages.

---

## How It Works

### Prayer time & Adhan pipeline

```mermaid
sequenceDiagram
    participant App
    participant Loc as Location (foreground)
    participant Calc as Prayer Calculator
    participant Sch as Adhan Scheduler
    participant OS as Notifications
    participant BG as Daily Background Job

    App->>Loc: Get position
    Loc-->>App: lat, lng (stored on device)
    App->>Calc: times(lat, lng, method, date)
    Calc-->>App: Fajr…Isha for each day
    App->>Sch: Schedule all prayers
    Sch->>OS: Cancel all → schedule 5 × N days
    BG->>Calc: Recompute from the saved location
    BG->>Sch: Reschedule (rolling window)
```

- **N** is 30 days on Android and 12 on iOS.
- The background job never asks for permissions or location. It only reuses the last coordinates saved on the device.
- The Adhan scheduler only cancels Adhan notifications. The Salawat reminder is a separate repeating notification, so it survives every reschedule.

### Zakat

```text
nisab  = pricePerGram × (gold ? 85 : 595)
zakat  = wealth >= nisab ? wealth × 0.025 : 0
```

The *hawl* (one full lunar year of ownership) is the user's responsibility and is noted in the app.

---

## Permissions

| Permission | Why |
|---|---|
| Location (fine / coarse) | Calculate prayer times and the Qibla (foreground only) |
| Notifications | Adhan notifications and the Salawat reminder |
| Exact alarms | Fire the Adhan and the reminder on time |
| Boot completed | Restore scheduled notifications after a reboot or an update |
| Internet | Tafsir, audio, Hadith, and other online content |

Athr does **not** request background location, phone state, overlay, or storage permissions.

---

## Privacy

- Your **location is processed only on your device**, to calculate prayer times and the Qibla, and it's never sent to any server.
- The OS geocoder may be used to show your city name.
- There are no accounts, ads, analytics, crash trackers, or third-party SDKs that collect data.
- Requests to Ummah API contain only content identifiers (surah, ayah, collection). They contain **no personal data**.

📄 **Full privacy policy (Arabic / English):** https://faressallam75.github.io/athr-atzkar/privacy/

---

## Data Sources & Attribution

| Source | Used for | Terms |
|---|---|---|
| [Tanzil Project](https://tanzil.net) | Quran text (Uthmani) | Text included **verbatim, unmodified**, and the app links back to tanzil.net as the license requires |
| [Tanzil Translations](https://tanzil.net/trans/) | Ayah of the day: Tafsir Al-Muyassar (Arabic), Saheeh International (English) | Free for non-commercial use, with attribution |
| [Amiri Quran font](https://github.com/aliftype/amiri) | Quran typography | SIL Open Font License 1.1 |
| [Ummah API](https://ummahapi.com/api/docs) | Tafsir, audio, Hadith, Duas, Names, Hijri calendar, Zakat info | Public API |
| [adhan_dart](https://pub.dev/packages/adhan_dart) | Prayer times and Qibla calculation | MIT |

---

## Known Limitations

- Umm Al-Qura's **Ramadan Isha +30 min** adjustment isn't applied yet.
- The iOS background refresh isn't available yet, so on iOS the Adhan window is extended each time the app is opened.
- Online sections need a connection the first time, and are cached after that.

---

## Roadmap

- [ ] Google Play release
- [ ] Umm Al-Qura Ramadan Isha adjustment
- [ ] iOS background refresh
- [ ] Home-screen widget for the next prayer
- [ ] Offline Tafsir pack

---

## Contact

To report a bug or suggest a feature, open an [issue](https://github.com/FaresSallam75/athr-atzkar/issues).

---

## License

© 2026 Fares Sallam. All rights reserved.
Screenshots and descriptions in this repository may not be reused without permission. Third-party content keeps its own license (see [Data Sources & Attribution](#data-sources--attribution)).

---

## نبذة بالعربية

**أثر** تطبيق إسلامي شامل مبني بـ Flutter، يجمع:

- **القرآن الكريم** كامل بدون إنترنت (نص تنزيل العثماني + خط أميري قرآن)، مع تفسير ابن كثير، والتلاوة لكل آية، وآية اليوم بتفسير الميسر، والمتشابهات.
- **مواقيت الصلاة والأذان** محسوبة على الجهاز نفسه، مع ٢٢ طريقة حساب (أم القرى افتراضيًا). الأذان مجدول ٣٠ يوم على أندرويد ويتحدث تلقائيًا كل يوم، ولكل صلاة صوت تنبيه خاص بيها على أندرويد و iOS.
- **تذكير "صلِّ على النبي ﷺ"** بصوت مسجّل كل ١٥ أو ٣٠ أو ٦٠ دقيقة، وبيشتغل والتطبيق مقفول. مقفول افتراضيًا، وبيتشغل من الإعدادات.
- **القبلة** محسوبة محليًا من غير ما موقعك يخرج من الجهاز.
- **الأذكار والأدعية، والحديث، وأسماء الله الحسنى، والأسماء الإسلامية.**
- **حاسبة الزكاة** بالنصاب الصحيح و١٢ عملة.
- **التقويم الهجري** والمناسبات الإسلامية.
- عربي وإنجليزي، ووضع فاتح وداكن.

**الخصوصية:** مفيش حسابات، ولا إعلانات، ولا تتبع. الموقع بيتعالج على جهازك بس. [سياسة الخصوصية](https://faressallam75.github.io/athr-atzkar/privacy/)

<div align="center">

Made with ❤️ by **Fares Sallam**

</div>
