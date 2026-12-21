import express from 'express';
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { SSEServerTransport } from '@modelcontextprotocol/sdk/server/sse.js';
import { ListToolsRequestSchema, CallToolRequestSchema } from '@modelcontextprotocol/sdk/types.js';

const app = express();

// सर्वर इंस्टेंस तैयार करें
const server = new Server(
  {
    name: 'my-mcp-server',
    version: '1.0.0',
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// क्लाइंट के पूछने पर उपलब्ध टूल्स की सूची दें
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: 'greet',
        description: 'एक दोस्ताना स्वागत संदेश देता है',
        inputSchema: {
          type: 'object',
          properties: {
            name: { type: 'string', description: 'व्यक्ति का नाम' },
          },
          required: ['name'],
        },
      },
    ],
  };
});

// टूल कॉल होने पर उसे प्रोसेस करें
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name === 'greet') {
    const name = String(request.params.arguments?.name || 'मित्र');
    return {
      content: [
        {
          type: 'text',
          text: `नमस्ते, ${name}! MCP सर्वर सही से काम कर रहा है।`,
        },
      ],
    };
  }
  throw new Error(`Tool not found: ${request.params.name}`);
});

// SSE ट्रांसपोर्ट सेटअप (Render पर चलाने के लिए)
let transport;

app.get('/sse', async (req, res) => {
  transport = new SSEServerTransport('/messages', res);
  await server.connect(transport);
});

app.post('/messages', async (req, res) => {
  if (transport) {
    await transport.handlePostMessage(req, res);
  } else {
    res.status(400).send('No active transport connection');
  }
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`MCP Server is running on port ${PORT}`);
});
