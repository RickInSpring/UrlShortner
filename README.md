# URL Shortener Service

A RESTful web service that shortens long URLs into compact, easy-to-share links.

---

## Features
- Generate short URLs from long URLs
- Redirect to original URLs using short links
- Configurable expiration time for shortened URLs

---

## API Endpoints

### 1. Generate Short URL
**Endpoint:** `/generate`  
**Method:** `POST`  
**Content-Type:** `application/json`

**Request Body:**
```json
{
  "url": "https://your-long-url-here.com",
  "expirationDate": "2024-12-31T23:59:59" // Optional
}
```

**Success Response:**
```json
{
  "originalUrl": "https://your-long-url-here.com",
  "shortLink": "abc123",
  "expirationDate": "2024-12-31T23:59:59"
}
```

**Error Response:**
```json
{
  "status": "404",
  "error": "There was an error processing your request. Please try again."
}
```

---

### 2. Access Original URL
**Endpoint:** `/{shortLink}`  
**Method:** `GET`  

Replace `{shortLink}` with the generated short code.  
This endpoint will **redirect to the original URL** if the short link is valid and not expired.

---

## Getting Started

### Prerequisites
- Java 17 or higher
- Maven
- Spring Boot 3.x

### Build the Project
```bash
mvn clean install
```

### Run the Application
```bash
mvn spring-boot:run
```

The application will start at: [http://localhost:8080](http://localhost:8080)

---

## Usage Examples

### 1. Creating a Short URL
```bash
curl -X POST -H "Content-Type: application/json"      -d '{"url":"https://example.com/very/long/url"}'      http://localhost:8080/generate
```

### 2. Accessing the Original URL
Visit in your browser:
```
http://localhost:8080/{shortLink}
```

Or use curl:
```bash
curl -i http://localhost:8080/{shortLink}
```

---

## Notes
- Short links are automatically generated
- Links will expire after the specified expiration date
- If no expiration date is provided, a default expiration period will be applied
