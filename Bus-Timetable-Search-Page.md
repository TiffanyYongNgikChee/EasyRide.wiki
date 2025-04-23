URL: /localhost:3000/search
### 📋 Overview
The Search Page allows users to explore available bus routes by entering a location or bus stop into the search bar. It is a key feature of the system where both public and registered users can view travel options, but booking is only available to logged-in users.
### 🔹 Features Available
•	Navigation Bar (Right Side)
o	Dashboard: (🔒 Login required) – Directs logged-in users to their personal dashboard.
o	Wallet: (🔒 Login required) – Opens the wallet page where users can top up their balance.
o	Bus Timetable: Opens the current page (search route).
o	Logout: Available when a user is logged in to securely log out of the system.
•	Search Functionality
### Users can input keywords such as:
o	Stop names (e.g., "Kent Station")
o	Counties or cities (e.g., "Cork", "Galway")
### The system searches and returns matching routes from the database.
•	Search Results (Card View)
Each result is displayed in an interactive card that includes:
o	Bus Number
o	Route Path (e.g., "Cork → Limerick → Galway")
o	Estimated stops and distance
o	A “Book this route – €2.50” button (🔒 only visible and clickable for logged-in users)
### 👤 User Types Supported
•	Guests (Not Logged In): Can view routes but cannot book.
•	Registered Users (Logged In): Can search and book routes directly from the results.
### 💡 Purpose
This page provides an intuitive and real-time method for users to search public transport routes, compare available options, and book their preferred route if logged in. It uses GTFS data and Google Maps to ensure accurate and dynamic search results.
![image](https://github.com/user-attachments/assets/3f3863fd-33dc-471e-a37f-3fb43a735eb5)
![image](https://github.com/user-attachments/assets/9b68c821-f92a-45fd-9178-7a83cb640c7e)
