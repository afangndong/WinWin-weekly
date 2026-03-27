# WinWin Weekly – 1.20‑Quoten Plattform

**WinWin Weekly** ist eine **Web‑App (PWA)** für Sportwetten‑Fans, die auf **maximale Gewinnwahrscheinlichkeit** setzen.  
Wir filtern aus täglich hunderten Events nur diejenigen mit einer Quote von **≤ 1,20** – die statistisch gesehen am häufigsten gewinnen.  
Das Herzstück ist ein **KI‑gestützter Filter**, der kontinuierlich optimiert wird.

Neben den Quoten bietet die Plattform ein **Abo‑Modell (7,99 €/Monat)** und verdient zusätzlich über **Affiliate‑Provisionen** (z. B. Bet365, Tipico).  
Das Admin‑Dashboard (Streamlit) gibt dir jederzeit einen Überblick über Nutzer, Klicks und Einnahmen.

---

## 🚀 Features

- ✅ **1.20‑Quote‑Filter** – nur Events mit hoher Gewinnwahrscheinlichkeit
- ✅ **Affiliate‑Tracking** – Klicks werden in Firestore gespeichert
- ✅ **PWA** – installierbar auf Smartphone & Desktop, offline‑fähig
- ✅ **Firebase Auth** – einfache Registrierung / Login
- ✅ **Echtzeit‑Quoten** (täglicher Cron‑Job über Cloud Functions)
- ✅ **Admin‑Dashboard** (Streamlit) – Quoten‑Monitor, User‑Statistiken, Affiliate‑Tracking
- ✅ **Ergebnis‑Tracking** – tägliche E‑Mail mit Trefferquote der letzten 1.20‑Wetten
- ✅ **Push‑Benachrichtigungen** bei neuen Top‑Quoten (optional)

---

## 🏗️ Technologie‑Stack

| Bereich               | Technologie                         |
|-----------------------|-------------------------------------|
| **Frontend (PWA)**    | Flutter (Web)                       |
| **Backend & Daten**   | Firebase (Auth, Firestore, Functions) |
| **Admin‑Dashboard**   | Streamlit (Python)                  |
| **Quoten‑API**        | The Odds API (kostenloser Plan)    |
| **KI‑Filter**         | XGBoost / LightGBM (zukünftig)     |
| **Lokale Entwicklung**| Firebase Emulator, Docker, Expose   |
| **Hosting**           | Firebase Hosting (oder eigene Domain) |

---

## 📁 Projektstruktur
winwin-weekly/
├── flutter_app/ # Flutter PWA (Hauptanwendung)
│ ├── lib/
│ │ ├── models/ # Quote, User
│ │ ├── services/ # Auth, Quote, Affiliate, Firestore
│ │ ├── screens/ # Login, Register, Quotes, Profil
│ │ ├── widgets/ # QuoteCard, LoadingButton
│ │ └── utils/ # Konstanten, Helper
│ ├── web/ # PWA‑Manifest, Service Worker
│ └── pubspec.yaml
├── firebase/ # Firebase‑Konfiguration & Cloud Functions
│ ├── functions/ # Cron‑Jobs, Webhooks
│ ├── firebase.json
│ └── .firebaserc
├── streamlit_dashboard/ # Admin‑Dashboard
│ ├── pages/ # Quoten‑Monitor, User‑Stats, Affiliate‑Tracking
│ ├── utils/ # Firebase‑Client
│ ├── app.py
│ └── requirements.txt
├── docker-compose.yml # Firebase Emulator + Streamlit
├── .env.example # Umgebungsvariablen (API‑Keys)
└── README.md # Diese Datei


---

## 🔧 Lokale Entwicklung (1–2 Stunden Setup)

### 1. Voraussetzungen
- **Flutter SDK** (≥3.0) mit aktiviertem Web‑Support  
- **Docker** & **Docker Compose**  
- **Node.js** (≥16) für Firebase CLI  
- **Python** (≥3.8) für Streamlit  
- **Git**

### 2. Repository klonen
```bash
git clone https://github.com/deinname/winwin-weekly.git
cd winwin-weekly

cd firebase
firebase emulators:start --project=winwin-weekly-dev

cd ../flutter_app
flutter pub get
flutter run -d chrome --web-port 3000

cd ../streamlit_dashboard
python -m venv venv
source venv/bin/activate   # (Windows: venv\Scripts\activate)
pip install -r requirements.txt
streamlit run app.py


🔐 Sicherheit & Compliance
Firestore Security Rules – nur authentifizierte User dürfen eigene Daten lesen, nur Admins dürfen Quoten schreiben.

DSGVO – Datenschutzerklärung und Impressum sind in der App verlinkt.

18+‑Hinweis – deutlicher Hinweis auf jeder Seite.

Affiliate‑Kennzeichnung – jeder Affiliate‑Link wird als „Werbung“ markiert (gesetzliche Pflicht).


🔐 Sicherheit & Compliance
Firestore Security Rules – nur authentifizierte User dürfen eigene Daten lesen, nur Admins dürfen Quoten schreiben.

DSGVO – Datenschutzerklärung und Impressum sind in der App verlinkt.

18+‑Hinweis – deutlicher Hinweis auf jeder Seite.

Affiliate‑Kennzeichnung – jeder Affiliate‑Link wird als „Werbung“ markiert (gesetzliche Pflicht).

📄 Lizenz
Dieses Projekt ist nicht quelloffen und unterliegt dem Urheberrecht des Autors.
Die Nutzung der Code‑Beispiele in eigenen Projekten ist erlaubt, jedoch nicht die vollständige Kopie der App.


🤝 Kontakt
Autor: [Dein Name]
Web: winwin-weekly.de (bald live)
Discord: [Link zu deinem Server]
E‑Mail: [deine@email.de]
