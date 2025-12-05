# Deployment & Installation
TODO

## Setup Instructions
### Dependencies:

> **For local development only**

#### Install Rust

https://www.rust-lang.org/tools/install

#### Install Node.js

https://nodejs.org/en/download

### Run Database
From project root:
```bash
docker compose up
```
> [!IMPORTANT]
> You may need to run this command with elevated privileges.

### Run Back-end
From project root:
```bash
cd backend
```

Setup environment variables:
```bash
cp example.env .env
```

Run web server:
```bash
cargo run --release
```

### Run Front-end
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

TODO

