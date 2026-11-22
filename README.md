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
docker-compose ps
```

2. View logs for specific services:
```bash
mongod --dbpath /path/to/your/data/dir
```

2. Run the backend:

```bash
cd backend
mvn spring-boot:run
```

3. Run the frontend:
```bash
cd frontend
npm install
npm start
```

4. Access the application at http://localhost:3000
=======
# Inventory-Management-System
>>>>>>> 264068c0bc7ee0f68bdda8a9ff1d0feb6a241ed6
