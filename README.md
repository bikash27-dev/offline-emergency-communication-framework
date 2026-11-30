# Offline-First Emergency Communication & Responder Coordination Framework

An infrastructure-independent emergency reporting and responder coordination platform designed to operate reliably during disaster-induced internet and cellular network outages.

## 🚀 Key Features
* **Offline-First Incident Reporting:** Android app built with **Flutter & Dart** allowing users to log incidents with descriptions, categories, GPS coordinates, timestamps, and photographic evidence without internet access.
* **Local Persistence & Sync Pipeline:** Uses **SQLite** for local storage alongside an offline pending queue, delivery acknowledgment tracking (`Pending`, `Synced`, `Received`, `Failed`), and a **SQLite deduplication engine** to prevent duplicate entries.
* **Peer-to-Peer Device Communication:** Integrates **Google Nearby Connections** for opportunistic device-to-device transfer of incident payloads and photos when central servers are unreachable.
* **Centralized Backend & Command Dashboard:** Built with **Python & FastAPI** (RESTful JSON APIs) and a web-based dashboard to manage incident lifecycles (`Open`, `In Progress`, `Resolved`, `Closed`) independently of delivery status.
* **AI Severity Classification:** Includes an on-device/supporting NLP module trained on the **HumanAID dataset** using **TF-IDF & Logistic Regression** to automatically prioritize incident severity.
* **Location Validation:** Implements **geofencing** to verify incident coordinates against predefined operational boundaries.

## 🛠️ Tech Stack
* **Mobile Frontend:** Flutter, Dart, Android Studio
* **Local & Backend Storage:** SQLite
* **Peer-to-Peer Networking:** Google Nearby Connections API
* **Backend & APIs:** Python, FastAPI, REST API, JSON, HTTP/HTTPS
* **Machine Learning:** `scikit-learn` (TF-IDF Vectorizer, Logistic Regression)

