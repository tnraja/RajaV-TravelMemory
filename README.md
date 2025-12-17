# RajaV-TravelMemory
Herovired Travel Memory Application Assignment

# Step 1: Create EC2 instance

In the EC2 console, choose:

AMI: Ubuntu Server 22.04 LTS.

Instance type: t2.micro 

Security group: own security group

Output:
<img width="1893" height="852" alt="image" src="https://github.com/user-attachments/assets/a2aa40a3-e83f-464c-996e-326fb76232a1" />

# Step 2: Running EC2 instance and installation nginx

Output: 
<img width="1892" height="743" alt="image" src="https://github.com/user-attachments/assets/cca04c9c-b4bf-46a5-8fbf-ff67268612bb" />

# Node.js Installation & Verifications Steps:

sudo apt update && sudo apt upgrade -y

curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -

sudo apt install -y nodejs

node -v

npm -v

Output:
<img width="1870" height="751" alt="image" src="https://github.com/user-attachments/assets/8e50e590-1499-4be1-897e-26d97a1af524" />

# Step 3: Backend Configuration:

# Cloning Repo:

git clone https://github.com/UnpredictablePrashant/TravelMemory.git

Output:
<img width="1427" height="257" alt="image" src="https://github.com/user-attachments/assets/6e07fa3e-d2eb-48d0-a6e9-544ba2c82205" />

# MongoDB Setup :

nano .env

MONGO_URI='mongodb+srv://admin:admin1234@cluster0.kiikx3c.mongodb.net/
PORT=3001

# Installation of Packages and Backends application

npm install

node index.js

Output:

<img width="1913" height="1012" alt="image" src="https://github.com/user-attachments/assets/868ee025-26b7-4343-8906-17a4696d32d6" />


# Step 3: Configure Nginx reverse proxy for backend

echo "REACT_APP_BACKEND_URL=http://3.95.215.108:3001" > .env

npm install

npm start

Output:

<img width="1592" height="395" alt="image" src="https://github.com/user-attachments/assets/b8a3c0f4-487f-44a1-83df-6fde46ff6344" />

Output: Deployment

<img width="1900" height="1028" alt="image" src="https://github.com/user-attachments/assets/c6ab6ab9-039c-4899-9b49-fc6b7027cfeb" />




