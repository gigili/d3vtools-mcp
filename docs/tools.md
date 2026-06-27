# D3vTools MCP — Tool Reference

## `list_tools_catalog`

Browse all available tools with optional filters. Returns categories, endpoints, rate limits, and input requirements.

### Input Schema

```json
{
  "category": "encode-decode",    // optional: filter by category slug
  "tier": "free",                 // optional: "free" or "premium"
  "slug": "base64-encode"         // optional: filter by exact slug
}
```

### Response

```json
{
  "generated_at": "2026-01-15T10:30:00+00:00",
  "count": 25,
  "tools": [
    {
      "name": "Base64 Encode",
      "slug": "base64-encode",
      "category": "encode-decode",
      "description": "Encode text to Base64 format.",
      "tier": "free",
      "type": "client",
      "input_type": "textarea",
      "keywords": ["base64", "encode", "convert"],
      "rate_limit": { "anon": 10, "free": 30, "premium": 1000 },
      "endpoint": {
        "method": "POST",
        "path": "/api/v1/tools/encode-decode/base64-encode"
      },
      "request": {
        "content_type": "application/json",
        "required": { "input": true },
        "fields": {
          "input": { "type": "string", "description": "Primary tool input value." },
          "options": { "type": "object", "description": "Optional tool-specific options." },
          "from": { "type": "string", "description": "Optional source unit for conversion-style tools." },
          "to": { "type": "string", "description": "Optional destination unit for conversion-style tools." },
          "value": { "type": "string", "description": "Optional conversion value used with from/to fields." }
        }
      }
    }
  ]
}
```

---

## `get_tool_details`

Get the full API contract for a single tool, including endpoint path, required fields, and request schema.

### Input Schema

```json
{
  "category": "encode-decode",    // required
  "slug": "base64-encode"         // required
}
```

### Response

```json
{
  "success": true,
  "tool": {
    "name": "Base64 Encode",
    "slug": "base64-encode",
    "category": "encode-decode",
    "description": "Encode text to Base64 format.",
    "tier": "free",
    "type": "client",
    "input_type": "textarea",
    "keywords": ["base64", "encode", "convert"],
    "rate_limit": { "anon": 10, "free": 30, "premium": 1000 },
    "endpoint": {
      "method": "POST",
      "path": "/api/v1/tools/encode-decode/base64-encode"
    },
    "request": {
      "content_type": "application/json",
      "required": { "input": true },
      "fields": {
        "input": { "type": "string", "description": "Primary tool input value." },
        "from": { "type": "string", "description": "Optional source unit for conversion-style tools." },
        "to": { "type": "string", "description": "Optional destination unit for conversion-style tools." },
        "value": { "type": "string", "description": "Optional conversion value used with from/to fields." }
      }
    }
  }
}
```

Returns `success: false` with a `404`-equivalent message if the tool is not found.

---

## `execute_tool`

Execute any tool with input and optional parameters. Supports three modes of operation:

### Mode 1: Direct input (most tools)
```json
{
  "category": "encode-decode",
  "slug": "base64-encode",
  "input": "Hello, World!"
}
```

### Mode 2: Conversion (unit converters, timezone, etc.)
```json
{
  "category": "converter",
  "slug": "temperature-converter",
  "value": "100",
  "from": "celsius",
  "to": "fahrenheit"
}
```

### Mode 3: Structured options (complex tools)
```json
{
  "category": "crypto",
  "slug": "password-generator",
  "options": {
    "length": 20,
    "symbols": true,
    "numbers": true
  }
}
```

### Response (success)

```json
{
  "success": true,
  "status": 200,
  "data": {
    "result": "SGVsbG8sIFdvcmxkIQ=="
  },
  "meta": {
    "tool": "base64-encode",
    "tier": "free"
  }
}
```

### Response (error)

```json
{
  "success": false,
  "status": 422,
  "message": "The \"input\" field is required."
}
```

### Response (client-side tool, no server-side service)

```json
{
  "success": true,
  "status": 200,
  "data": {
    "input": "Hello, World!",
    "result": null
  },
  "meta": {
    "tool": "base64-encode",
    "tier": "free",
    "note": "Client-side tool. Use the web UI or implement the processing in your application."
  }
}
```
