# Postman-azure-container-webapp-deployment

🚀 Step 1: Write your Dockerfile
Inside your project root (where app.py and requirements.txt live), create a file named Dockerfile:
Dockerfile

example code:-
` # Use official Python 3.10 slim image
FROM python:3.10-slim

# Set working directory inside container
WORKDIR /app

# Install system dependencies (for numpy, pandas, etc.)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements first (better caching)
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the app code
COPY . .

# Expose port (Azure will map to this)
EXPOSE 8000

# Run with gunicorn (production WSGI server)
# Format: gunicorn --bind <host>:<port> <module>:<app>
# Here, module = app.py, app = Flask instance named "app"
CMD ["gunicorn", "--workers", "3", "--bind", "0.0.0.0:8000", "app:app"]`


 

# 🚀 Step 2: Build your image with Podman
   podman build -t klarityapp:v1 .

•	-t klarityapp:v1 → names your image klarityapp with tag v1.
Check image:
podman images



🚀 Step 3: Test locally with Podman
Run container:
podman run -d -p 8000:8000 klarityapp:v1

Check logs:
podman ps -a
podman logs <container_id>
Open in browser: http://localhost:8000

🚀 Step 4: Push to Azure Container Registry (ACR)
4.1 Login to Azure

az login

4.2 Create ACR
az acr create --resource-group $RESOURCE_GROUP_NAME --name KlarityRegistry --sku Basic

4.3 Login to ACR with Podman
az acr login --name KlarityRegistry

4.4 Tag your image for ACR
podman tag klarityapp:v1 KlarityRegistry.azurecr.io/klarityapp:v1

4.5 Push image
podman push KlarityRegistry.azurecr.io/klarityapp:v1






🚀 Step 5: Deploy App Service from container

az webapp create \
  --resource-group $RESOURCE_GROUP_NAME \
  --plan $APP_SERVICE_PLAN \
  --name $APP_SERVICE_NAME \
  --deployment-container-image-name KlarityRegistry.azurecr.io/klarityapp:v1


🚀 Step 6: Configure App Service to pull from ACR

az webapp config container set \
  --name $APP_SERVICE_NAME \
  --resource-group $RESOURCE_GROUP_NAME \
  --docker-custom-image-name KlarityRegistry.azurecr.io/klarityapp:v1 \
  --docker-registry-server-url https://KlarityRegistry.azurecr.io

🚀 Step 7: Restart App Service
az webapp restart --name $APP_SERVICE_NAME --resource-group $RESOURCE_GROUP_NAME

