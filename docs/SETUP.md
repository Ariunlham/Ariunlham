# Setup Guide

## Prerequisites

- Node.js 18+ and npm
- PostgreSQL 14+
- Git
- Code Editor (VS Code recommended)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/Ariunlham/Ariunlham.git
cd Ariunlham
```

### 2. Set Up Backend

```bash
cd server
npm install
```

Create `.env` file:

```
DATABASE_URL="postgresql://user:password@localhost:5432/fashion_stylist"
JWT_SECRET="your_secret_key_here"
PORT=5000
```

### 3. Set Up Frontend

```bash
cd ../client
npm install
```

Create `.env.local` file:

```
VITE_API_URL=http://localhost:5000
```

### 4. Set Up Database

```bash
cd ../server
npx prisma migrate dev
```

### 5. Run Development Servers

**Backend:**
```bash
cd server
npm run dev
```

**Frontend (new terminal):**
```bash
cd client
npm run dev
```

The app will be available at `http://localhost:5173`

## Environment Variables

### Backend (.env)

- `DATABASE_URL`: PostgreSQL connection string
- `JWT_SECRET`: Secret key for JWT tokens
- `PORT`: Server port (default: 5000)
- `OPENAI_API_KEY`: OpenAI API key (for AI Assistant)
- `CLOUDINARY_NAME`: Cloudinary account name
- `CLOUDINARY_API_KEY`: Cloudinary API key
- `CLOUDINARY_API_SECRET`: Cloudinary API secret

### Frontend (.env.local)

- `VITE_API_URL`: Backend API URL

## Database Setup

```bash
# Create database
creatdb fashion_stylist

# Run migrations
cd server
npx prisma migrate dev
```

## Troubleshooting

### PostgreSQL Connection Error

- Ensure PostgreSQL is running
- Verify `DATABASE_URL` is correct
- Check database exists

### Port Already in Use

- Backend: Change `PORT` in `.env`
- Frontend: Set `PORT=5173` or different number

### Module Not Found

- Run `npm install` in both `client` and `server` directories

## Next Steps

Once everything is running, check `docs/ROADMAP.md` for development steps.
