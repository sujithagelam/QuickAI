# 🤖 QuickAI – AI-Powered SaaS Platform

QuickAI is a **full-stack AI-powered SaaS platform** that provides multiple AI tools for content creation, image generation and editing, and automated resume analysis. The platform combines **Google Gemini AI, Cloudinary, Clerk, PostgreSQL, React, Node.js, and Express.js** to deliver a secure and scalable AI application.

## 🚀 Features

### ✍️ AI Content Generation

- Generate high-quality articles using Google Gemini AI
- Generate creative blog titles
- Adjustable article length
- Store generated content in the database
- View previously generated AI content

### 🎨 AI Image Generation

- Generate images from text prompts
- Multiple image styles such as:

  - Realistic
  - Anime
  - Ghibli
  - Cartoon
  - Fantasy
  - 3D
  - Portrait

- Cloudinary integration for image storage
- Option to publish generated images publicly

### 🪄 Image Editing

- Remove image backgrounds
- Remove specific objects from images
- Cloudinary-powered image processing
- Upload and process images directly from the dashboard

### 📄 AI Resume Review

- Upload a PDF resume
- Extract resume content automatically
- Analyze the resume using Google Gemini AI
- Get feedback on:

  - Strengths
  - Weaknesses
  - Technical skills
  - Projects
  - ATS compatibility
  - Missing skills
  - Formatting
  - Improvement suggestions
  - Overall resume score

### 🔐 Authentication & Authorization

- Clerk authentication
- Secure user sessions
- Premium feature protection
- User-specific AI generation history

### 💳 Premium Features

- Premium-only AI features
- Free usage limitations
- Usage tracking
- Premium access control

### 📊 Dashboard

- Responsive React dashboard
- AI generation history
- User-specific content
- Image preview
- Loading states and error handling
- Responsive UI for different screen sizes

---

## 🛠️ Tech Stack

### Frontend

- React.js
- Vite
- JavaScript
- Tailwind CSS
- Axios
- React Hot Toast
- Lucide React

### Backend

- Node.js
- Express.js
- REST APIs
- Axios
- Multer
- PDF Parse

### Database

- PostgreSQL
- Neon Database

### AI & Cloud Services

- Google Gemini AI
- Cloudinary
- ClipDrop
- Clerk

### Development Tools

- Git
- GitHub
- VS Code
- Postman

---

## 🏗️ Application Architecture

```text
                        ┌─────────────────────┐
                        │     React + Vite    │
                        │      Frontend       │
                        └──────────┬──────────┘
                                   │
                                   │ REST API
                                   ▼
                        ┌─────────────────────┐
                        │  Node.js + Express  │
                        │       Backend       │
                        └──────┬──────┬───────┘
                               │      │
                 ┌─────────────┘      └──────────────┐
                 ▼                                    ▼
        ┌─────────────────┐                  ┌─────────────────┐
        │ Google Gemini AI│                  │ PostgreSQL Neon  │
        │                 │                  │                 │
        │ Content &       │                  │ User data &     │
        │ Resume Analysis │                  │ AI history      │
        └─────────────────┘                  └─────────────────┘
                 │
                 ▼
        ┌─────────────────┐
        │   Cloudinary    │
        │                 │
        │ Image Storage & │
        │ Image Processing│
        └─────────────────┘

        ┌─────────────────┐
        │      Clerk      │
        │ Authentication  │
        └─────────────────┘
```

---

## 📂 Project Structure

```text
QuickAI/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── .env
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── configs/
│   ├── controllers/
│   │   └── aiController.js
│   ├── middlewares/
│   ├── routes/
│   ├── server.js
│   ├── package.json
│   └── .env
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sujithagelam/QuickAI.git
cd QuickAI
```

### 2. Setup Frontend

```bash
cd client
npm install
```

Create a `.env` file:

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_BASE_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Frontend will run on:

```text
http://localhost:5173
```

---

### 3. Setup Backend

Open another terminal:

```bash
cd server
npm install
```

Create a `.env` file:

```env
PORT=5000

DATABASE_URL=your_neon_database_url

GEMINI_API_KEY=your_gemini_api_key

CLIPDROP_API_KEY=your_clipdrop_api_key

CLERK_SECRET_KEY=your_clerk_secret_key

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Start the backend:

```bash
npm run server
```

or:

```bash
npm start
```

depending on your `package.json` scripts.

---

## 🔑 Required Services

You need accounts/API keys for:

- **Clerk** – Authentication
- **Google Gemini** – AI text generation and resume analysis
- **Neon** – PostgreSQL database
- **Cloudinary** – Image storage and processing
- **ClipDrop** – AI image generation

> Never commit `.env` files or expose secret API keys in GitHub.

---

## 🔄 Main Workflow

### AI Article Generation

```text
User enters prompt
       ↓
React Frontend
       ↓
Express REST API
       ↓
Google Gemini AI
       ↓
Generated Article
       ↓
PostgreSQL
       ↓
React Dashboard
```

### AI Image Generation

```text
Text Prompt
     ↓
React
     ↓
Express API
     ↓
ClipDrop
     ↓
Generated Image
     ↓
Cloudinary
     ↓
Image URL
     ↓
PostgreSQL
     ↓
Dashboard
```

### Resume Analysis

```text
PDF Upload
    ↓
Multer
    ↓
PDF Text Extraction
    ↓
Google Gemini AI
    ↓
Detailed Resume Analysis
    ↓
PostgreSQL
    ↓
React Dashboard
```

---

## 🔒 Security

- Clerk-based authentication
- Protected backend routes
- Premium feature authorization
- Environment variables for API credentials
- Server-side API key management
- User-specific database records
- Secure REST API communication

---

## 🌟 Future Improvements

- Add Stripe subscription management
- Add AI chat assistant
- Add resume PDF report download
- Add more AI image editing tools
- Add usage analytics
- Add admin analytics dashboard
- Add social sharing for public AI creations
- Add more AI models
- Improve resume ATS scoring

---

## 📸 Screenshots

Add screenshots of your application here.

```text
screenshots/
├── dashboard.png
├── article-generator.png
├── image-generator.png
├── image-editor.png
└── resume-review.png
```

Example:

```markdown
![Dashboard](screenshots/dashboard.png)
![Home](screenshots/home.png)
![image](screenshots/image.png)
![remove](screenshots/remove.png)
![resume](screenshots/resume.png)
![title](screenshots/title.png)
```

---

## 🌐 Live Demo

**Frontend:**
[Add your Vercel URL here.](https://quick-ai-kappa-black.vercel.app/)

**Backend API:**
[Add your Render URL here.](https://quickai-backend-n363.onrender.com)

---

## 👨‍💻 Author

**Sujitha Gelam**

Built as a full-stack AI SaaS project to demonstrate modern web development, AI integration, authentication, database management, cloud services, and REST API development.

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.
