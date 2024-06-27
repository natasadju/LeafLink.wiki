# Welcome to LeafLink Wiki

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation Guide](#installation-guide)
- [Usage Instructions](#usage-instructions)
- [Contributing](#contributing)
- [Contact](#contact)

# Project Overview

LeafLink allows users to discover and participate in events focused on green spaces, such as park clean-ups, tree planting initiatives, and other environmental activities in Maribor. This project aims to foster community involvement and increase environmental awareness. 

Additionally, LeafLink features an air quality meter and provides information about pollen levels in the air, helping users make informed decisions about whether it is safe to go outside.

# Features

1. **Account Creation and Green Area Map Viewing**
   - **Account Creation**: Sign up for an account to access full features.
   - **Green Area Map**: View detailed maps of Maribor with marked green areas.

2. **Event Organization**
   - **Event Creation**: Organize events like park clean-ups.

3. **Event Media Sharing**
   - **Image Sharing**: Post and view pictures from events.

4. **Air Quality and Pollen Data Integration**
   - **Air Quality Information**: Access real-time air quality data.
   - **Pollen Information**: Access real-time pollen levels in the air.
   - **Graphical Data Representation**: View graphs showing changes in air quality and pollen levels over time.

5. **Kotlin Compose for Desktop Database Management**
   - **Database Management**: Efficiently manage the database.
   - **Data Scraping**: Use skrape{it} to scrape air quality data.


# Technologies Used

- **Project Managment**: Jira
- **Version Control**: GitHub

### Website
- **Frontend**: Vite
- **Backend**: Express + node.js
- **Database**: MongoDB

### Database Manager App
- **GUI**: The desktop application's GUI is implemented using Jetpack Compose, providing a modern and responsive user interface.
- **Connection**: The connection between the desktop app and the website or backend is managed using the OkHttp library in Kotlin, ensuring efficient and reliable HTTP communication.
- **Scraping**: skrape{it} - Used to scrape air quality and pollen data.

### Domain-Specific Language

# Installation Guide

# Installation Guide

To set up LeafLink on your local machine, follow these steps:

## Prerequisites

Ensure you have the following installed:
- Node.js and npm
- MongoDB
- Java Development Kit (JDK) for running Kotlin

### Backend Setup

1. **Clone the repository:**
   ```sh
   git clone https://github.com/yourusername/leaflink.git
   cd leaflink/backend

2. **Install dependencies:**
   ```sh
   npm install
3. **Set up environment variables:**
   Create a .env file in the backend directory and add your configuration:
   ```sh
    PORT=5000
    MONGODB_URI=your_mongodb_uri
4. **Start the backend server:**
    npm start

### Frontend setup

1. **Navigate to the frontend directory:**
      ```sh
      cd ../frontend
2. **Install dependencies:**
   ```sh
   npm install
3. **Start the backend server:**
    npm run dev

### Database Manager App Setup

1. **Navigate to the database-manager directory:**
   ```sh
   cd ../database-manager

2. **Build the Kotlin desktop application:**
   ```sh
   ./gradlew build

3. **Run the application:**
    ```sh
    ./gradlew run