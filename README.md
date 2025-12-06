# MediConnect - Healthcare Platform

## 🏥 About
MediConnect is a comprehensive MERN-stack healthcare platform that enables online doctor consultations, appointment booking, and prescription order management with an integrated pharmacy system.

## ✨ Features
- 👥 Multi-role authentication (Patient, Doctor, Pharmacist, Admin)
- 📅 Online appointment booking with doctor availability
- 💊 Prescription upload and pharmacy order management
- 🩺 Doctor details capture (online/offline consultations)
- 📋 Real-time prescription review by pharmacists
- 🔔 Notification system
- 💬 Chat functionality

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/burgulasaigeethika-creator/mediconnect_prescription.git
   cd mediconnect_prescription
   ```

2. **Backend Setup**
   ```bash
   cd backend
   npm install
   ```

3. **Create backend/.env file**
   ```env
   # Server
   NODE_ENV=development
   PORT=5000
   FRONTEND_URL=http://localhost:3000

   # Database
   MONGO_URI=your_mongodb_connection_string

   # JWT
   JWT_SECRET=your_jwt_secret_key_here
   JWT_EXPIRE=30d

   # Email (Optional - for forgot password)
   EMAIL_SERVICE=gmail
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASSWORD=your_app_password

   # AWS S3 (Optional - for cloud storage)
   AWS_ACCESS_KEY_ID=
   AWS_SECRET_ACCESS_KEY=
   AWS_REGION=
   AWS_S3_BUCKET_NAME=

   # Features
   ENABLE_EMAIL=false
   ENABLE_PAYMENT=false
   ```

4. **Frontend Setup**
   ```bash
   cd ../frontend
   npm install
   ```

5. **Run the Application**

   **Terminal 1 - Backend:**
   ```bash
   cd backend
   npm start
   ```

   **Terminal 2 - Frontend:**
   ```bash
   cd frontend
   npm run dev
   ```

6. **Access the Application**
   - Frontend: http://localhost:3000
   - Backend: http://localhost:5000

## 📁 Project Structure
```
mediconnect_prescription/
├── backend/
│   ├── config/           # Configuration files
│   ├── controllers/      # Route controllers
│   ├── middleware/       # Custom middleware
│   ├── models/          # MongoDB models
│   ├── routes/          # API routes
│   ├── services/        # Business logic
│   ├── utils/           # Utility functions
│   └── server.js        # Entry point
├── frontend/
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── pages/       # Page components
│   │   ├── services/    # API services
│   │   ├── context/     # React context
│   │   └── config/      # Configuration
│   └── vite.config.js   # Vite configuration
└── README.md
```

## 👥 Default Users

After setting up, you can create users through the registration flow or use seeded data if available.

**Roles:**
- Patient: Upload prescriptions, book appointments
- Pharmacist: Review prescriptions, manage orders
- Doctor: Manage appointments, view patients
- Admin: System administration

## 🔧 Configuration Notes

### MongoDB Setup
- Create a free MongoDB Atlas account or use local MongoDB
- Replace `your_mongodb_connection_string` in .env with your connection string

### JWT Secret
- Generate a strong random string for JWT_SECRET
- You can use: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`

### Email Service (Optional)
- Required for forgot password functionality
- For Gmail, use an App Password (not your regular password)
- Set `ENABLE_EMAIL=true` to enable

### File Storage
- By default, files are stored locally in `backend/uploads/`
- For production, configure AWS S3 credentials

## 🆕 Recent Updates

### Prescription Flow Enhancement
- ✅ Doctor details capture (name, registration number, clinic name)
- ✅ Consultation type tracking (Online/Offline)
- ✅ Consultation date recording
- ✅ Enhanced pharmacist review interface with doctor information
- ✅ File upload proxy configuration for prescription viewing

## 🐛 Troubleshooting

### Prescription files not displaying?
Make sure the frontend dev server is restarted after initial setup to load the proxy configuration.

### MongoDB connection error?
Check your MONGO_URI in the .env file and ensure MongoDB is running.

### Port already in use?
Change the PORT in backend/.env or the port in frontend/vite.config.js

## 📝 License
This project is licensed under the MIT License.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

## 👨‍💻 Developer
Created by Sai Geethika Burgula

## 📧 Support
For support, email your-email@example.com or create an issue in the repository.