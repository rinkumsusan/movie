# 🎬 Movie Website and Recommendation Platform

A Django-based Movie Website and Recommendation Platform where users can explore movies, view movie details, and contribute movies to the platform. The project aims to provide a place for movie lovers to discover, share, review, and discuss movies.

## 📌 Project Overview

The Movie Website is designed to make discovering and sharing movies easier. Users can browse movie information, view movie posters and descriptions, and add or manage movie entries.

The platform is intended to support user accounts, movie reviews, ratings, personalized favorites, movie categories, and an administration panel.

## ✨ Features

### 👤 User Module

- User registration and login
- User profile management
- Add new movies to the platform
- View movie details
- Upload movie posters
- Update existing movie information
- Delete movies
- Search and browse movies
- Movie reviews and ratings
- Personalized favorite movie lists

### 🎥 Movie Management

Each movie contains the following information:

- Movie title
- Movie poster
- Movie description
- Release year/date
- Actors
- Movie category or genre
- YouTube trailer link

### ⭐ Admin Panel

The administration module is intended to provide:

- Add new movie categories
- Add or delete movies
- View registered users
- Delete users
- Manage movie content

## 🛠️ Technologies Used


| Technology       | Purpose               |
| ---------------- | --------------------- |
| Python           | Backend programming   |
| Django 5.0.2     | Web framework         |
| SQLite3          | Database              |
| HTML5            | Web page structure    |
| CSS3             | Styling               |
| JavaScript       | Frontend interactions |
| Django Templates | Dynamic web pages     |


## 📂 Project Structure

```text
movie/
│
├── media/
│
├── movieapp/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
│
├── movieproject/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── static/
│
├── Template/
│
├── db.sqlite3
│
├── manage.py
│
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/rinkumsusan/movie.git
```

### 2. Navigate to the Project Directory

```bash
cd movie
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install django==5.0.2 Pillow
```

### 6. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create an Admin Account

```bash
python manage.py createsuperuser
```

Follow the instructions to create your administrator account.

### 8. Run the Development Server

```bash
python manage.py runserver
```

### 9. Open the Website

Visit the following URL in your browser:

[http://127.0.0.1:8000/](http://127.0.0.1:8000/)

To access the Django administration panel:

[http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

## 🗄️ Database

The project uses SQLite3 as its database.

The current Movie model contains:


| Field  | Description        |
| ------ | ------------------ |
| `name` | Movie title        |
| `desc` | Movie description  |
| `year` | Movie release year |
| `img`  | Movie poster image |


Additional fields and models can be introduced to support actors, genres, trailers, reviews, ratings, and favorites.

## 🚀 Future Enhancements

The following features are planned enhancements for the platform:

- Email welcome message after registration
- Secure user authentication and profile management
- Movie ratings and user reviews
- Movie categories and genre filtering
- Search movies by title
- YouTube movie trailer integration
- Add movies to favorites
- Personalized movie recommendations
- Admin management of users and categories
- Movie discussions and comments

## 🔐 Security

For production deployment:

- Store Django secret keys in environment variables
- Set `DEBUG = False`
- Configure `ALLOWED_HOSTS`
- Use secure password handling and authentication
- Configure appropriate permissions for movie editing and deletion
- Protect uploaded media files

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository
2. Create a new branch
3. Make your changes
4. Commit your changes
5. Submit a pull request

## 👩‍💻 Author

**Rinku Susan**

GitHub: [https://github.com/rinkumsusan](https://github.com/rinkumsusan)

## 📄 License

This project is available for educational and learning purposes. Add a license file if you intend to distribute it under a specific open-source license.

⭐ If you find this project useful, consider giving the repository a star!
