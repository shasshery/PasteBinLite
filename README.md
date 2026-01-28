# Pastebin Lite

A lightweight pastebin application that allows users to create and share text snippets with optional time-based expiry (TTL) and view-count limits.

## Project Description

Pastebin Lite is a Next.js-based application that provides a simple interface for creating, storing, and sharing text pastes. Each paste can optionally include:
- **Time-to-live (TTL)**: Automatically expires after a specified duration
- **View limit**: Becomes unavailable after being viewed a specified number of times

The application uses Vercel KV (Redis) for persistent storage and is designed to be deployed on Vercel's serverless platform.

## Features

- Create text pastes with optional constraints
- Generate shareable URLs for each paste
- View pastes through both API endpoints and web interface
- Automatic expiry based on time or view count
- Safe HTML rendering (prevents XSS attacks)
- Health check endpoint for monitoring
- Deterministic time testing support for automated tests

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Persistence**: Vercel KV (Redis)
- **Deployment**: Vercel
- **Runtime**: Node.js

## Persistence Layer

This application uses **Vercel KV** (a Redis-compatible key-value store) for data persistence. Vercel KV was chosen because:

1. **Serverless compatibility**: Works seamlessly with Vercel's serverless functions
2. **Low latency**: Globally distributed with edge caching
3. **Simple API**: Easy-to-use REST API
4. **Built-in TTL**: Native support for key expiration (perfect for our use case)
5. **No cold starts**: Unlike SQL databases, KV provides consistent performance

Each paste is stored as a JSON object with a key pattern of `paste:{id}`, and TTL is managed both at the application level and using Redis's native `EXPIRE` command for automatic cleanup.

## Running Locally

### Prerequisites

- Node.js 18+ installed
- A Vercel account (for KV storage)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd pastebin-lite
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Vercel KV**
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Navigate to Storage → Create Database → KV
   - Create a new KV database
   - Go to the `.env.local` tab and copy your credentials

4. **Configure environment variables**
   - Copy `.env.local.example` to `.env.local`
   ```bash
   cp .env.local.example .env.local
   ```
   - Add your Vercel KV credentials to `.env.local`:
   ```env
   KV_REST_API_URL=your_kv_url_here
   KV_REST_API_TOKEN=your_kv_token_here
   TEST_MODE=0
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   - Navigate to [http://localhost:3000](http://localhost:3000)
   - The application should now be running locally!

### Testing the API

You can test the API endpoints using curl or any HTTP client:

```bash
# Health check
curl http://localhost:3000/api/healthz

# Create a paste
curl -X POST http://localhost:3000/api/pastes \
  -H "Content-Type: application/json" \
  -d '{"content":"Hello World","ttl_seconds":3600,"max_views":5}'

# Fetch a paste (replace {id} with actual paste ID)
curl http://localhost:3000/api/pastes/{id}
```

## Deployment

### Deploy to Vercel

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Connect to Vercel**
   - Go to [Vercel Dashboard](https://vercel.com/new)
   - Import your Git repository
   - Vercel will auto-detect Next.js configuration

3. **Configure KV Storage**
   - In your Vercel project settings, go to Storage
   - Connect or create a KV database
   - Vercel will automatically add the environment variables

4. **Deploy**
   - Click "Deploy"
   - Your application will be live at `https://your-project.vercel.app`

## API Endpoints

### Health Check
```
GET /api/healthz
Response: { "ok": true }
```

### Create Paste
```
POST /api/pastes
Body: {
  "content": "string",
  "ttl_seconds": 60,    // optional
  "max_views": 5        // optional
}
Response: {
  "id": "abc123",
  "url": "https://your-app.vercel.app/p/abc123"
}
```

### Fetch Paste (API)
```
GET /api/pastes/:id
Response: {
  "content": "string",
  "remaining_views": 4,
  "expires_at": "2026-01-01T00:00:00.000Z"
}
```

### View Paste (HTML)
```
GET /p/:id
Returns: HTML page with paste content
```

## Important Design Decisions

### 1. **View Counting Strategy**
- Each API fetch (`GET /api/pastes/:id`) increments the view count
- HTML page views (`GET /p/:id`) do NOT increment the count
- This prevents double-counting when users access the paste through the UI

### 2. **Expiry Handling**
- TTL is enforced at both the application level AND the Redis level
- Application checks ensure pastes are unavailable immediately after expiry
- Redis EXPIRE automatically cleans up old data, preventing storage bloat

### 3. **Deterministic Time Testing**
- When `TEST_MODE=1` is set, the `x-test-now-ms` header overrides system time
- This allows automated tests to verify expiry behavior without waiting
- Only affects expiry logic; view counting remains real-time

### 4. **Error Handling**
- All unavailable states (expired, view-limited, non-existent) return HTTP 404
- Invalid inputs return HTTP 400 with descriptive error messages
- All API responses include proper `Content-Type: application/json` headers

### 5. **Security Considerations**
- User content is rendered safely (no script execution)
- No hardcoded URLs or credentials in the codebase
- All input validation performed server-side

### 6. **Serverless Optimization**
- Stateless design (no in-memory storage)
- Each request is independent
- KV storage ensures data persists across function invocations

## Testing

The application is designed to pass automated tests that verify:
- Health check functionality
- Paste creation and retrieval
- View limit enforcement
- TTL expiry (using deterministic time)
- Combined constraint handling
- Error responses

To enable test mode:
```bash
TEST_MODE=1 npm run dev
```

Then include the `x-test-now-ms` header in requests to simulate different times.

## Project Structure

```
pastebin-lite/
├── app/
│   ├── api/
│   │   ├── healthz/
│   │   │   └── route.ts          # Health check endpoint
│   │   └── pastes/
│   │       ├── route.ts           # Create paste endpoint
│   │       └── [id]/
│   │           └── route.ts       # Fetch paste endpoint
│   ├── p/
│   │   └── [id]/
│   │       ├── page.tsx           # Paste view page
│   │       └── not-found.tsx      # 404 page
│   ├── layout.tsx                 # Root layout
│   └── page.tsx                   # Home page
├── lib/
│   └── db.ts                      # Database utilities and logic
├── .env.local.example             # Environment variable template
├── .gitignore
├── next.config.js
├── package.json
├── tsconfig.json
└── README.md
```

## License

MIT

## Support

For issues or questions, please open an issue in the GitHub repository.
