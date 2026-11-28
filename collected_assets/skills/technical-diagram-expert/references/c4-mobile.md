# Mobile & Flutter C4 Mermaid Templates

Ready-to-use C4 templates for documenting mobile applications (e.g., Flutter) and their backend, push notification, payment, and deployment infrastructure. Replace placeholders with actual repository components.

## Level 1 — Mobile System Context

```mermaid
C4Context
  title System Context Diagram — [Application Name]

  Person(endUser, "End User", "iOS / Android device owner")
  Person(admin, "Administrator", "Manages content via web panel")

  System(mobileApp, "[Application Name]", "iOS & Android application")
  System(webAdmin, "Admin Panel", "Web interface")

  System_Ext(paymentGW, "Payment Gateway", "Stripe / Iyzico integration")
  System_Ext(pushService, "Push Notification", "FCM / APNs")
  System_Ext(analytics, "Analytics", "Analytics provider")
  System_Ext(emailService, "Email Service", "Transactional email provider")

  Rel(endUser, mobileApp, "Uses", "iOS / Android")
  Rel(admin, webAdmin, "Manages", "HTTPS")
  Rel(mobileApp, paymentGW, "Initiates payment", "HTTPS / REST")
  Rel(mobileApp, pushService, "Registers token", "HTTPS")
  Rel(mobileApp, analytics, "Sends events", "HTTPS")
  Rel(webAdmin, emailService, "Transactional email", "HTTPS")
```

## Level 2 — Mobile + Backend Container Diagram

```mermaid
C4Container
  title Container Diagram — [Application Name]

  Person(endUser, "End User")
  Person(admin, "Administrator")

  Container_Boundary(mobile, "Mobile Application") {
    Container(flutterApp, "Mobile App", "Flutter / Dart", "UI, state management, offline cache")
    ContainerDb(localDb, "Local Storage", "SQLite / Hive", "Offline data, preferences")
  }

  Container_Boundary(backend, "Backend Services") {
    Container(apiGateway, "API Gateway", "Nginx / Gateway", "Rate limiting, auth proxy, TLS")
    Container(appServer, "Application Server", "Node.js / Python / Go", "Business logic, REST/GraphQL API")
    Container(notifService, "Notification Service", "Worker / Service", "FCM/APNs integration, scheduling")
    ContainerDb(mainDb, "Primary Database", "PostgreSQL", "Users, content, transactions")
    ContainerDb(cacheDb, "Cache", "Redis", "Sessions, hot data")
  }

  Container_Boundary(admin_panel, "Administration") {
    Container(webApp, "Web Panel", "Web App", "Content and user management")
  }

  Rel(endUser, flutterApp, "Interacts with")
  Rel(flutterApp, localDb, "Reads / writes", "Local API")
  Rel(flutterApp, apiGateway, "API calls", "HTTPS / REST")
  Rel(apiGateway, appServer, "Routes to", "HTTP")
  Rel(appServer, mainDb, "Reads / writes", "SQL")
  Rel(appServer, cacheDb, "Cache operations", "Redis protocol")
  Rel(appServer, notifService, "Triggers notification", "Internal HTTP")
  Rel(admin, webApp, "Uses", "HTTPS")
  Rel(webApp, apiGateway, "API calls", "HTTPS / REST")

  System_Ext(pushService, "FCM / APNs")
  Rel(notifService, pushService, "Sends push", "HTTPS")
```

## Level 3 — Flutter Feature Component Diagram

Draw Level 3 only for genuinely complex internal modules:

```mermaid
C4Component
  title Component Diagram — Flutter App (Auth Feature)

  Container_Boundary(flutterApp, "Flutter App") {
    Container_Boundary(authFeature, "Auth Feature") {
      Component(loginScreen, "LoginScreen", "Widget", "Sign-in UI")
      Component(authState, "AuthState", "Bloc / Notifier", "Auth state management")
      Component(loginUseCase, "LoginUseCase", "Use Case", "Sign-in validation & orchestration")
      Component(authRepo, "AuthRepository", "Repository Impl", "Coordinates remote and local sources")
    }

    Container_Boundary(core, "Core") {
      Component(apiClient, "ApiClient", "HTTP Client", "Requests, interceptors")
      Component(secureStorage, "SecureStorage", "FlutterSecureStorage", "Encrypted token storage")
    }
  }

  Container_Ext(apiGateway, "API Gateway", "Backend")

  Rel(loginScreen, authState, "Dispatches events / observes state")
  Rel(authState, loginUseCase, "Calls")
  Rel(loginUseCase, authRepo, "Calls")
  Rel(authRepo, apiClient, "HTTP request")
  Rel(authRepo, secureStorage, "Reads / writes token")
  Rel(apiClient, apiGateway, "HTTPS / REST")
```

## Level 4 — Production Deployment Diagram

```mermaid
C4Deployment
  title Deployment Diagram — Production

  Deployment_Node(userDevice, "User Device", "Supported iOS / Android versions") {
    Container(flutterApp, "Mobile App", "Flutter / Dart", "Installed from App Store / Play Store")
  }

  Deployment_Node(cloud, "Cloud Infrastructure", "AWS / GCP") {
    Deployment_Node(cdn, "CDN", "CloudFront / Cloud CDN") {
      Container(staticAssets, "Static Assets", "Object Storage + CDN", "Images, fonts")
    }

    Deployment_Node(appCluster, "Application Cluster", "Managed Containers / K8s") {
      Container(apiGateway, "API Gateway", "Reverse Proxy", "Load balancing, TLS")
      Container(appServer, "App Server", "Container", "Horizontally scalable")
      Container(notifWorker, "Notification Worker", "Container", "Async queue processor")
    }

    Deployment_Node(dataLayer, "Data Layer") {
      ContainerDb(postgres, "PostgreSQL", "Managed SQL", "Primary + Read Replica")
      ContainerDb(redis, "Redis", "Managed Cache", "Session & rate-limit cache")
    }
  }

  Deployment_Node(thirdParty, "Third-Party Services") {
    Container(fcm, "FCM / APNs", "Push Delivery")
    Container(payment, "Payment Provider", "Stripe / Iyzico")
  }

  Rel(flutterApp, apiGateway, "HTTPS / REST")
  Rel(flutterApp, staticAssets, "CDN assets")
  Rel(apiGateway, appServer, "HTTP internal")
  Rel(appServer, postgres, "SQL")
  Rel(appServer, redis, "Cache")
  Rel(notifWorker, fcm, "Push HTTPS")
  Rel(appServer, payment, "Payment API")
```

## Recommended File Organisation

```text
docs/
└── architecture/
    ├── c4-context.md            # Level 1 — all stakeholders
    ├── c4-containers.md         # Level 2 — technical team
    ├── c4-components-auth.md    # Level 3 — complex modules only
    └── c4-deployment.md         # Level 4 — DevOps / infra
```
