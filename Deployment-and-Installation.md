# Deployment & Installation

## Setup Instructions

> **For local development**

### Install Rust

https://www.rust-lang.org/tools/install


### Install Shuttle

https://docs.shuttle.dev/getting-started/installation

### Install Node.js

https://nodejs.org/en/download

### Run database

```bash
docker compose up
```

### Run back-end
```bash
cd backend
```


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

### Run front-end
```bash
cd frontend
```

```bash
echo 'PUBLIC_API_URL=http://localhost:8000' > .env
```

```bash
npm dev run
```

### Open application

Visit http://localhost:8000

Enter login credentials:

email: test@example.com

password: test123

## CI/CD Workflow

We use two GitHub actions to perform CI/CD. Whenever we push or merge to the main branch, the actions with trigger a deployement to Vercel and Shuttle.

