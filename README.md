# Registration Form Project

A responsive registration form built using **HTML, CSS, JavaScript**, and **Node.js/Express** with **MongoDB** as the database. The project includes password hashing for security, file uploads, and frontend validation.

---

## Features

- Responsive and modern registration form design  
- Password strength indicator and toggle visibility  
- Form validation for all fields (name, email, password, mobile, gender, language, terms)  
- File upload support (JPG, PNG, PDF, ZIP)  
- Passwords are securely hashed with **bcrypt**  
- User data stored in **MongoDB**  
- Alerts for errors and success messages 
-clear comments showing what is taking place in my code. 

---

## Project Structure

registration-form-project/
│
├─ server.js # Node.js backend server
├─ index.html # Registration form HTML file
├─ package.json # Node.js dependencies
├─ uploads/ # Uploaded files directory
└─ README.md # Project documentation


---

## Prerequisites

- [Node.js](https://nodejs.org/) installed  
- [MongoDB](https://www.mongodb.com/) installed and running  

---

## Installation and Running the Project

1. Clone the repository:
```bash
git clone <your-repo-url>
cd registration-form-project


2. Install dependencies
3. Start server
4. Open the registration form in your browser
Database

Database Name: registrationDB

Collection: users

Passwords are hashed using bcrypt and cannot be read in plain text.


Example of a user document in MongoDB:
{
  "_id": {
    "$oid": "68e25c8961ac49ea67e2e081"
  },
  "name": "Irumva Martha",
  "email": "irumvamartha@gmail.com",
  "password": "$2b$10$NwN8O1SG9QdcDSnqObfGbOxQsirZyrPGKBsajPyPb6Bl3tmX.7qlG",
  "mobile": "0760678243",
  "language": "french",
  "gender": "female",
  "fileName": "download.jpeg",
  "filePath": "uploads\\1759665289012-493471905-download.jpeg",
  "termsAccepted": true,
  "registeredAt": {
    "$date": "2025-10-05T11:54:49.197Z"
  },
  "__v": 0
}

Notes
Passwords are hashed in the database

Maximum file size for uploads is 5MB.

Supported file types: JPG, PNG, PDF, ZIP.

The form is fully responsive and works on mobile and desktop devices.

License

This project is free to use and modify

**Registration Form:**  
![Registration Form](./screenshots/form.png)  

**Database Users Collection:**  
![MongoDB Users](./screenshots/database.png)

**Registration form clearly indicating errors
![Registration form with errors](./screenshots/errors.png)