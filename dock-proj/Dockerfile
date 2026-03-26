# 1. Use an official, lightweight Python image as the base
FROM python:3.9-slim

# 2. Set the working directory inside the container to /app
WORKDIR /app

# 3. Copy your main.py file from your computer into the container's /app folder
COPY main.py .

# 4. Tell the container what to do when it starts
CMD ["python", "main.py"]