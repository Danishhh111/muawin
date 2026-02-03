# Muawin Project

A comprehensive application platform with user app, admin panel, backend, and AI services.

## Project Structure

```
muawin/
├── user-app/          # User-facing frontend application
├── admin-panel/       # Administrative dashboard
├── backend/           # API and backend services
├── ai-services/       # AI/ML services
└── .gitignore        # Git ignore rules
```

## Setup Instructions

### Prerequisites
- Node.js (for frontend/backend)
- Python 3.8+ (for AI services)
- MongoDB Atlas account
- Git

### Environment Setup

1. **MongoDB Atlas Connection**
   - Update `.env` files with MongoDB connection string
   - Connection string format: `mongodb+srv://[username]:[password]@[cluster].mongodb.net/[dbname]`

2. **Frontend Setup** (user-app & admin-panel)
   ```bash
   cd [app-directory]
   npm install
   npm start
   ```

3. **Backend Setup**
   ```bash
   cd backend
   npm install
   npm start
   ```

4. **AI Services Setup**
   ```bash
   cd ai-services
   pip install -r requirements.txt
   python app.py
   ```

## MongoDB Atlas

- **Cluster**: Configured on MongoDB Atlas (M0 Free Tier)
- **Database User**: Credentials stored in `.env`
- **Network Access**: Configured for development (0.0.0.0/0)

## Git Repository

Initialize and manage the repository:
```bash
git add .
git commit -m "Initial commit: Project structure setup"
git push origin main
```

---

Created: February 3, 2026
