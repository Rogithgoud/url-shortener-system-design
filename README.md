# URL Shortener System Design

## Overview

This project presents the system design of a URL shortening service similar to Bitly.
The goal is to convert long URLs into short, unique links and redirect users efficiently.

Example:

Long URL:
https://example.com/articles/system-design/interview-preparation

Short URL:
https://short.ly/abc123

---

## Functional Requirements

* Accept a long URL and generate a short URL
* Redirect short URL to original long URL
* Ensure short codes are unique

---

## Non-Functional Requirements

* Low latency redirection
* High availability
* Scalable for high read traffic

---

## High-Level Architecture

Client → Load Balancer → Application Server → Cache → Database

### Components

* **Load Balancer** distributes incoming requests
* **Application Server** handles shortening and redirection logic
* **Cache** stores frequently accessed URLs
* **Database** stores long URL and short code mapping

---

## Architecture Diagram

![Architecture Diagram](architecture-diagram.png)

## API Design

### Create Short URL

POST /shorten

Request:
{
"longUrl": "https://example.com/page"
}

Response:
{
"shortUrl": "https://short.ly/abc123"
}

---

### Redirect URL

GET /abc123

Response:
302 Redirect → Original URL

---

## Database Schema

| Field      | Description          |
| ---------- | -------------------- |
| id         | Unique identifier    |
| long_url   | Original URL         |
| short_code | Generated short code |
| created_at | Timestamp            |

---

## Short Code Generation

Short code is generated using **Base62 Encoding**.

Characters used:

* a-z
* A-Z
* 0-9

This provides 62 possible characters for compact short links.

Example:

125 → cb

---

## Cache Strategy

Frequently accessed short URLs are stored in Redis to reduce database reads and improve latency.

Flow:

1. Check cache
2. If found → redirect immediately
3. Else → fetch from database and update cache

---

## Scaling Considerations

* Read-heavy optimization using cache
* Database replication for high availability
* Sharding for very large datasets

---

## Security Considerations

* Validate URL format before storing
* Block suspicious or malformed URLs
* Prevent phishing links through domain validation

---

## Future Enhancements

* Custom aliases
* Expiry time for URLs
* Click analytics
* User authentication
