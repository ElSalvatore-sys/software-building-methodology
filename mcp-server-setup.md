# Claude Code MCP Server Setup Guide

## Overview

Claude Code uses Model Context Protocol (MCP) servers to connect AI agents to external tools, data sources, and services via standardized JSON-RPC over STDIO or remote transports.

## Creating Custom MCP Servers

### Project Setup

```bash
mkdir my-mcp-server && cd my-mcp-server && npm init -y
npm install @modelcontextprotocol/sdk
npm install -D typescript @types/node
```

### TypeScript Server Implementation

```typescript
import { Server } from '@modelcontextprotocol/sdk';

const server = new Server({
  name: 'custom-weather',
  version: '1.0.0',
});

// Define available tools
server.setRequestHandler('tools/list', async () => [{
  name: 'getWeather',
  description: 'Fetch current weather for a city',
  inputSchema: {
    type: 'object',
    properties: {
      city: { type: 'string', description: 'City name' }
    },
    required: ['city']
  },
}]);

// Implement tool handler
server.setRequestHandler('tools/call_getWeather', async (params) => {
  const { city } = params;
  // Fetch weather logic here
  return { temperature: 22, condition: 'sunny', city };
});

server.start();
```

### Tool Definitions Best Practices

1. **Atomic Tools**: Single responsibility per tool
2. **Versioned**: Include version in tool metadata
3. **Documented**: Clear descriptions with examples
4. **Typed Schemas**: JSON Schema for input/output validation

```typescript
{
  name: 'createUser',
  description: 'Create a new user account',
  inputSchema: {
    type: 'object',
    properties: {
      email: { type: 'string', format: 'email' },
      name: { type: 'string', minLength: 1 },
      role: { type: 'string', enum: ['user', 'admin'] }
    },
    required: ['email', 'name']
  },
  outputSchema: {
    type: 'object',
    properties: {
      id: { type: 'string' },
      created: { type: 'boolean' }
    }
  }
}
```

## Security Considerations

### Environment Variables

```bash
# Store secrets in environment, never hardcode
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_xxx
DATABASE_URL=postgres://...
API_KEY=sk_xxx
```

### Managed Configuration

```json
// managed-mcp.json - Organization control
{
  "allowedMcpServers": [
    { "serverName": "github" },
    { "serverCommand": ["npx", "@modelcontextprotocol/server-filesystem"] }
  ],
  "deniedMcpServers": [
    { "serverName": "untrusted-server" }
  ]
}
```

### Security Checklist

- [ ] Run servers as non-root user
- [ ] Validate all inputs with schemas
- [ ] Rate-limit API calls
- [ ] Audit log all tool invocations
- [ ] Use HTTPS for remote servers
- [ ] Rotate API keys regularly

## Claude Code Integration

### Adding MCP Servers

```bash
# Add server via CLI
claude mcp add my-server --dt stdio --command node --args dist/index.js

# Import from Claude Desktop
claude mcp add-from-claude-desktop

# List configured servers
claude mcp list

# Inspect server config
claude mcp get my-server
```

### Configuration File

```json
// ~/.config/claude-code/claude_desktop_config.json
{
  "mcpServers": {
    "weather": {
      "command": "node",
      "args": ["./dist/weather-server.js"],
      "env": {
        "WEATHER_API_KEY": "${WEATHER_API_KEY}"
      }
    },
    "database": {
      "command": "npx",
      "args": ["@supabase/mcp-server"],
      "env": {
        "SUPABASE_URL": "${SUPABASE_URL}",
        "SUPABASE_KEY": "${SUPABASE_KEY}"
      }
    }
  }
}
```

## Testing MCP Tools

### CLI Verification

```bash
# List all servers
claude mcp list

# Test specific server
claude mcp get weather

# Live test via prompt
# "Use weather tool for Berlin"
```

### Unit Testing

```typescript
import { describe, it, expect, vi } from 'vitest';
import { createServer } from './server';

describe('Weather MCP Server', () => {
  it('lists available tools', async () => {
    const server = createServer();
    const tools = await server.handleRequest('tools/list', {});

    expect(tools).toContainEqual(
      expect.objectContaining({ name: 'getWeather' })
    );
  });

  it('fetches weather data', async () => {
    const server = createServer();
    const result = await server.handleRequest('tools/call_getWeather', {
      city: 'Berlin'
    });

    expect(result).toHaveProperty('temperature');
    expect(result).toHaveProperty('condition');
  });
});
```

## Common Patterns

### Database MCP Server

```typescript
server.setRequestHandler('tools/call_query', async ({ sql, params }) => {
  // Validate SQL (prevent injection)
  if (!isSelectQuery(sql)) {
    throw new Error('Only SELECT queries allowed');
  }

  const result = await db.query(sql, params);
  return { rows: result.rows, count: result.rowCount };
});
```

### API Wrapper MCP Server

```typescript
server.setRequestHandler('tools/call_apiRequest', async ({ endpoint, method, body }) => {
  const response = await fetch(`${API_BASE}${endpoint}`, {
    method,
    headers: {
      'Authorization': `Bearer ${process.env.API_KEY}`,
      'Content-Type': 'application/json'
    },
    body: body ? JSON.stringify(body) : undefined
  });

  return response.json();
});
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Server not responding | Restart Claude Code after config changes |
| Permission denied | Check file permissions and env vars |
| Tool not found | Verify tool name matches handler |
| Timeout errors | Increase timeout or optimize tool logic |

## Resources

- [MCP Official Docs](https://modelcontextprotocol.io/docs)
- [Claude Code MCP Guide](https://code.claude.com/docs/en/mcp)
- [@modelcontextprotocol/sdk](https://www.npmjs.com/package/@modelcontextprotocol/sdk)
