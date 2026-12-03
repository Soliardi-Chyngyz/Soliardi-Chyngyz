<h1 align="center">Hi, I'm Chyngyz 👋</h1>
<p align="center"><b>Lead Mobile Developer (Flutter) at MDigital</b> · Bishkek, Kyrgyzstan</p>
<p align="center">I build production mobile apps for Android and iOS with Flutter, from architecture to release.</p>

---

### 🧑‍💻 About me

- **5 years** of commercial **Flutter** development, working as the **lead mobile developer** on fintech, marketplace, HR, travel and mobility apps used by millions of people in Kyrgyzstan and Kazakhstan.
- I started with native **Android** (Java, Kotlin), so I'm comfortable going down to the platform level when Flutter isn't enough.
- I like extracting reusable code into packages: on-device ML, native haptics, small utility libraries.
- I care about clean architecture, readable code, and smooth releases on both stores.

### 🛠 Tech stack

**Mobile:**
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=flat&logo=apple&logoColor=white)

**Architecture & state:** BLoC / Cubit · Provider · Flutter Hooks · GoRouter · Clean Architecture · DI

**Networking & data:** Dio · Retrofit · json_serializable · Secure Storage · SharedPreferences

**Platform features:** Biometric auth & PIN lock · Push notifications (FCM) · Camera & QR scanning · Maps & geolocation · Apple Pay / in-app payments · Image picking & compression · WebView · Deep links

**ML on device:** Google ML Kit · TensorFlow Lite (LiteRT)

**Release & quality:** Firebase · Sentry · Shorebird code push · Flavors (dev / pre-prod / prod) · Localization (l10n)

**Domain experience:**

| Domain | What I built | Projects |
|---|---|---|
| 💳 Fintech & banking | Payments and transfers, QR payments, cards, bills and taxes, secure sign-in | MBANK, MAgent, MPulse |
| 📈 Investments | Brokerage app: stocks on global exchanges, crypto trading, single sign-on with the bank | MInvest |
| 🛒 Marketplace | Seller tools: product catalog, photo upload and compression, AI-generated product images | MSeller |
| 🛴 Mobility | Scooter sharing: map with nearby scooters, QR-code unlock, pay-per-ride | JorGo |
| 🏔 Travel & booking | Ski passes and activities booking, Apple Pay, live resort info and webcams | Shymbulak, Oi-Qaragai |
| 👥 HR & workforce | Shifts, time tracking, tasks, on-device face verification for attendance | APeople |
| 💼 Gig economy | Part-time job search: jobs on a map, flexible shifts, payouts | JumisGo |

**Tools:**
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat&logo=gitlab&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat&logo=androidstudio&logoColor=white)
![Xcode](https://img.shields.io/badge/Xcode-147EFB?style=flat&logo=xcode&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)

### 🚀 Projects

I was the lead mobile developer on these apps. The code is the clients' property, so this section only lists the products.

**MBANK ecosystem** (fintech, Kyrgyzstan)

| App | What it is |
|---|---|
| **[MBANK](https://apps.apple.com/kg/app/id922922121)** | One of the largest mobile banks in Kyrgyzstan, with 7M+ installs on Google Play: payments and transfers, QR payments, one-tap MPay, cards, taxes and utilities. |
| **[MInvest](https://apps.apple.com/kg/app/id6504825066)** | Kyrgyzstan's first digital broker inside the MBANK ecosystem: stocks on NYSE and NASDAQ, crypto trading, sign-in with MBANK ID. |
| **[MSeller](https://play.google.com/store/apps/details?id=kg.mseller.app)** | App for sellers on MBANK's marketplace: product catalog and content management from a phone, including AI-generated product photos. |
| **MAgent** | App for MBANK's agent network. |
| **MPulse** | Internal app in the MBANK ecosystem. |

**Other products**

| App | What it is |
|---|---|
| **[APeople](https://play.google.com/store/apps/details?id=kg.apeople.app)** | Workforce app for employees: shift planning, time tracking, tasks and results. It includes my [on-device face verification](https://github.com/Soliardi-Chyngyz/face-verification-showcase) for attendance. |
| **[JumisGo](https://jumisgo.kz/app.html)** | Platform in Kazakhstan for finding temporary and part-time work: jobs on a map, flexible shifts, weekly payouts. |
| **Shymbulak Mountain Resort** | App for the Shymbulak ski resort near Almaty: ski passes and bookings, live slope status, webcams, snow and weather. |
| **[Oi-Qaragai Mountain Resort](https://apps.apple.com/us/app/id6446198193)** | App for the Oi-Qaragai mountain resort: real-time resort info, buying passes and activities in a few taps, Apple Pay. |
| **[JorGo](https://apps.apple.com/kz/app/jorgo/id1502396452)** | Electric scooter sharing in Kazakhstan: find a scooter on the map, unlock it with a QR code, pay per ride. |

### ⭐ Things I've built

| Feature | Details |
|---|---|
| **On-device face verification** | Face check for attendance that runs entirely on the phone: ML Kit quality gate → 5-point alignment → MobileFaceNet (TFLite) → cosine similarity. [Architecture write-up →](https://github.com/Soliardi-Chyngyz/face-verification-showcase) |
| **Pull-end haptics** | Haptic feedback that gets stronger as the user pulls past the end of a paginated list, as in Instagram. A Flutter plugin with native Kotlin and Swift code. [pull_end_haptics →](https://github.com/Soliardi-Chyngyz/pull_end_haptics) |
| **Searchable picker** | A reusable searchable bottom-sheet picker for long lists in forms. [live_search →](https://github.com/Soliardi-Chyngyz/live_search) |

### 📦 Open-source utility packages

Small Dart / Flutter packages I extracted from production code and reuse across apps:

| Package | Purpose |
|---|---|
| [comparator_manager](https://github.com/Soliardi-Chyngyz/comparator_manager) | Alphanumeric, diacritic-insensitive sorting for name-like values |
| [date_time_manager](https://github.com/Soliardi-Chyngyz/date_time_manager) | Date formatting and parsing helpers |
| [file_helper](https://github.com/Soliardi-Chyngyz/file_helper) | Size and last-modified date for local and remote files |
| [image_compressor_mixin](https://github.com/Soliardi-Chyngyz/image_compressor_mixin) | Compresses picked images to a target size before upload |
| [screen_shot_manager](https://github.com/Soliardi-Chyngyz/screen_shot_manager) | Captures a widget as a PNG screenshot by `GlobalKey` |

### 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chingiz-pro-74341421b/)

Open to interesting mobile projects. Feel free to reach out.
