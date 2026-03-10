# Medical Multi-Agent Co-Pilot Frontend

Next.js chat interface for the Medical Multi-Agent Co-Pilot system.

## Setup

```bash
# Install dependencies
pnpm install
```

## Environment Variables

Create a `.env` file in this directory:

```env
NEXT_PUBLIC_API_URL=http://localhost:8123
NEXT_PUBLIC_ASSISTANT_ID=agent
```

## Running

```bash
pnpm dev
```

The app will be available at http://localhost:3000

## Features

- Real-time chat with LangGraph backend
- Configurable backend URL
- Medical symptom collection interface

## License

MIT
