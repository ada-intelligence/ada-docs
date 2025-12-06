# API Reference

Complete reference for the Ada REST API.

## Base URL

```
http://localhost:8080
```

## Authentication

Include API key in header (when configured):

```http
Authorization: Bearer YOUR_API_KEY
```

## Endpoints

### Health Check

Check API status and version.

**Request:**
```http
GET /health
```

**Response:**
```json
{
  "status": "healthy",
  "version": "0.1.0"
}
```

### Analyze Page

Analyze a webpage for automation patterns.

**Request:**
```http
POST /api/analyze
Content-Type: application/json

{
  "url": "https://example.com",
  "html": "<html>...</html>"  // optional
}
```

**Response:**
```json
{
  "patterns": ["form_submission", "navigation"],
  "intent": "login",
  "suggestions": ["Use OAuth", "Enable 2FA"]
}
```

**Parameters:**
- `url` (required): URL to analyze
- `html` (optional): HTML content to analyze

**Response Fields:**
- `patterns`: Array of detected pattern types
- `intent`: Detected user intent (login, search, form, navigation, etc.)
- `suggestions`: Optimization suggestions

### Get Patterns

Retrieve all saved automation patterns.

**Request:**
```http
GET /api/patterns
```

**Response:**
```json
[
  {
    "id": "pattern-123",
    "domain": "example.com",
    "actions": ["click #login", "fill #username", "fill #password"]
  }
]
```

**Response Fields:**
- `id`: Unique pattern identifier
- `domain`: Domain this pattern applies to
- `actions`: Array of automation actions

### Save Pattern

Save a new automation pattern.

**Request:**
```http
POST /api/patterns
Content-Type: application/json

{
  "id": "my-pattern",
  "domain": "example.com",
  "actions": ["click .button"]
}
```

**Response:**
```
201 Created
```

### Execute Automation

Execute a saved automation pattern.

**Request:**
```http
POST /api/automate
Content-Type: application/json

{
  "pattern_id": "pattern-123",
  "params": {
    "username": "user",
    "password": "pass"
  }
}
```

**Response:**
```json
{
  "success": true,
  "result": {
    "status": "completed",
    "duration_ms": 1234
  }
}
```

**Parameters:**
- `pattern_id` (required): ID of pattern to execute
- `params` (optional): Dynamic parameters for the pattern

**Response Fields:**
- `success`: Boolean indicating success
- `result`: Execution results and metadata

## Action Types

Actions in patterns can be:

- `click <selector>` - Click an element
- `fill <selector>` - Fill an input field
- `select <selector> <value>` - Select dropdown option
- `wait <ms>` - Wait for milliseconds
- `navigate <url>` - Navigate to URL
- `scroll <x> <y>` - Scroll to position
- `hover <selector>` - Hover over element
- `press <key>` - Press keyboard key

## Pattern Types

Detected patterns include:

- `form_submission` - Form filling and submission
- `navigation` - Page navigation
- `login` - Authentication flows
- `search` - Search interactions
- `pagination` - Multi-page browsing
- `data_extraction` - Scraping patterns

## Intent Types

Detected intents include:

- `login` - User authentication
- `search` - Information retrieval
- `form` - Data entry
- `navigation` - Site browsing
- `extraction` - Data collection
- `automation` - Repetitive tasks

## Error Responses

All endpoints may return:

**400 Bad Request:**
```json
{
  "error": "Invalid request",
  "message": "Missing required field: url"
}
```

**404 Not Found:**
```json
{
  "error": "Not found",
  "message": "Pattern not found: pattern-123"
}
```

**500 Internal Server Error:**
```json
{
  "error": "Internal server error",
  "message": "Failed to execute automation"
}
```

## Rate Limiting

Currently no rate limiting is enforced. Future versions will include:
- 100 requests per minute per API key
- 1000 requests per hour per API key

## SDK Usage

### JavaScript/TypeScript

```typescript
import Ada from '@ada-intelligence/sdk';

const ada = new Ada({ apiUrl: 'http://localhost:8080' });

// All API methods
await ada.health();
await ada.analyze(url, html);
await ada.getPatterns();
await ada.savePattern(pattern);
await ada.automate(patternId, params);
```

### Python

```python
from ada import Ada

ada = Ada()

# All API methods
ada.health()
ada.analyze(url, html)
ada.get_patterns()
ada.save_pattern(pattern)
ada.automate(pattern_id, params)
```

## WebSocket Support (Future)

Real-time automation updates (planned):

```javascript
const ws = new WebSocket('ws://localhost:8080/ws');
ws.onmessage = (event) => {
  const update = JSON.parse(event.data);
  console.log('Automation update:', update);
};
```
