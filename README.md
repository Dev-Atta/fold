# FOLD

Fold is a personalized digital newspaper that gathers news based on a reader's interests, generates concise summaries with AI, learns from reading feedback, and saves each daily edition for later use.

The project uses a React and Vite frontend with a Node.js, Express, and MongoDB backend.

## Features

- Name-based reader profiles
- Personalized topic and interest onboarding
- AI-generated interests, exclusions, and writing suggestions
- Ranked article feed
- Exploration stories from topics outside the reader's usual interests
- Short, medium, or long article summaries
- Like, dislike, and article-click feedback
- Automatic interest and publication-source learning
- Daily editor's brief
- Archived editions
- PDF export for current and archived papers
- Mock news and AI fallbacks for offline development
- Development tool for creating test archive entries

## Technology Stack

### Frontend

- React 19
- Vite
- React Router
- Axios
- ESLint
- CSS

### Backend

- Node.js
- Express 5
- MongoDB with Mongoose
- NewsAPI
- Google Gemini API
- PDFKit
- CORS
- dotenv
- Nodemon

## Project Structure

```text
morning-paper/
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── api.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
└── server/
    ├── data/
    ├── models/
    ├── routes/
    ├── services/
    ├── utils/
    ├── .env.example
    ├── index.js
    └── package.json
```

## Prerequisites

Install the following:

- Node.js 20 or newer
- npm
- MongoDB or MongoDB Atlas
- A NewsAPI API key
- A Google Gemini API key

## Installation

Clone the repository:

```powershell
git clone https://github.com/Dev-Atta/NEWS-PRODUCT.git
cd NEWS-PRODUCT
```

Install the backend dependencies:

```powershell
cd server
npm install
```

Install the frontend dependencies:

```powershell
cd ../client
npm install
```

## Environment Configuration

Create `server/.env`:

```dotenv
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/morning-paper
NEWS_API_KEY=your_newsapi_key
LLM_API_KEY=your_gemini_api_key
LLM_MODEL=gemini-3.8-flash
USE_MOCK_NEWS=false
USE_MOCK_LLM=false
NODE_ENV=development
```

For MongoDB Atlas:

```dotenv
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/morning-paper
```

Optionally create `client/.env` if the backend is not running on the default URL:

```dotenv
VITE_API_URL=http://localhost:5000/api
```

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Backend server port. `5000` is recommended. |
| `MONGO_URI` | Yes | MongoDB connection string. |
| `NEWS_API_KEY` | No | NewsAPI API key. |
| `LLM_API_KEY` | No | Google Gemini API key. |
| `LLM_MODEL` | No | Gemini model name. |
| `USE_MOCK_NEWS` | No | Set to `true` to use sample news. |
| `USE_MOCK_LLM` | No | Set to `true` to disable AI features and use local fallbacks. |
| `NODE_ENV` | No | Set to `production` in production. |
| `VITE_API_URL` | No | Frontend API base URL. |

Never commit real API keys or database credentials. Revoke and rotate any credentials that were previously committed.

## Running Locally

Start MongoDB locally or connect to MongoDB Atlas.

Start the backend:

```powershell
cd server
npm run dev
```

The backend runs at:

```text
http://localhost:5000
```

Check the health endpoint:

```text
http://localhost:5000/api/health
```

Start the frontend in another terminal:

```powershell
cd client
npm run dev
```

The frontend is normally available at:

```text
http://localhost:5173
```

## Building for Production

Build the frontend:

```powershell
cd client
npm run build
```

The production files are generated in:

```text
client/dist
```

Start the backend:

```powershell
cd server
npm start
```

Set `VITE_API_URL` before building the frontend and configure all backend environment variables on the hosting platform.

## Mock Mode

Enable sample news:

```dotenv
USE_MOCK_NEWS=true
```

Disable AI services:

```dotenv
USE_MOCK_LLM=true
```

The backend automatically falls back to mock news or local text generation if a live external request fails.

## How Personalization Works

1. The reader enters a name.
2. The reader chooses topics and optional preferences.
3. Gemini converts the preferences into an interest profile.
4. The backend retrieves articles for the reader's strongest interests.
5. Duplicate, excluded, disliked, and overrepresented stories are filtered.
6. Articles are ranked using interest weight, freshness, and publication preference.
7. A small number of exploration stories are added.
8. Likes, dislikes, and article clicks update interest and source scores.
9. The generated paper is cached and archived.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Check backend health |
| `POST` | `/api/auth/enter` | Sign in or create a reader |
| `POST` | `/api/onboarding/suggestions` | Generate onboarding suggestions |
| `POST` | `/api/onboarding` | Save a reader profile |
| `GET` | `/api/users/:id` | Retrieve a reader profile |
| `PUT` | `/api/users/:id` | Update a reader profile |
| `GET` | `/api/paper/:id` | Generate or retrieve today's paper |
| `POST` | `/api/paper/:id/refresh` | Rebuild today's paper |
| `POST` | `/api/feedback` | Save a like or dislike |
| `POST` | `/api/click` | Record an article opening |
| `GET` | `/api/archive/:userId` | List saved editions |
| `GET` | `/api/archive/:userId/:date` | Retrieve a saved edition |
| `GET` | `/api/paper/:id/pdf` | Download today's edition as PDF |
| `GET` | `/api/archive/:id/:date/pdf` | Download an archived edition as PDF |

## Development Testing

The application can create copies of today's paper for the previous three days in development mode.

The development route is:

```text
GET /api/dev/backdate/:userId
```

This route is disabled when `NODE_ENV=production`.

## Authentication

The current name-based authentication system is intended for demonstrations and prototypes. Public or production deployments should replace it with secure account authentication, such as password hashing, OAuth, magic links, passkeys, or a managed authentication provider.

## Troubleshooting

### MongoDB connection failed

Verify that:

- MongoDB is running locally
- `MONGO_URI` is valid
- MongoDB Atlas IP access rules include your IP
- Database credentials are correct

### Frontend cannot reach the backend

Verify that:

- The backend is running on port `5000`
- `VITE_API_URL` points to `http://localhost:5000/api`
- CORS is enabled
- Both terminals are running

### News articles are not live

Check:

- `NEWS_API_KEY`
- The NewsAPI account quota
- `USE_MOCK_NEWS`
- Backend logs for request errors

### Summaries or profile suggestions are unavailable

Check:

- `LLM_API_KEY`
- `LLM_MODEL`
- `USE_MOCK_LLM`
- Backend logs for Gemini API request errors

## Contributing

1. Create a feature branch.
2. Make the requested implementation or documentation changes.
3. Run frontend lint and build checks.
4. Test the relevant frontend and backend workflows.
5. Open a pull request with a clear summary and testing details.

## License

No project-wide license is currently specified. Add a license before distributing the project publicly.
