<img width="947" height="590" alt="Screenshot 2026-11-28 214250" src="https://github.com/user-attachments/assets/d8a52c6e-3d6d-4258-adf0-4da6040d7cc8" />
<img width="655" height="464" alt="Screenshot 2026-11-28 214147" src="https://github.com/user-attachments/assets/623f9daf-0442-430d-ac98-55a1be0f62bb" />
<img width="350" height="583" alt="Screenshot 2026-11-28 214111" src="https://github.com/user-attachments/assets/fa7c4d5c-aa4b-49e3-8809-b8aced2b34fc" />
# 💬 Quick Chat



> **Tagline:** Connect instantly. Chat freely.

---

## ✨ Implemented Features

- **Live Real-Time Messaging:** Instant cross-device and cross-browser message delivery powered by Firebase Firestore `onSnapshot` listeners.
- **User Accounts & Authentication:** Sign up and log in using either an **email address** or **phone number**, with profile editing and custom profile photo uploads.
- **Private 1-to-1 Chats & Phone Number Linking:** Start direct chats with registered users or add any new phone number (`+ Number`)—messages sent to that number automatically link and deliver as soon as the recipient signs up with that number.
- **Group Conversations:** Create multi-member group rooms, view participant lists, and chat together in real time[cite: 1, 2].
- **Rich Media & File Sharing:** Send inline images (with full-screen lightbox preview & download) and documents (`.pdf`, `.doc`, `.docx`, `.txt`, `.csv`, `.xlsx`, `.zip`, etc.) via file picker or drag-and-drop.
- **Protected Admin Dashboard:** Role-based Admin panel to monitor platform metrics, view registered users, promote/demote roles, activate/deactivate accounts, and moderate messages[cite: 1, 2].
- **Responsive Dark UI:** Adapts cleanly across desktop, tablet, and mobile screens[cite: 1, 2].

---

## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Custom Dark Purple/Black Theme), Vanilla JavaScript (ES Modules) |
| **Database** | Firebase Cloud Firestore (Real-time NoSQL storage) |
| **Real-Time Sync** | Firestore `onSnapshot` Live Listeners |
| **Authentication** | Firebase Authentication + App-level Role & Credential Management |
| **Media Handling** | HTML5 Canvas Image Compression & Base64 / File Data Handling |

---

## 🔐 Demo Credentials

Use these built-in test accounts (or click the **1-Click Fill / Login** buttons on the login screen):

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@quickchat.app` | `Admin@123` |
| **User** | `alok2@quickchat.app` | `User@123` |
| **User** | `liam@quickchat.app` | `User@123` |
| **User** | `alok1@quickchat.app` | `User@123` |

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Edge, Firefox, or Safari)[cite: 2].
- A local static server (such as VS Code Live Server, `npx serve`, or `python -m http.server`) if running locally outside the canvas environment.

### Running Locally
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/quick-chat.git](https://github.com/YOUR_USERNAME/quick-chat.git)
   cd quick-chat
