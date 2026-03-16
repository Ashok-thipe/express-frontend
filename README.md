# Express Frontend

This project is a simple **Node.js Express frontend application** that serves a basic web response.  
It is designed to demonstrate **CI/CD deployment using Jenkins** and **containerization with Docker**.

---

## Project Structure

```
express-frontend/
│
├── server.js
├── Dockerfile
├── Jenkinsfile
├── package.json
└── README.md
```

---

## Application

The Express application exposes one endpoint:

```
GET /
```

Response:

```
Hello and Welcome from Express frontend
```

The application runs on **port 3000**.

---

## Run Locally

Install dependencies:

```bash
npm install
```

Start the application:

```bash
node server.js
```

Access the application:

```
http://localhost:3000
```

---

## Docker

Build Docker image:

```bash
docker build -t express-frontend .
```

Run container:

```bash
docker run -p 3000:3000 express-frontend
```

---

## Jenkins Pipeline

The Jenkins pipeline performs the following steps:

1. Clone the GitHub repository
2. Install Node.js dependencies
3. Restart the Express application using **PM2**

Pipeline stages:
- Clone Repository
- Install Dependencies
- Restart Express Application

---

## Technologies Used

- Node.js
- Express
- Docker
- Jenkins
- PM2
