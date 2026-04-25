# 🖤 GlowBlog – Flask Blog Platform

GlowBlog is a simple and modern **black-themed blog web application** built using **Flask (Python)**.
It allows users to create, view, and delete blog posts through a clean and responsive interface.

---

## 🚀 Features

* ✍️ Create new blog posts
* 📖 View all posts on homepage
* ❌ Delete posts
* 🧠 Preloaded default posts
* 🎨 Black themed modern UI

---

## 🛠️ Technologies Used

* Python (Flask)
* HTML
* CSS
* Jinja2 (Templating Engine)

---

## 📁 Project Structure

```
GlowBlog/
│── app.py
│
│── templates/
│   ├── base.html
│   ├── index.html
│   ├── create.html
│
│── static/
│   ├── style.css
```

---

## ⚙️ Installation & Setup

1. Clone the repository:

```
git clone https://github.com/your-username/glowblog.git
cd glowblog
```

2. Install dependencies:

```
pip install flask
```

3. Run the application:

```
python app.py
```

4. Open in browser:

```
http://127.0.0.1:5000/
```

---

## 🧠 How It Works

* Blog posts are stored in a Python list (temporary storage)
* Flask handles routing and backend logic
* Jinja templates dynamically render content
* Users can create and delete posts easily

---

## 📌 Key Functionalities

* **Home Page:** Displays all blog posts
* **Create Page:** Allows users to write and publish posts
* **Delete Feature:** Removes posts dynamically

---

## ⚠️ Limitations

* No database (data resets on server restart)
* No user authentication system
* No edit functionality

---

## 🚀 Future Improvements

* 💾 Add SQLite database
* 🔐 User login/signup system
* ✏️ Edit blog posts
* ❤️ Like & comment system
* 🕒 Add date/time to posts

---

## 👨‍💻 Author

Ajay Kumar

---

## 📄 License

This project is open-source and available under the MIT License.
