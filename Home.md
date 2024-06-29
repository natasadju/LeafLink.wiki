# Welcome to LeafLink Wiki

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation Guide](#installation-guide)
- [Usage Instructions](#usage-instructions)
- [Contact](#contact)

# Project Overview

**LeafLink** is an innovative platform designed to enhance community engagement and environmental awareness by facilitating participation in green activities in Maribor. The platform serves as a bridge, connecting individuals with opportunities to contribute positively to their local environment through various activities.

## Core Features

### Event Discovery and Participation
- **Comprehensive Listings**: LeafLink provides a detailed listing of environmental events, including park clean-ups, tree planting, and other conservation activities.
- **Easy Registration**: Users can sign up or express interest in events directly through the platform, equipped with detailed descriptions and location data.

### Air Quality Monitoring
- **Real-Time Meter**: The platform features a real-time air quality meter that tracks pollution levels and pollen counts.
- **Informed Decisions**: This tool helps users make informed decisions about their outdoor activities, ensuring optimal times for participation or enjoyment of the outdoors.

## Technology Stack

### Backend
- **Data Management**: Handles complex processes including user registrations, event management, and integration of real-time environmental data.

### Frontend
- **User Experience**: Designed for ease of use, providing a responsive interface that allows seamless interaction across various devices.

### Scrapper
- **Data Aggregation**: Crucial for gathering environmental data from multiple online sources, ensuring accuracy and timeliness in air quality and pollen level information.

## Deployment and Operations

- **Containerization**: Utilizes Docker for easy deployment and scalability.
- **DevOps Practices**: Supports robust practices including automated testing and continuous integration to maintain high-quality standards and system reliability.

## Conclusion

**Empowering the Community**: LeafLink aims to empower the citizens of Maribor by providing a tool that not only facilitates engagement in environmental activities but also promotes a healthier, more sustainable lifestyle through informed decision-making.
**Tool for Advocacy**: With its integration of event management and environmental health metrics, LeafLink positions itself as a pivotal tool for community-driven environmental advocacy.

[Try LeafLink yourself](http://172.211.85.100:5173/).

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

6. **Web Accessibility**
   - **Web Access**: The site can be accessed through the web due to Azure hosting.

7. **Continuous Integration**
   - **CI/CD**: Continuous integration with GitHub Workflow ensures that Docker images are built on every commit to the main branch.

# Technologies Used

- **Project Management**: Jira
- **Version Control**: GitHub
- **Hosting**: Azure
- **Containerization**: Docker, DockerHub
- **CI/CD**: GitHub Workflow

### Website
- **Frontend**: React + Vite
- **Backend**: Express + Node.js
- **Database**: MongoDB

### Database Manager App
- **GUI**: The desktop application's GUI is implemented using Jetpack Compose, providing a modern and responsive user interface.
- **Connection**: The connection between the desktop app and the website or backend is managed using the OkHttp library in Kotlin, ensuring efficient and reliable HTTP communication.
- **Scraping**: skrape{it} - Used to scrape air quality and pollen data.

### Domain-Specific Language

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
   git clone https://github.com/natasadju/LeafLink.git
   cd LeafLink/backend

2. **Install dependencies:**
   ```sh
   npm install
3. **Set up environment variables:**
   Create a .env file in the backend directory and add your configuration:
   ```sh
    PORT=5000
    MONGODB_URI=your_mongodb_uri
4. **Start the backend server:**
   ```sh
    npm start

### Frontend setup

1. **Navigate to the frontend directory:**
      ```sh
      cd ../frontend
2. **Install dependencies:**
   ```sh
   npm install
3. **Start the backend server:**
   ```sh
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


# Usage Instructions

# Contact

If you have any questions, feedback, or need assistance, please feel free to reach out to us. We're here to help!

## Contact Information

*Emails:* 
- **Nataša Đurić:** [natasa.djuric@student.um.si](mailto:natasa.djuric@student.um.si)

- **Gligor Gligorov:** [gligor.gligorov@student.um.si](mailto:gligor.gligorov@student.um.si)

- **Teodora Zečević:** [teodora.zecevic@student.um.si](mailto:teodora.zecevic@student.um.si)

We strive to respond to all inquiries within 24 hours during business days. Thank you for your patience and understanding.

---
