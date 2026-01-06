# Netflix Subscription Management System

## Project Overview
This project is a scalable full-stack web application built on the MERN Stack (MongoDB, Express, React, Node.js). It attempts to replicate key features of the Netflix subscription flow.

## Architecture

### Frontend (React.js)
- Built with **Vite**.
- Features a **"Dark Mode"** aesthetic consistent with Netflix branding.
- Utilizes dynamic rendering for plan cards and conditional rendering for forms.

### Backend (Node.js & Express)
- Operates a **RESTful API**.
- Handles endpoints like `POST /subscribe`.
- Validates user inputs and calculates subscription expiry.

### Database (MongoDB)
- Uses a rigid **Mongoose schema**.
- Stores subscriber details ensuring data integrity (planName, price, videoQuality, expiryDate).
