# FlaskGram 📸

A full-stack social media web application built with Flask that replicates core features of platforms like Instagram and Twitter, including authentication, media sharing, likes, comments, and follow systems.

---

## 🚀 Project Overview

FlaskGram is a modern social networking web application where users can:

- Register and log in securely  
- Create posts with images and captions  
- Like and comment on posts  
- Follow and unfollow users  
- Manage dynamic user profiles  
- Search users and content  

It demonstrates full-stack development concepts using Python, Flask, SQLAlchemy, and JavaScript.

---

## ❗ Problem Statement

Modern social platforms require:

- Secure user authentication  
- Dynamic media handling  
- Complex relational data management  
- Interactive user interfaces  
- Scalable full-stack architecture  

Building all of this from scratch is challenging for developers learning end-to-end application development.

---

## 💡 Proposed Solution

FlaskGram solves this by providing:

- Secure authentication using Flask-Login and Bcrypt  
- Relational database design using SQLAlchemy  
- Real-time interactivity using AJAX/Fetch  
- Clean MVC-style architecture for scalability  
- Media upload and social networking features  

---

## 🎯 Objectives

- Implement secure authentication  
- Enable media-rich post creation  
- Manage user relationships (followers/following)  
- Provide real-time likes and comments  
- Showcase maintainable full-stack architecture  

---

## ✨ Features

### User Authentication
- Register / Login / Logout
- Password hashing using Bcrypt
- Protected routes with Flask-Login

### Posts & Media
- Create text and image posts
- Upload profile pictures
- File type validation

### Social Features
- Like and unlike posts
- Comment system
- Follow/Unfollow users

### Dynamic Profiles
- Bio section
- Followers/Following counts
- User post gallery

### Search
- Search accounts and content

---

## 🛠 Tech Stack

### Backend
- Python
- Flask
- Flask-Login

### Database
- SQLite
- SQLAlchemy (Flask-SQLAlchemy)

### Security
- Flask-Bcrypt
- Werkzeug Secure Filename

### Frontend
- HTML5
- CSS3
- JavaScript
- AJAX / Fetch API
- Jinja2 Templates

### Environment
- Python Virtual Environment (venv)
- pip

---

## 🏗 System Architecture

FlaskGram follows MVC architecture.

### Models (`models.py`)
Contains database models:

- User  
- Post  
- Like  
- Comment  
- Follows Association Table

---

### Views (`templates/`)
Responsible for:

- Rendering dynamic pages using Jinja2
- Displaying feed and profiles
- Serving static CSS/JS assets

---

### Controllers (`app.py`)
Handles:

- HTTP requests (GET/POST)
- Authentication logic
- Database operations
- Async JSON responses

---

## 📂 Project Structure

```bash
FlaskGram/
│
├── app.py
├── models.py
├── requirements.txt
├── static/
│   ├── css/
│   ├── js/
│   └── uploads/
│
└── templates/
    ├── index.html
    ├── profile.html
    ├── login.html
    └── register.html
