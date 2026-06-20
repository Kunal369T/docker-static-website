# Dockerized Static Website

A simple static website containerized using Docker and deployed on AWS EC2 using Nginx.

## Technologies Used

- Ubuntu Linux
- Docker
- Nginx
- AWS EC2
- Git
- GitHub

## Project Structure

docker-static-website/
├── Dockerfile
├── index.html
└── README.md

## Build Docker Image

docker build -t mywebsite:v1 .

## Run Docker Container

docker run -d -p 80:80 --name mycontainer mywebsite:v1

## Learning Outcomes

- Docker Images
- Docker Containers
- Dockerfile
- Port Mapping
- EC2 Deployment
- Git Version Control
