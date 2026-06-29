# 🚀 AI Missing Person Identification System

An AI-powered Missing Person Identification System that helps law enforcement agencies and the public identify missing persons using facial recognition. The system leverages **MediaPipe Face Landmarker**, **Machine Learning (KNN)**, **OpenCV**, and **Streamlit** to match missing person reports with public sightings.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

# 📸 Project Preview

## Officer Dashboard

![Dashboard](assets/screenshots/homepage.png)

## Register New Case

![Register Case](assets/screenshots/register_new_case.png)

## View Cases

![View Cases](assets/screenshots/view_cases.png)

## Cases by City

![Cases](assets/screenshots/cases_by_city.png)

---

# 📖 Table of Contents

- Introduction
- Features
- Tech Stack
- System Workflow
- Installation
- Project Structure
- Login Configuration
- Demo Data
- Future Improvements
- Contributing
- Author
- License

---

# 📌 Introduction

Every day, thousands of people go missing around the world. Identifying them quickly is a difficult and time-consuming process.

This project provides an AI-based solution that allows officers to register missing person cases while enabling the public to submit sightings. The system automatically compares facial features using Machine Learning and notifies authorities when a potential match is found.

---

# ✨ Features

- AI-powered facial recognition using MediaPipe Face Landmarker
- Face matching using K-Nearest Neighbors (KNN)
- Officer/Admin authentication
- Public sighting submission portal
- Image and Video upload support
- Automatic facial landmark extraction
- Interactive India Map visualization
- Email notification on successful matches
- SQLite database integration
- Responsive Streamlit UI
- Role-based access control

---

# ⚙️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Backend |
| Streamlit | Web Interface |
| MediaPipe | Face Detection |
| OpenCV | Image & Video Processing |
| scikit-learn | Machine Learning |
| SQLite | Database |
| SQLModel | ORM |
| Folium | Interactive Maps |

---

# 🔄 System Workflow

```
Officer Registers Missing Person
            │
            ▼
Image Uploaded
            │
            ▼
MediaPipe Extracts Face Landmarks
            │
            ▼
Face Embedding Generated
            │
            ▼
Stored in SQLite Database
            │
            ▼
Public Uploads Sighting
            │
            ▼
AI Compares Both Faces (KNN)
            │
            ▼
Possible Match Found
            │
            ▼
Email Notification Sent
```

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/atif2618/Finding-Missing-Person-Using-AI.git

cd Finding-Missing-Person-Using-AI
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Start Officer/Admin Portal

```bash
streamlit run Home.py
```

## Start Public Portal

```bash
streamlit run mobile_app.py
```

---

# 📂 Project Structure

```
Finding-Missing-Person-Using-AI

├── assets/
│   └── screenshots/
│
├── pages/
│
├── resources/
│
├── scripts/
│
├── Home.py
├── mobile_app.py
├── requirements.txt
├── login_config.yml
└── README.md
```

---

# 🔐 Login Configuration

Edit

```
login_config.yml
```

Generate encrypted password

```python
import bcrypt

print(
    bcrypt.hashpw(
        b"your_password",
        bcrypt.gensalt()
    ).decode()
)
```

Paste generated hash into

```yaml
credentials:
  usernames:
    admin:
      password: "<bcrypt_hash>"
```

---

# 🌱 Generate Demo Data

Download Sample Images

```bash
uv run scripts/download_celebrity_images.py --dest both
```

Populate Database

```bash
python scripts/bulk_upload.py
```

Reset Database

```bash
sqlite3 sqlite_database.db "DELETE FROM registeredcases; DELETE FROM publicsubmissions;"
```

---

# 🚀 Future Improvements

- Docker Support
- Kubernetes Deployment
- AWS Cloud Deployment
- CI/CD using GitHub Actions
- PostgreSQL Database
- REST API Integration
- Mobile Application
- JWT Authentication
- Multi-language Support

---

# 🤝 Contributing

Contributions are welcome.

1. Fork this repository

2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Added feature"
```

4. Push changes

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 👨‍💻 Author

## Atif Lohar

GitHub

https://github.com/atif2618

LinkedIn

https://www.linkedin.com/in/atif-lohar-000237297

---

# 🙏 Acknowledgements

- Google MediaPipe
- Streamlit
- OpenCV
- Scikit-Learn
- SQLModel
- SQLite
- Folium

---

# 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project useful, don't forget to **Star** the repository.
