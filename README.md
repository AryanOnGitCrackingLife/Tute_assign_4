Flask + Node.js Express Docker Application
A full-stack web application with Flask backend and Node.js/Express frontend, containerized with Docker and orchestrated using Docker Compose.

📋 Project Overview
This project demonstrates a microservices architecture where:

Frontend: Node.js with Express server that serves a web form

Backend: Flask API that processes form submissions

Containerization: Both services run in separate Docker containers

Networking: Services communicate through Docker's internal network

🏗️ Architecture
text
User Browser → Express Frontend (Port 3000) → Flask Backend (Port 5000)
🚀 Prerequisites
Docker Desktop (or Docker Engine + Docker Compose)

Git

📦 Getting Started
Clone the Repository
bash
git clone https://github.com/Toto3107/flaskp.git
cd flaskp
Run with Docker Compose
bash
docker-compose up --build
The application will be available at:

Frontend: http://localhost:3000

Backend API: http://localhost:5000

Stop the Application
bash
docker-compose down
📝 Usage
Open your browser and navigate to http://localhost:3000

Fill out the form with:

Name

Email

Message

Submit the form

The backend will process the data and return a response

Success/error messages will be displayed on the page

🐳 Docker Images
The Docker images are available on Docker Hub:

bash
# Pull backend image
docker pull toto3107/flaskp-backend:latest

# Pull frontend image
docker pull toto3107/flaskp-frontend:latest
📁 Project Structure
text
flaskp/
├── frontend/               # Node.js/Express frontend service
│   ├── Dockerfile         # Frontend container configuration
│   ├── package.json       # Node.js dependencies
│   ├── server.js          # Express server
│   ├── views/             # EJS templates
│   └── public/            # Static files (CSS, JS)
├── backend/               # Flask backend service
│   ├── Dockerfile         # Backend container configuration
│   ├── requirements.txt   # Python dependencies
│   └── app.py            # Flask application
├── docker-compose.yaml    # Multi-container orchestration
├── .gitignore            # Git ignore rules
└── README.md             # Project documentation
🔧 API Endpoints
Method	Endpoint	Description
POST	/submit	Submit form data to backend
GET	/health	Backend health check
🛠️ Technologies Used
Frontend: Node.js, Express, EJS, HTML/CSS

Backend: Flask, Python, CORS

Containerization: Docker, Docker Compose

Version Control: Git, GitHub
