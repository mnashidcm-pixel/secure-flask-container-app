# 🚀 Secure Flask Container Application (AWS ECS + ECR)

This project demonstrates how to containerize a Flask application using Docker and deploy it securely on AWS using Amazon ECR and ECS (Fargate).

## 📌 Project Overview
- Flask web application
- Docker containerization
- Amazon ECR for image storage
- Amazon ECS (Fargate) for deployment
- CloudWatch logging enabled
- Secure networking using VPC & Security Groups

## 🛠️ Technologies Used
- Python
- Flask
- Docker
- AWS ECR
- AWS ECS (Fargate)
- Amazon CloudWatch
- Git & GitHub

## 📂 Project Structure
```
secure-flask-container-app/
├── app.py
├── Dockerfile
├── requirements.txt
└── README.md
```

## 🧩 Flask Application (app.py)
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Secure Flask App Running on AWS ECS!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

## 📦 requirements.txt
```
flask
```

## 🐳 Dockerfile
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

## 🐳 Docker Commands
```bash
docker build -t secure-flask-app .
docker run -p 5000:5000 secure-flask-app
```

## ☁️ AWS Deployment Steps
1. Push Docker image to Amazon ECR
2. Create ECS Cluster (Fargate)
3. Create Task Definition
4. Configure container port (5000)
5. Create ECS Service
6. Assign public IP
7. Configure Security Group
8. Access application via public IP

## 🔐 Security Group
- Port: 5000
- Protocol: TCP
- Source: 0.0.0.0/0

## 📊 Logging
- Amazon CloudWatch
- Log Group: /ecs/secure-flask-task

## 💰 Cost Awareness
⚠️ ECS Fargate and CloudWatch may incur charges.
Always stop/delete services after use.

## 🎯 Learning Outcomes
- Docker & AWS ECS hands-on
- Cloud deployment skills
- DevOps workflow understanding

## 👤 Author
Muhammed Nashid CM
GitHub: https://github.com/mnashidcm-pixel
