# Simple Node.js Application

A basic Node.js application built with Express for learning DevOps concepts.

## Features

- Simple Express.js server
- Basic REST API endpoints
- Health check endpoint
- Docker support

## Prerequisites

- Node.js (v18 or higher)
- npm

## Installation

```bash
npm install
```

## Running Locally

```bash
npm start
```

The application will start on `http://localhost:3000`

## API Endpoints

- `GET /` - Welcome message
- `GET /api/health` - Health check endpoint
- `GET /api/info` - Application information

## Environment Variables

- `PORT` - Port number (default: 3000)
- `NODE_ENV` - Environment (default: development)

## Project Structure

```
.
├── app.js              # Main application file
├── package.json        # Dependencies and scripts
├── Dockerfile          # Docker configuration
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## Learning Resources

This project is ideal for practicing DevOps concepts such as:
- CI/CD pipelines with GitHub Actions
- Application health checks
- Environment configuration
- Logging and monitoring basics
