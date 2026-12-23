# LexOne Ecosystem & Android App Architecture

This document describes the overall system architecture of the LexOne platform and the internal technical design of the `LexOneAndroid` application.

---

## 1. System Overview

LexOne is a multi-platform legal technology system designed to connect clients with lawyers (Taskers) and provide legal office management tools.

The ecosystem consists of:
- **Android App (`LexOneAndroid`)**: Native Kotlin application for clients and legal professionals.
- **iOS App (`LexOneIOS`)**: Native iOS application matching mobile feature parity.
- **Web Platform (`LexOneWeb`)**: React-based web dashboard and portal.
- **Backend Service (`LexOneWeb-API` / `node_api`)**: Node.js with Express framework and MongoDB database.

---

## 2. Infrastructure & External Services

- **Hosting**: Backend currently runs on an **AWS EC2 instance** managed using **PM2**.
- **Containerization Roadmap**: Future deployment will transition backend services to **Docker containers** for improved scalability, isolation, and CI/CD orchestration.
- **Firebase**: Integrated for Google/Phone Authentication, SHA-1 device validation, and Firebase Cloud Messaging (FCM) push notifications.
- **Stripe**: Payment gateway for attorney subscriptions and marketplace service billing.
- **Socket.IO**: Real-time websocket communication for client-lawyer chat messaging.

---

## 3. LexOneAndroid Application Architecture

```
com.app.lexone
├── api/            # Retrofit interfaces (ApiClient, WebApiInterface, UploadRequestBody)
├── app/            # Application context and BaseActivity
├── eventbus/       # EventBus events for cross-component messaging
├── helper/         # Utilities (Location, Socket.IO, Connectivity, Locale, Firebase)
├── livedata/       # LiveData & ViewModel repositories
├── model/          # Data models (Response objects, WebResponseModels)
└── ui/             # Views, Activities, Fragments, Adapters
    ├── account/    # Auth, Login, Signup, Despacho Office Staff
    ├── booking/    # Bookings & Marketplace
    ├── home/       # Main navigation, Dashboard, Chat, Profile
    └── tasker/     # Tasker module (Cases, Clients, Calendar, Availability)
```

### Architectural Highlights
- **Architecture Pattern**: MVVM / Event-driven using ViewModels, LiveData, and EventBus.
- **Networking**: Retrofit 2 with OkHttp logging interceptors. Supports two API bases:
  - `API_URL`: Legacy marketplace backend (`/api/v1/`).
  - `WEB_API_URL`: Web API parity backend (`/web/api/v1/`).
- **Asynchronous Execution**: Kotlin Coroutines for async operations and background processing.
