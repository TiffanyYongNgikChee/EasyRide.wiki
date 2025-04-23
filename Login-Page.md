/localhost:3000/login
### 📋 Overview
The Login Page allows registered users to securely sign into their account using their email and password.
🔹 Features Available
•	Login Form
### Users must provide:
o	Email Address
o	Password
•	Login Button
o	Once credentials are entered, clicking the “Login” button will authenticate the user.
o	If the login is successful, the user is redirected to their Dashboard.
o	If credentials are incorrect, an error message is displayed.
•	Navigation Access (Post-Login)
### After logging in, users gain access to:
o	Dashboard
o	Wallet (Top-up balance)
o	Ticket History
o	Logout
### ✅ Validation & Security
•	Uses JWT (JSON Web Tokens) for secure session handling
•	Validates credentials against the MongoDB user database
•	Passwords are stored securely using bcrypt.js hashing
### 👤 User Types Supported
•	Registered Users only (must register before logging in)
### 💡 Purpose
The Login Page provides secure access to the system’s features, including ticket booking, top-ups, and viewing personal travel history. It ensures that only verified users can interact with sensitive parts of the system.
![image](https://github.com/user-attachments/assets/c11fa072-d6b3-48dc-8bb1-8eb3506b66ae)
