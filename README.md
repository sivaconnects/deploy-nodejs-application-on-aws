***

# Hosting a NodeJS App on AWS

This project demonstrates how to manually deploy a NodeJS application on an AWS EC2 instance.

## Step 1: Launch EC2 Instance
Launch an EC2 instance with the following configuration:
*   **Name:** nodejs-app-server
*   **Instance Type:** t3.micro
*   **Key Pair:** aws_keypair (create a new one or use existing)
*   **AMI:** Ubuntu Latest

## Step 2: Connect to the Instance
Login into your instance using SSH or the AWS console Connect feature.

## Step 3: Update and Install Git
1.  Update the package list:
    ```bash
    sudo apt update
    ```
2.  Install Git:
    ```bash
    sudo apt install git -y
    ```

## Step 4: Clone the Application
Clone the application repository from GitHub:
```bash
git clone https://github.com/sivaconnects/Real-Time-Server-Health-Monitor.git
```

Navigate into the application folder:
```bash
cd Real-Time-Server-Health-Monitor
```

## Step 5: Install NodeJS and NPM
Since this is a NodeJS application, install NodeJS and NPM:
```bash
sudo apt install nodejs npm -y
```

## Step 6: Install Dependencies
Install the required application dependencies:
```bash
npm install
```

## Step 7: Start the Application
Start the NodeJS application:
```bash
npm start
```
*Note: The application runs on port 3000 by default.*

## Step 8: Configure Security Group
To make the application accessible from the internet:
1.  Go to the **Security Groups** section of your instance in the AWS Console.
2.  Edit **Inbound Rules**.
3.  Add a new rule:
    *   **Type:** Custom TCP
    *   **Port Range:** 3000
    *   **Source:** Anywhere (0.0.0.0/0)

## Step 9: Access the Application
Open your web browser and access the application using the **Public IP** of your instance on port 3000:

`http://<YOUR_PUBLIC_IP>:3000`

You should now see your application running.

***
