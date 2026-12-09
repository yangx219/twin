# Digital Twin — AWS deployment architecture

Target architecture from the Week 2 course diagram.

```mermaid
flowchart TD
    Browser["Browser / chat interface"]
    CDN["Amazon CloudFront<br/>Static site distribution"]
    Site["Amazon S3<br/>Frontend assets"]
    Gateway["Amazon API Gateway<br/>API routes"]
    Backend["AWS Lambda<br/>Application logic"]
    Model["Amazon Bedrock<br/>Model inference"]
    Memory["Amazon S3<br/>Conversation history"]

    Browser -->|Loads the site| CDN
    CDN -->|Fetches static assets| Site
    Browser <-->|Chat requests and responses| Gateway
    Gateway <--> Backend
    Backend <-->|Model inference| Model
    Backend <-->|Reads and writes history| Memory

    classDef browser fill:#f1f5f9,stroke:#64748b,color:#0f172a,stroke-width:2px
    classDef frontend fill:#fef3c7,stroke:#b45309,color:#451a03,stroke-width:2px
    classDef backend fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e,stroke-width:2px
    classDef inference fill:#f3e8ff,stroke:#7e22ce,color:#3b0764,stroke-width:2px
    class Browser browser
    class CDN,Site frontend
    class Gateway,Backend,Memory backend
    class Model inference
```

The browser loads the static frontend through CloudFront and sends chat requests to API Gateway. Lambda handles the requests, calls Bedrock for model responses, and reads or writes conversation history in S3.
