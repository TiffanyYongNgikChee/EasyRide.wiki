URL: /localhost:3000/payment
### 📋 Overview
The Payment Page is where users complete their ticket purchase after selecting a route from the Search Page. This page includes journey details, pricing, face verification for identity confirmation, and a secure transaction process using the user’s wallet balance.
🔹 Features Available
•	Journey Summary
### Displays key information about the selected route:
o	Bus Number
o	Route Name (e.g., “Cork → Limerick → Galway”)
o	Stops & Duration
o	Ticket Price (€2.50 per ticket)
•	Face Verification (Identity Check)
o	Users are prompted to start their camera and take a real-time photo.
o	The system runs facial recognition to match the photo with stored face data.
o	If the user is verified, their name and wallet balance are displayed.
•	Transaction Preview
### Once verified, the system shows:
o	User Name (from database)
o	Current Wallet Balance
o	Remaining Balance after ticket purchase
•	Purchase Button
o	When the user clicks “Buy Ticket”, the system:
	Deducts the ticket price from the wallet
	Saves the ticket to the user’s purchase history
	Provides a confirmation message
### 👤 User Experience Flow
1.	Select a route → redirected here
2.	Review trip details
3.	Take picture for identity verification
4.	See wallet info and remaining balance
5.	Click "Buy" to complete the purchase
6.	Ticket is saved to history
### 💡 Purpose
This page ensures secure, fast, and user-friendly ticket purchasing using facial recognition and wallet balance — removing the need for physical tickets and manual checks.

![image](https://github.com/user-attachments/assets/fdc40851-6f28-48d5-a1a8-0da2b4207b5d)
![image](https://github.com/user-attachments/assets/91214c3f-2f72-432d-a656-d3844dd6fad7)
