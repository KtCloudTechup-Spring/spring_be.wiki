
<img width="801" height="625" alt="스크린샷 2025-12-12 오후 12 47 11" src="https://github.com/user-attachments/assets/b9262fcc-5a03-4e71-866b-1af19dda299a" />


```mermaid
flowchart LR
    User[사용자 브라우저] -->|HTTPS| Front[Next.js Frontend]
    Front -->|REST API| Backend[Spring Boot API]
    Backend -->|JPA/JDBC| DB[(RDS - MySQL)]
    Backend --> Cache[(Redis)]
    Front --> CDN[CloudFront]
```
최종 수정

<img width="787" height="625" alt="최종인프라" src="https://github.com/user-attachments/assets/b40506ab-e644-41dd-81a5-23f587563754" />
