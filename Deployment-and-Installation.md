# Deployment & Installation

## Setup Instructions
### Dependencies:

> **For local development only**

#### Install Rust

https://www.rust-lang.org/tools/install


#### Install Shuttle

https://docs.shuttle.dev/getting-started/installation

#### Install Node.js

https://nodejs.org/en/download

### Run Database
From project root:
```bash
docker compose up
```
> [!IMPORTANT]
> You may need to run this command with elevated privileges.

### Run Server
From project root:
```bash
cd backend
```

#### Add Temporary Login Credentials
```bash
echo 'TEST_USERNAME="test@example.com"
TEST_PASSWORD="test123"
ALLOWED_ORIGIN="http://localhost:5173"
DATABASE_URL="postgresql://chronicle:password@localhost/chronicle"
' > Secrets.dev.env
```

```bash
shuttle run
```

### Run Webserver
From project root:
```bash
cd frontend
```

```bash
echo 'PUBLIC_API_URL=http://localhost:8000' > .env
```

```bash
npm dev run
```

### Open Application

Visit `http://localhost:8000`

#### Enter Login Credentials:

email: `test@example.com`

password: `test123`

## CI/CD Workflow

We use two GitHub actions to perform CI/CD. Whenever we push or merge to the main branch, GitHub Actions trigger a deployment to Vercel and Shuttle.

