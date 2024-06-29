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
3. **Start the frontend server:**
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

### Domain Specific Language

1. **Navigate to the LeafDSL directory:**
   ```sh
   cd ../LeafDSL

2. **Build the Kotlin desktop application:**
   ```sh
   ./gradlew build

3. **Run the application:**
    ```sh
    ./gradlew run
