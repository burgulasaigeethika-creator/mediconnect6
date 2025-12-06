# MediConnect - Healthcare Appointment & Pharmacy System

A comprehensive MERN stack healthcare platform enabling online consultations, appointment management, and pharmacy services.

## 🌟 Features

### For Patients
- 👤 User registration and authentication
- 🔍 Search and book appointments with doctors
- 💊 Upload prescriptions to pharmacy
- 📧 Email notifications for appointments and prescriptions
- 🌐 Online video/phone consultations

### For Doctors
- 📅 Manage appointments (accept/reject)
- 👥 View patient list
- 📄 Upload prescriptions for online consultations
- ✉️ Send prescription documents via email
- 🕐 Set weekly schedule

### For Pharmacists
- 📋 Review prescription orders
- ✅ Approve/reject medication requests
- 📦 Manage medicine inventory

## 🛠️ Tech Stack

- **Frontend**: React, Vite, Axios
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Authentication**: JWT
- **Email**: Nodemailer (SMTP)
- **File Storage**: Local/Cloud storage

## 📋 Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- SMTP email credentials (Gmail recommended)

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/burgulasaigeethika-creator/mediconnect6.git
cd mediconnect6/mediconnect5-main
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB
MONGODB_URI=mongodb://localhost:27017/mediconnect
# OR use MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/mediconnect

# JWT Secret
JWT_SECRET=your-super-secret-jwt-key-change-this

# Email Configuration (Gmail example)
ENABLE_EMAIL=true
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-specific-password

# Email From Address
EMAIL_FROM=noreply@mediconnect.com

# Frontend URL (for email links)
FRONTEND_URL=http://localhost:3000

# Backend URL
BACKEND_URL=http://localhost:5000

# AWS S3 (Optional - for cloud storage)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_S3_BUCKET=
```

**Important for Gmail**:
- Enable 2-factor authentication
- Generate an [App Password](https://myaccount.google.com/apppasswords)
- Use the app password in `SMTP_PASS`

### 3. Frontend Setup

```bash
cd ../frontend
npm install
```

### 4. Start the Application

**Terminal 1 - Backend**:
```bash
cd backend
npm start
```
Server runs on: http://localhost:5000

**Terminal 2 - Frontend**:
```bash
cd frontend
npm run dev
```
Frontend runs on: http://localhost:3000

## 📁 Project Structure

```
mediconnect5-main/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── uploads/          # File uploads stored here
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   └── App.jsx
│   └── package.json
└── README.md
```

## 👥 Default Test Accounts

After setup, you can create accounts or use these if seeded:

**Doctor**:
- Email: doctor@test.com
- Password: doctor123

**Patient**:
- Email: patient@test.com  
- Password: patient123

**Pharmacist**:
- Email: pharmacist@test.com
- Password: pharmacist123

## 🔑 Key Features Guide

### Booking Appointments

1. **Patient**: Search doctors → Select consultation type (Video/Phone/In-Person)
2. **Doctor**: Review in "Patients" tab → Accept/Reject
3. **Email**: Patient receives confirmation email

### Prescription Upload (Online Consultations)

1. **Doctor**: Go to "Appointments" tab
2. Click "📤 Send Prescription" for video/phone consultations
3. Upload PDF/image (max 5MB)
4. **Patient**: Receives email with download link
5. **Patient**: Can use downloaded file to order from pharmacy

### Pharmacy Orders

1. **Patient**: Upload prescription in "Upload Prescription" section
2. **Pharmacist**: Review orders in dashboard
3. **Pharmacist**: Approve/reject orders

## 🐛 Troubleshooting

### MongoDB Connection Error
```bash
# Check MongoDB is running
mongod --version

# Start MongoDB service (Windows)
net start MongoDB

# Start MongoDB service (Mac/Linux)
sudo systemctl start mongod
```

### Email Not Sending
- Verify SMTP credentials in `.env`
- Check Gmail app password is correct
- Ensure `ENABLE_EMAIL=true`

### Port Already in Use
```bash
# Kill process on port 5000 (Windows)
npx kill-port 5000

# Kill process on port 3000
npx kill-port 3000
```

## 📝 Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGODB_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret key for JWT tokens |
| `SMTP_USER` | Yes | Email service username |
| `SMTP_PASS` | Yes | Email service password |
| `PORT` | No | Backend port (default: 5000) |
| `FRONTEND_URL` | No | Frontend URL for email links |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is for educational purposes.

## 👨‍💻 Author

**Sai Geethika Burgula**  
GitHub: [@burgulasaigeethika-creator](https://github.com/burgulasaigeethika-creator)

## 🙏 Acknowledgments

- Built with MERN stack
- Email service powered by Nodemailer
- UI inspired by modern healthcare platforms

---

**Need Help?** Open an issue on GitHub!