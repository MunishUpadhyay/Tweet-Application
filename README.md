# 🐦 TweetBar – Django Tweet Application

A simple yet functional **Twitter-like web application** built using Django. This project demonstrates core backend concepts such as authentication, CRUD operations, and template rendering.

---

## 🚀 Features

- 🔐 User Authentication  
  - Register, Login, Logout  
- 📝 Tweet Management  
  - Create tweets  
  - Edit your tweets  
  - Delete your tweets  
- 🌍 Public Feed  
  - View tweets from all users  
- 🎨 Clean UI using Bootstrap  
- 🖼️ Image support for tweets (if enabled)

---

## 🛠️ Tech Stack

- **Backend:** Django  
- **Frontend:** HTML, CSS, Bootstrap  
- **Database:** SQLite (default)  
- **Authentication:** Django built-in auth system  

---

## 📂 Project Structure

    TweetApplication/
     │── Twitter
            │── Twitter/           # Main project settings
            │── tweet/             # App handling tweets
            │── templates/         # HTML templates
            │── static/            # Static files (CSS, JS)
            │── media/             # Uploaded files
            │── manage.py
            │── README.md
            │── db.sqlite3

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

    git clone https://github.com/your-username/tweetbar.git
    cd tweetbar

### 2️⃣ Create virtual environment

    python -m venv .venv
    source .venv/bin/activate   # On Windows: .venv\Scripts\activate

### 3️⃣ Install dependencies

    pip install -r requirements.txt

### 4️⃣ Run migrations

    python manage.py migrate

### 5️⃣ Create superuser (optional)

    python manage.py createsuperuser

### 6️⃣ Run server

    python manage.py runserver

---

## 📸 Screenshots

### Home Feed
![Home](https://raw.githubusercontent.com/MunishUpadhyay/Materials/refs/heads/main/Screenshot%202026-05-03%20210526.png)

### Tweet List
![Tweets](https://raw.githubusercontent.com/MunishUpadhyay/Materials/refs/heads/main/Screenshot%202026-05-03%20210237.png)

### Create Tweet
![Create](https://raw.githubusercontent.com/MunishUpadhyay/Materials/refs/heads/main/Screenshot%202026-05-03%20211910.png)

### Authentication
![Auth](https://raw.githubusercontent.com/MunishUpadhyay/Materials/refs/heads/main/Screenshot%202026-05-03%20211832.png)

---

## 🔐 Authentication Flow

- Users must register before creating tweets  
- Only the author can edit or delete their tweets  
- All users can view public tweets  

---

## 📌 Future Improvements

- ❤️ Like & Comment system  
- 🔍 Search functionality  
- 🧵 Threaded tweets  
- 🌐 Deployment (Render / AWS / Vercel + Django backend)  
- 📱 Responsive UI improvements  

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repo and submit a pull request.

---

## 📄 License

This project is for educational purposes.

---

## 👨‍💻 Author

**Munish**

_Computer Science Student_

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!