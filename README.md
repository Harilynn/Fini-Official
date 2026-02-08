# Official-website

- This is the official website of Finivesta - the finance and economics society of IGDTUW, New Delhi
- Unofficially deployed at https://official-website-finivesta.vercel.app/

## Quiz System (Frontend + Backend)

This repo now includes a secure, finance-themed quiz with randomized questions, server-side timing, and a real-time leaderboard.

### Backend setup

1. Open a terminal in the server folder and install dependencies:

```
cd server
npm install
```

2. Create a .env file (copy from server/.env.example):

```
PORT=4000
MONGO_URI=mongodb://localhost:27017/finivesta_quiz
CLIENT_ORIGIN=http://localhost:3000
QUIZ_QUESTION_COUNT=8
QUIZ_DURATION_MS=240000
```

3. Seed finance questions:

```
npm run seed
```

4. Start the backend:

```
npm run dev
```

### Frontend setup

1. In the project root, install dependencies if needed:

```
npm install
```

2. Optionally set the API base URL in a .env file at the root:

```
REACT_APP_QUIZ_API_BASE=http://localhost:4000
```

3. Start the frontend:

```
npm start
```

### API contracts

- POST /quiz/start
	- Body: { name, email?, organization? }
	- Response: { sessionId, player, questions, startedAt, expiresAt, durationMs, serverTime }

- GET /quiz/session/:sessionId
	- Response: { sessionId, questions, startedAt, expiresAt, durationMs, serverTime }

- POST /quiz/submit
	- Body: { sessionId, answers: [{ questionId, optionIndex }] }
	- Response: { sessionId, score, totalQuestions, timeTakenMs, leaderboard }

- GET /leaderboard
	- Response: { entries }

- GET /leaderboard/stream (SSE)
	- Emits: { entries }

### Security and fairness logic

- Randomization and question selection happen on the backend using cryptographic randomness.
- Correct answers are never sent to the client.
- Timer is calculated server-side using start and expiry timestamps.
- Each session can be submitted only once.
- Sessions expire after the configured duration.
- Leaderboard sorting happens only on the backend by score, then time.
