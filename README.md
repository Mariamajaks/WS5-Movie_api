# WS-5 Movie API

## Description
This project is a simple RESTful API for managing movies using **Node.js**, **Express**, and **MongoDB**.  
It allows you to **create, read, update, and delete movies** via API endpoints.

---

## Prerequisites
Before running the project, ensure you have:

- **Node.js LTS** (and npm) installed. Download: [nodejs.org](https://nodejs.org/)  
- **Visual Studio Code** (or any code editor). Download: [code.visualstudio.com](https://code.visualstudio.com/)  
- **MongoDB**: either a local installation or a MongoDB Atlas cluster.  

---

## Installation and Setup

1. **Clone the repository:**

```bash
git clone https://github.com/YOUR_USERNAME/ws5-movie-api.git

2. Navigate to the project folder:

```bash
Copy code
cd ws5-movie-api

3. Install dependencies:

```bash
Copy code
npm install

4. Configure MongoDB:

Create a .env file in the project root (ignored in Git).

Add your MongoDB URI:

```ini
Copy code
MONGODB_URI=your_mongodb_connection_string

Running the Server
Start the server with:

```bash
Copy code
npm start
You should see:

```nginx
Copy code
Connected to MongoDB
API listening on http://localhost:3000


API Endpoints
Create a Movie

```bash
Copy code
curl -X POST http://localhost:3000/api/movies ^
-H "Content-Type: application/json" ^
-d @movie.json

Get All Movies
```bash
Copy code
curl http://localhost:3000/api/movies

Get a Movie by ID
```bash
Copy code
curl http://localhost:3000/api/movies/<MOVIE_ID>

Update a Movie
```bash
Copy code
curl -X PUT http://localhost:3000/api/movies/<MOVIE_ID> ^
-H "Content-Type: application/json" ^
-d @movie.json

Delete a Movie
```bash
Copy code
curl -X DELETE http://localhost:3000/api/movies/<MOVIE_ID>