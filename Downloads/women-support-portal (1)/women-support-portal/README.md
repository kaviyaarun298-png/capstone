# Women Support and Awareness Portal (MERN)

Beginner-friendly full-stack portal for viewing women's rights, government schemes, helplines and support organizations. Visitors can browse/search/filter without signing in. Admin can log in and manage resources.

## Setup

### 1. Requirements
Install Node.js (LTS) and MongoDB locally, or create a MongoDB Atlas database.

### 2. Backend
```bash
cd server
npm install
cp .env.example .env
```
Update `MONGO_URI` and replace `JWT_SECRET`, `ADMIN_PASSWORD` with private values. Then:
```bash
npm run create-admin
npm run seed
npm run dev
```
API runs at `http://localhost:5000`.

### 3. Frontend
Open a second terminal:
```bash
cd client
npm install
cp .env.example .env
npm run dev
```
Open the Vite URL shown (usually `http://localhost:5173`).

Admin login uses the email/password configured in `server/.env`.

## API endpoints
| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/login` | Public login |
| GET | `/api/resources` | Public (supports `?search=` and `?category=`) |
| GET | `/api/resources/:id` | Public |
| POST | `/api/resources` | Admin JWT |
| PUT | `/api/resources/:id` | Admin JWT |
| DELETE | `/api/resources/:id` | Admin JWT |

For protected calls add header `Authorization: Bearer <token>`.

## AI-assisted development (sample disclosure)
1. Prompt: "Create a beginner-friendly Mongoose Resource schema with required title, category enum, description minimum 20 characters, optional URL and date default." Checked schema rules against the requirement document.
2. Prompt: "Build Express CRUD routes and JWT admin middleware for resources." Tested public and protected routes with Postman; verify 401 when token is absent.
3. Prompt: "Create React pages for listing, searching, filtering, details and admin CRUD." Manually reviewed forms, routes, and fetch requests; test in browser.

## Sample resources / safety
Seed script includes eight starter entries (two per category). Information is for demonstration and should be checked against current official sources before publication. Helpline availability may vary by state. For immediate emergency in India, call 112.

## Security notes
- Never commit `.env` files or real admin credentials.
- For production, configure exact CORS origins, HTTPS, rate limiting, secure token storage, and validation.
- This is a learning project; do not treat the portal as a substitute for professional or emergency assistance.
