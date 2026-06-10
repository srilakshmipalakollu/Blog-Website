# 📝 My Blog

A modern and responsive **Blog Web Application** built using **Node.js**, **Express.js**, and **EJS**. The application allows users to create, edit, view, and delete blog posts through a clean and user-friendly interface.

> ⚠️ This project currently uses in-memory storage, so blog posts are not persisted after the server restarts. A database integration (MongoDB/MySQL) can be added in future versions.

## 🚀 Live Demo

🔗 **Try the application here:**  
**https://blog-website-peach-zeta.vercel.app/**

---

## 🚀 Features

- ✍️ Create new blog posts
- 📚 View all blog posts on the home page
- 👀 Read individual blog posts
- 📝 Edit existing posts
- 🗑️ Delete blog posts
- 🎨 Responsive and modern UI
- 📱 Mobile-friendly design
- ⚡ Server-side rendering using EJS templates

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Templating Engine:** EJS
- **Frontend:** HTML5, CSS3
- **Middleware:** Body-Parser
- **Development Tool:** Nodemon

---

## 📂 Project Structure

```text
Blog Site/
│
├── app.js
├── package.json
│
├── public/
│   ├── css/
│        └── style.css
│  
│
└── views/
    ├── index.ejs
    ├── create.ejs
    ├── edit.ejs
    ├── post.ejs
    └── partials/
        ├── header.ejs
        └── footer.ejs
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/srilakshmipalakollu/Blog-Website
```

### 2. Navigate to the project directory

```bash
cd Blog-Website
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the application

```bash
nodemon app.js
```

or

```bash
node app.js
```

### 5. Open your browser

Visit:

```text
http://localhost:3000
```

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome! Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is open-source and available under the **MIT License**.

---

## 👩‍💻 Author

**Sri Lakshmi Palakollu**

- GitHub: https://github.com/srilakshmipalakollu

If you like this project, consider giving it a ⭐ on GitHub!