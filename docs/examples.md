# Usage Examples

This page shows end-to-end examples of using the D3vTools MCP server. Each example follows the **Discover → Inspect → Execute** flow.

---

## Example 1: Encode a string to Base64

**Step 1: Find encoding tools**

```
→ list_tools_catalog({ "category": "encode-decode" })
```

**Step 2: Inspect the Base64 Encode tool**

```
→ get_tool_details({ "category": "encode-decode", "slug": "base64-encode" })
```

**Step 3: Encode some text**

```
→ execute_tool({
    "category": "encode-decode",
    "slug": "base64-encode",
    "input": "Hello, World!"
  })
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": { "result": "SGVsbG8sIFdvcmxkIQ==" },
  "meta": { "tool": "base64-encode", "tier": "free" }
}
```

---

## Example 2: Convert Celsius to Fahrenheit

**Step 1: Find converter tools**

```
→ list_tools_catalog({ "category": "converter" })
```

**Step 2: Inspect the temperature converter**

```
→ get_tool_details({ "category": "converter", "slug": "temperature-converter" })
```

**Step 3: Convert 100°C to °F**

```
→ execute_tool({
    "category": "converter",
    "slug": "temperature-converter",
    "value": "100",
    "from": "celsius",
    "to": "fahrenheit"
  })
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": { "result": "212 °F" },
  "meta": { "tool": "temperature-converter", "tier": "free" }
}
```

---

## Example 3: Generate a UUID

**Step 1: List crypto tools**

```
→ list_tools_catalog({ "category": "crypto" })
```

**Step 2: Inspect the UUID generator**

```
→ get_tool_details({ "category": "crypto", "slug": "uuid-generator" })
```

**Step 3: Generate a UUID**

```
→ execute_tool({
    "category": "crypto",
    "slug": "uuid-generator",
    "input": ""
  })
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": { "result": "550e8400-e29b-41d4-a716-446655440000" },
  "meta": { "tool": "uuid-generator", "tier": "free" }
}
```

---

## Example 4: Generate a secure password

**Step 1: Find the password generator**

```
→ list_tools_catalog({ "category": "crypto", "slug": "password-generator" })
```

**Step 2: Generate with custom options**

```
→ execute_tool({
    "category": "crypto",
    "slug": "password-generator",
    "options": {
      "length": 24,
      "symbols": true,
      "numbers": true,
      "uppercase": true,
      "lowercase": true
    }
  })
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": { "result": "kG7#mQ2$pL9&xR4@wN6*zB1!" },
  "meta": { "tool": "password-generator", "tier": "free" }
}
```

---

## Example 5: Format a JSON string

**Step 1: Find formatter tools**

```
→ list_tools_catalog({ "category": "formatter", "slug": "json-formatter" })
```

**Step 2: Format some JSON**

```
→ execute_tool({
    "category": "formatter",
    "slug": "json-formatter",
    "input": "{\"name\":\"D3vTools\",\"type\":\"mcp\",\"features\":[\"tools\"]}"
  })
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": {
    "result": "{\n    \"name\": \"D3vTools\",\n    \"type\": \"mcp\",\n    \"features\": [\n        \"tools\"\n    ]\n}"
  },
  "meta": { "tool": "json-formatter", "tier": "free" }
}
```

---

## Example 6: Convert Unix timestamp to human-readable date

```
→ execute_tool({
    "category": "date",
    "slug": "unix-timestamp-converter",
    "value": "1736899200",
    "from": "unix",
    "to": "iso8601"
  })
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": { "result": "2026-01-14T16:00:00+00:00" },
  "meta": { "tool": "unix-timestamp-converter", "tier": "free" }
}
```

---

## Example 7: URL decode

```
→ execute_tool({
    "category": "encode-decode",
    "slug": "url-decode",
    "input": "Hello%20World%21"
  })
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": { "result": "Hello World!" },
  "meta": { "tool": "url-decode", "tier": "free" }
}
```

---

## Example 8: Handle an error (invalid tool)

```
→ get_tool_details({ "category": "encode-decode", "slug": "nonexistent-tool" })
```

**Response:**
```json
{
  "success": false,
  "message": "Tool not found for the provided category and slug."
}
```

```
→ execute_tool({ "category": "encode-decode", "slug": "base64-encode", "input": "" })
```

**Response:**
```json
{
  "success": false,
  "status": 422,
  "message": "The \"input\" field is required."
}
```
