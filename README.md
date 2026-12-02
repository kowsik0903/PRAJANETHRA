# 📰 PRAJANETHRA – Digital News Portal

**PRAJANETHRA (ప్రజా నేత్ర)** is a dynamic digital news portal developed to deliver the latest news and updates through a user-friendly and responsive web platform.

The platform provides readers with access to the latest news, breaking news, video news, and category-based articles. It also includes a dedicated admin dashboard that allows administrators to manage news articles, videos, images, and user messages.

**Tagline: TRUTH • IMPARTIALITY • FOR THE PEOPLE**

---

## 🌐 Live Demo

🔗 **Website:** https://prajanethra.onrender.com/

📂 **GitHub Repository:** https://github.com/kowsik0903/PRAJANETHRA

---

## ✨ Key Features

### 🏠 User Interface
- Responsive and user-friendly homepage.
- Latest news section.
- Breaking news updates.
- Featured news slider.
- Category-based news browsing.
- Video news section.
- Pagination for news articles.

### 📰 News Management
- View complete news articles.
- Category-based article organization.
- Related news recommendations.
- News sharing functionality.
- Article view tracking.
- Featured and breaking news support.

### 🎥 Video News
- Dedicated video news section.
- YouTube video integration.
- Video upload support.
- Separate video news detail pages.
- Video descriptions and content.
- Video category management.

### 🔐 Admin Dashboard
- Secure admin login.
- Admin dashboard with statistics.
- Add, edit, and delete news articles.
- Manage published and draft articles.
- Manage video news.
- Upload and manage images.
- Manage news categories.
- View and manage user messages.

### ☁️ Media Management
- Cloudinary integration for image storage.
- Image upload functionality using Multer.
- Optimized media delivery through Cloudinary.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime environment |
| Express.js | Web application framework |
| EJS | Dynamic server-side rendering |
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Bootstrap | Responsive UI components |
| MySQL / TiDB Cloud | Database management |
| mysql2 | Database connectivity |
| Express Session | Session management |
| Connect Flash | Flash messages |
| Multer | File upload handling |
| Cloudinary | Image and media storage |
| Render | Application deployment |
| Git & GitHub | Version control |

---

## 🏗️ Project Architecture

The application follows a server-side MVC-style structure using Express.js and EJS.

- **Frontend:** HTML, CSS, JavaScript, Bootstrap and EJS.
- **Backend:** Node.js and Express.js.
- **Database:** TiDB Cloud (MySQL-compatible).
- **Media Storage:** Cloudinary.
- **Deployment:** Render.

---

## 📁 Project Structure

```text
PRAJANETHRA/
│
├── config/
│   └── db.js
│
├── middleware/
│   └── videoupload.js
│
├── public/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── uploads/
│
├── routes/
│   ├── admin.js
│   ├── news.js
│   └── videos.js
│
├── views/
│   ├── admin/
│   ├── partials/
│   ├── news/
│   ├── videos/
│   └── home.ejs
│
├── .env
├── .gitignore
├── app.js
├── package.json
└── README.md
```

*Note: The structure above represents the main application components. Your actual repository may contain additional files and folders.*

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/kowsik0903/PRAJANETHRA.git
```

### 2. Navigate to the Project Directory

```bash
cd PRAJANETHRA
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=3000

DB_HOST=your_database_host
DB_PORT=4000
DB_USER=your_database_username
DB_PASSWORD=your_database_password
DB_NAME=prajanethra

SESSION_SECRET=your_session_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Replace the placeholder values with your actual database and Cloudinary credentials.

**Important:** Never upload your `.env` file or expose database credentials, API keys, or passwords on GitHub.

### 5. Start the Application

```bash
npm run dev
```

Or, if a development script is not configured:

```bash
node app.js
```

### 6. Open in Browser

```text
http://localhost:3000
```

---

## 🗄️ Database

The application uses a MySQL-compatible database hosted on TiDB Cloud.

Main database modules include:

- **News:** Stores news articles, descriptions, content, images, categories, and publishing status.
- **Videos:** Stores YouTube and uploaded video information.
- **Categories:** Organizes news and videos.
- **Admin:** Supports administrator authentication and management.
- **Messages:** Stores messages submitted through the website.

---

## 🚀 Deployment

The application is deployed using **Render**.

- Backend hosting: Render
- Database hosting: TiDB Cloud
- Media storage: Cloudinary
- Source code: GitHub

**Live Website:** https://prajanethra.onrender.com/

---

## 🎯 Project Objectives

- Make digital news accessible through a modern web platform.
- Provide readers with the latest news and video updates.
- Create a simple and efficient news publishing system.
- Enable administrators to manage news content easily.
- Provide a responsive experience across different devices.

---

## 🔮 Future Enhancements

- Advanced news search and filtering.
- User registration and personalized news feeds.
- Push notifications for breaking news.
- Improved SEO and social media integration.
- Analytics and detailed admin reports.
- Enhanced website performance and security.

---

## 👨‍💻 Developer

**Developed by:** Kowsik

**Project Name:** PRAJANETHRA – Digital News Portal

**GitHub:** https://github.com/kowsik0903

---

## 📜 License

This project is developed as a personal project. All rights to the project source code and branding belong to the project owner unless otherwise specified.

---

⭐ **If you find this project interesting, consider giving the repository a star!**

**PRAJANETHRA – TRUTH • IMPARTIALITY • FOR THE PEOPLE**
