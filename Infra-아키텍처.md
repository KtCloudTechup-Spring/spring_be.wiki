
<img width="801" height="625" alt="스크린샷 2025-12-09 오후 9 21 15" src="https://github.com/user-attachments/assets/8efc70f4-0991-4117-95db-6fb98c5981b2" />

```mermaid
flowchart LR
    User[사용자 브라우저] -->|HTTPS| Front[Next.js Frontend]
    Front -->|REST API| Backend[Spring Boot API]
    Backend -->|JPA/JDBC| DB[(RDS - MySQL)]
    Backend --> Cache[(Redis)]
    Front --> CDN[CloudFront]
```
