
# 🎓 AI Syllabus Analyzer

## 📌 About The Project

AI Syllabus Analyzer is an AI-powered web application designed to help students analyze their syllabus and organize their studies more effectively.

The application uses Artificial Intelligence to support syllabus analysis and provides features such as study planning, quizzes, notifications, and study reminders.

The main goal of this project is to make learning more organized, efficient, and manageable for students.

## ✨ Features

- **AI-Powered Syllabus Analysis:** Analyze academic syllabus using AI.
- **User Authentication:** User registration and login functionality.
- **Study Plan Generation:** Organize studies with structured study plans.
- **Quiz Management:** Support for quiz-related functionality.
- **Notifications:** Keep users updated through notifications.
- **Study Reminders:** Automated reminders to maintain study consistency.
- **Document Processing:** Support for PDF and Word document processing.

## 🛠️ Technologies Used

### Frontend
- React.js
- Vite
- Tailwind CSS
- Axios
- React Router
- Recharts
- Firebase

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Google Gemini AI API
- Firebase Admin

### Other Libraries
- Multer
- PDF Parse
- Mammoth
- Node Cron

## 📂 Project Structure

```text
AI-Syllabus-Analyzer/
│
├── Client/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
├── Server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the Project

```bash
cd AI-Syllabus-Analyzer
```

### 3. Setup Frontend

```bash
cd Client
npm install
npm run dev
```

Frontend will run on:

http://localhost:5173

### 4. Setup Backend

Open another terminal:

```bash
cd Server
npm install
npm run dev
```

Backend will run on the configured server port (default: 5000).

## 🔑 Environment Configuration

Create a `.env` file inside the Server folder.

Configure the required environment variables for:

- MongoDB connection
- Google Gemini API
- Firebase configuration
- Client URL
- Server PORT

Use the exact variable names required by the project source code.

**Note:** Never upload API keys, passwords, or private credentials to GitHub.

## 🎯 Project Objective

The objective of AI Syllabus Analyzer is to simplify academic planning by combining Artificial Intelligence with study management tools.

It aims to help students manage their syllabus, create study plans, practice quizzes, and stay consistent with their learning goals.

## 👩‍💻 Author

**Sneha Singh**

MCA Student

KIET Group of Institutions, Ghaziabad
