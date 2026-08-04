# Dockerized Flask Web Application

## Overview
This is a simple Flask web application containerized using Docker.

## Technologies Used
- Python
- Flask
- Docker

## Project Structure
- app.py
- requirements.txt
- Dockerfile
- README.md

## Build Docker Image
```bash
docker build -t flask-app .
```

## Run Docker Container
```bash
docker run -p 5000:5000 flask-app
```

Open your browser and visit:
http://localhost:5000
