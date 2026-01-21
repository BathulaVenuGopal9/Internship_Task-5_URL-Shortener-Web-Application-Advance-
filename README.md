# Internship_Task-5_URL-Shortener-Web-Application-Advance-
#  Advanced URL Shortener Web Application

##  Project Overview
This project is a full-stack web application developed using Flask that allows users to shorten long URLs securely. 
The application includes user authentication, personalized URL history, URL validation, and automatic redirection.

Each user can create an account, log in, generate short links, and view their own previously created URLs. 
The project demonstrates real-world backend development, database integration, authentication workflows, and frontend rendering.

---

##  Features
- ✅ User Signup and Login System
- ✅ Username Validation (5–9 characters, unique)
- ✅ Secure Password Hashing
- ✅ URL Validation before processing
- ✅ Random Short URL Generation
- ✅ Database Persistence using SQLite
- ✅ User-Specific URL History
- ✅ Automatic Redirect for Short URLs
- ✅ Session Management using Flask-Login
- ✅ Responsive UI using Bootstrap

---

##  Technologies Used
- Python  
- Flask  
- Flask-SQLAlchemy  
- Flask-Login  
- SQLite  
- HTML  
- Bootstrap  
- Validators  

---

##  Project Structure
url_shortener_advanced/
│
├── app.py
├── instance/
│ └── app.db
│
├── templates/
│ ├── login.html
│ ├── signup.html
│ ├── dashboard.html
│ └── history.html
│
└── static/

yaml
Copy code

---

##  How to Run the Project

### Step 1 – Install Dependencies
pip install flask flask_sqlalchemy flask_login validators

yaml
Copy code

---

### Step 2 – Navigate to Project Folder
cd url_shortener_advanced

yaml
Copy code

---

### Step 3 – Run the Application
python app.py

yaml
Copy code

---

### Step 4 – Open in Browser
http://127.0.0.1:5004/login

yaml
Copy code

---

##  Application Routes
| Route | Description |
|--------|-------------|
| `/signup` | Create new account |
| `/login` | Login page |
| `/logout` | Logout user |
| `/` | Dashboard (protected) |
| `/shorten` | Generate short URL |
| `/<short_code>` | Redirect to original URL |
| `/history` | View user URL history |

---

##  How It Works
1. User creates an account using the signup page.
2. User logs in using valid credentials.
3. User enters a valid URL.
4. Application validates the URL format.
5. A unique short code is generated.
6. URL is stored in the database linked to the user.
7. Short URL redirects to the original URL.
8. User can view personal URL history anytime.

---

##  Learning Outcomes
- Flask routing and template rendering
- Authentication and session handling
- ORM database relationships
- URL validation and error handling
- Full-stack project structuring
- Debugging and deployment readiness


#  Author
**Bathula Venu Gopal**  
Data Science Intern – Innomatics Research Labs
