# BabyScan Cloud

## Project Overview

BabyScan Cloud is a SaaS web application designed for medical professionals to manage ultrasound scan bookings, patient information, and scan results. This backend provides a secure, scalable API built with Node.js, Express, and MongoDB.

## Features (MVP)

- **Patient Registration System**: Manage patient records with secure storage
- **Scan Booking System**: Schedule and manage ultrasound appointments
- **Scan Result Upload**: Securely upload and store scan results
- **Secured API Endpoints**: JWT-based authentication middleware
- **Data Validation**: Input validation and comprehensive error handling
- **CORS Configuration**: Ready for React frontend integration

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Validation**: Express-validator
- **Security**: Helmet, CORS

## Project Structure

```
BabyScan-Cloud/
├── controllers/           # Request handlers and business logic
│   ├── authController.js
│   ├── patientController.js
│   ├── bookingController.js
│   └── scanResultController.js
├── models/               # MongoDB schemas and models
│   ├── User.js
│   ├── Patient.js
│   ├── Booking.js
│   └── ScanResult.js
├── routes/               # API route definitions
│   ├── authRoutes.js
│   ├── patientRoutes.js
│   ├── bookingRoutes.js
│   └── scanResultRoutes.js
├── middleware/           # Custom middleware functions
│   ├── auth.js
│   └── errorHandler.js
├── config/               # Configuration files
│   └── database.js
├── .env.example          # Environment variables template
├── .gitignore           # Git ignore rules
├── server.js            # Application entry point
├── package.json         # Dependencies and scripts
└── README.md            # This file
```

## Setup Instructions

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (v4.4 or higher) - local installation or MongoDB Atlas account
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Bezzin/BabyScan-Cloud.git
   cd BabyScan-Cloud
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` and add your configuration:
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/babyscan
   JWT_SECRET=your_jwt_secret_key_here
   JWT_EXPIRE=7d
   NODE_ENV=development
   CLIENT_URL=http://localhost:3000
   ```

4. **Start MongoDB** (if running locally)
   ```bash
   mongod
   ```

5. **Run the application**
   ```bash
   # Development mode with auto-restart
   npm run dev
   
   # Production mode
   npm start
   ```

6. **Access the API**
   - Base URL: `http://localhost:5000/api`
   - Health check: `http://localhost:5000/api/health`

## API Endpoints Documentation

### Authentication

#### Register User
- **POST** `/api/auth/register`
- **Body**: 
  ```json
  {
    "name": "Dr. John Smith",
    "email": "john.smith@hospital.com",
    "password": "SecurePass123!",
    "role": "doctor"
  }
  ```
- **Response**: `201 Created` with JWT token

#### Login
- **POST** `/api/auth/login`
- **Body**:
  ```json
  {
    "email": "john.smith@hospital.com",
    "password": "SecurePass123!"
  }
  ```
- **Response**: `200 OK` with JWT token

### Patients (Protected)

*All patient endpoints require authentication. Include JWT token in header:*
```
Authorization: Bearer <your_jwt_token>
```

#### Create Patient
- **POST** `/api/patients`
- **Body**:
  ```json
  {
    "firstName": "Jane",
    "lastName": "Doe",
    "dateOfBirth": "1990-05-15",
    "email": "jane.doe@email.com",
    "phone": "+44 7123 456789",
    "address": {
      "street": "123 Main St",
      "city": "London",
      "postcode": "SW1A 1AA",
      "country": "UK"
    },
    "medicalHistory": "No known allergies"
  }
  ```
- **Response**: `201 Created`

#### Get All Patients
- **GET** `/api/patients`
- **Query Parameters**: `?page=1&limit=10&search=Doe`
- **Response**: `200 OK` with paginated patient list

#### Get Patient by ID
- **GET** `/api/patients/:id`
- **Response**: `200 OK` with patient details

#### Update Patient
- **PUT** `/api/patients/:id`
- **Body**: Same as create (partial updates allowed)
- **Response**: `200 OK`

#### Delete Patient
- **DELETE** `/api/patients/:id`
- **Response**: `200 OK`

### Bookings (Protected)

#### Create Booking
- **POST** `/api/bookings`
- **Body**:
  ```json
  {
    "patientId": "<patient_id>",
    "scanType": "Ultrasound - 20 Week",
    "scheduledDate": "2025-11-01T10:00:00Z",
    "duration": 45,
    "notes": "First pregnancy scan",
    "location": "Room 201"
  }
  ```
- **Response**: `201 Created`

#### Get All Bookings
- **GET** `/api/bookings`
- **Query Parameters**: `?date=2025-11-01&status=scheduled`
- **Response**: `200 OK`

#### Get Booking by ID
- **GET** `/api/bookings/:id`
- **Response**: `200 OK`

#### Update Booking
- **PUT** `/api/bookings/:id`
- **Body**: Same as create (partial updates allowed)
- **Response**: `200 OK`

#### Cancel Booking
- **DELETE** `/api/bookings/:id`
- **Response**: `200 OK`

### Scan Results (Protected)

#### Upload Scan Result
- **POST** `/api/scan-results`
- **Body**:
  ```json
  {
    "bookingId": "<booking_id>",
    "patientId": "<patient_id>",
    "scanDate": "2025-11-01T10:00:00Z",
    "findings": "Normal fetal development observed",
    "measurements": {
      "crownRumpLength": "50mm",
      "heartRate": "145bpm"
    },
    "images": ["url_to_image_1", "url_to_image_2"],
    "doctorNotes": "Everything looks healthy"
  }
  ```
- **Response**: `201 Created`

#### Get Scan Results by Patient
- **GET** `/api/scan-results/patient/:patientId`
- **Response**: `200 OK`

#### Get Scan Result by ID
- **GET** `/api/scan-results/:id`
- **Response**: `200 OK`

#### Update Scan Result
- **PUT** `/api/scan-results/:id`
- **Response**: `200 OK`

## Frontend Integration Guide

### CORS Configuration

The backend is configured to accept requests from `http://localhost:3000` (default React dev server). Update `CLIENT_URL` in `.env` for production.

### React Setup Example

```javascript
// API service (src/services/api.js)
import axios from 'axios';

const API = axios.create({
  baseURL: 'http://localhost:5000/api',
});

// Add token to requests
API.interceptors.request.use((req) => {
  const token = localStorage.getItem('token');
  if (token) {
    req.headers.Authorization = `Bearer ${token}`;
  }
  return req;
});

export default API;

// Example usage
export const getPatients = () => API.get('/patients');
export const createPatient = (data) => API.post('/patients', data);
```

## Next Steps for Development

### Phase 1: Core Enhancements
- [ ] Implement file upload for scan images (using Multer or cloud storage)
- [ ] Add email notifications for booking confirmations
- [ ] Implement password reset functionality
- [ ] Add user role-based permissions (admin, doctor, receptionist)
- [ ] Create audit logs for sensitive operations

### Phase 2: Advanced Features
- [ ] Real-time notifications using WebSockets
- [ ] Generate PDF reports for scan results
- [ ] Implement calendar view for bookings
- [ ] Add appointment reminder system
- [ ] Integration with payment gateway for billing

### Phase 3: Optimization & Scaling
- [ ] Add Redis caching layer
- [ ] Implement rate limiting
- [ ] Set up comprehensive logging (Winston)
- [ ] Add API documentation (Swagger/OpenAPI)
- [ ] Unit and integration testing (Jest, Supertest)
- [ ] CI/CD pipeline setup
- [ ] Database indexing optimization
- [ ] Load balancing configuration

### Phase 4: Security Hardening
- [ ] Two-factor authentication (2FA)
- [ ] GDPR compliance features
- [ ] Data encryption at rest
- [ ] Security audit and penetration testing
- [ ] Implement content security policy

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Support

For issues and questions, please open an issue on GitHub or contact the development team.

---

**BabyScan Cloud** - Modern healthcare management for ultrasound clinics
