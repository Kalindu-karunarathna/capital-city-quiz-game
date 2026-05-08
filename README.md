# 🌍 World Capital Quiz Game

## 📌 Project Overview

This is a simple quiz game built using Node.js, Express, and PostgreSQL. The main goal of this project is to practice working with a PostgreSQL database and improve backend development skills.

## 🎮 How the Game Works

* The game shows a random country to the user.
* The user must enter the correct capital city of that country.
* If the answer is correct, the user earns **+1 point**.
* If the answer is wrong, the game ends (user is out).

## 🛠️ Technologies Used

* Node.js
* Express.js
* PostgreSQL
* EJS (for templating)
* Body-Parser
* dotenv (for environment variables)

## 🎯 Purpose of the Project

This project was created mainly to:

* Practice connecting Node.js with PostgreSQL
* Learn how to perform database queries
* Understand backend request/response flow
* Build a simple interactive web application

## 🚀 How to Run the Project

1. Install dependencies:

   ```
   npm install
   ```

2. Create a `.env` file and add your database credentials:

   ```
   DB_USER=postgres
   DB_HOST=localhost
   DB_NAME=world
   DB_PASSWORD=your_password
   DB_PORT=5432
   ```

3. Start the server:

   ```
   nodemon index.js
   ```

4. Open in browser:

   ```
   http://localhost:3000
   ```

## 🧠 Learning Outcome

By building this project, I improved my understanding of:

* SQL queries
* Database connection in Node.js
* Backend logic handling
* Environment variables usage
