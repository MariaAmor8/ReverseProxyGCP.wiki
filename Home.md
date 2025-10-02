Welcome to the ReverseProxyGCP wiki 


```mermaid
flowchart LR
    User -->|Interactions| MobileApp
    MobileApp -->|Events & Metrics| FirebaseAnalytics
    FirebaseAnalytics --> GoogleAnalyticsDashboard
    FirebaseAnalytics --> CustomBackend
