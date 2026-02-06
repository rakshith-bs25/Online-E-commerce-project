# Online E-commerce Full-Stack Application

## Overview
A full-featured e-commerce website built with **Spring Boot (backend)** and **React (frontend)**. Supports product management, user authentication, cart & orders, and secure payments.

---

## Core Features
- User Authentication (JWT)  
- Product Listing & Filtering  
- Cart and Order Management  
- Checkout & Payment Integration (Stripe)  
- Responsive Frontend (React)  
- Dockerized Backend & Frontend  
- CI/CD and AWS Deployment  

---

## Tech Stack
**Frontend:** React.js, Axios, React Router, Tailwind CSS  
**Backend:** Java 17, Spring Boot, PostgreSQL, Spring Security + JWT, Stripe SDK, Docker, Maven  
**Deployment:** AWS EC2/S3/RDS, Docker Compose, GitHub Actions  

---

## Quick Start

### Backend
```bash
cd backend
# Copy environment variables
cp .env.example .env
# Run application
mvn spring-boot:run


Frontend
cd frontend
cp .env.example .env
npm install
npm start

App will run at http://localhost:3000.

Docker (Optional)
docker-compose up --build

Runs frontend, backend, and database containers.

Project Structure
fullstack-ecommerce/
├── backend/       # Spring Boot backend
├── frontend/      # React frontend
├── docker-compose.yml
└── README.md
Deployment

Ready for deployment on AWS EC2/S3/RDS. CI/CD is configured with GitHub Actions.
