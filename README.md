# Weather in a Container

A simple weather application running inside a Docker container.

## Steps
1. Add your API key in app.py
2. Build Docker image:
   docker build -t weather-app .
3. Run container:
   docker run -p 5000:5000 weather-app
