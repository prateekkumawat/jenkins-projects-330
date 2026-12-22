# Base Image for python app based on python version 3.11
FROM python:3.11-slim

# set working path for container
WORKDIR /app

# Copy source code in /app 
COPY requirements.txt /app/
COPY app.py /app/
COPY config.py /app/

# Install python application dependancies 
RUN pip install -r requirements.txt

# Excecute python app  in container
CMD ["python","app.py"]

# python app running on Container port 
EXPOSE 5000