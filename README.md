# IMS - Inventory Management System

A full-stack inventory management application for tracking stock items, categories, and sales.

## Tech Stack

- **Frontend:** React 18, React Router, Chart.js, Axios
- **Backend:** Spring Boot 3.4 (Java 17), Spring Security, Spring Data MongoDB
- **Database:** MongoDB 5.0

## Features

- Add, update, and remove inventory items
- Organize items by category
- Record sales and track sales history per item
- Low-stock alerts based on configurable minimum stock levels
- Sales charts and dashboard overview
- Bulk price updates

## Architecture

## Running with Docker

### Prerequisites

- [Docker](https://www.docker.com/get-started) and Docker Compose installed

### Steps

1. Clone the repository
2. Navigate to the project root directory
3. Run Docker Compose to start all services:

```bash
docker-compose up -d
```

4. Access the application at http://localhost:3000

Default login: `admin` / `admin123`

### Useful commands

```bash
docker-compose ps                 # check container status
docker-compose logs -f backend    # tail backend logs
docker-compose logs -f frontend   # tail frontend logs
docker-compose down               # stop everything
docker-compose down -v            # stop and wipe the MongoDB volume
```

## Running Locally (without Docker)

### Prerequisites

- Java 17 + Maven
- Node.js 18+ and npm
- MongoDB running locally on port 27017

### Steps

1. Start MongoDB:

```bash
mongod --dbpath /path/to/your/data/dir
```

2. Run the backend:

```bash
cd backend
mvn spring-boot:run
```

3. Run the frontend (separate terminal):

```bash
cd frontend
npm install
npm start
```

4. Access the application at http://localhost:3000

## Project Structure

## Notes

- Authentication currently uses hardcoded admin credentials for demo purposes.
- API endpoints are open (no auth enforcement) in the current configuration — intended for local/dev use only, not production.

<!-- ## Contributors

- Yash Athawale
- Vishwajit Patil
- Lalit Saindaane -->