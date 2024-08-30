

### Welcome to the Yoga_App User Guide! 


## Installation Guide for Yoga App

This guide will walk you through the steps required to set up the project on your local machine, including both the frontend and backend components. Follow the instructions carefully to ensure a smooth installation.

## 1. Clone the Repository

The first step is to clone the project repository to your local machine. Open your terminal and run the following command:

### Steps:

* **Open your terminal** and run the following command:

  git clone https://github.com/tasbehanawaz/YOGA_APP.git

* **Package required to run the application**

  node modules - by doing "npm install"

  VITE to run the frontend application - by doing npm install --save-dev vite (must be installed inside the frontend directory)

* ### Navigate to the Yoga_App directory:

  cd Yoga_App

* **Open the terminal** and run the following command to start the backend server:

 php -S localhost:8001 -t backend  

* **Open the new terminal** and Navigate using the following command:

  cd frontend

  npm run dev

Follow the provided link. The frontend application runs at http://localhost:5173/. Backend runs at localhost:8001

## 2. Setting Up the Frontend

The frontend of the Yoga App is built using modern web technologies like React.js. To get the frontend up and running, you need to install the necessary dependencies and start the development server.

### Steps:

1. ### Navigate to the frontend directory:

  cd frontend/

* This directory contains all the files and dependencies needed for the frontend part of the application.

2. ### Install the dependencies:

* Before running the frontend, you need to install the required packages. Run the following command:

 npm install

* This command will read the **package.json** file and install all the dependencies listed in it. This may take a few minutes depending on your internet connection.

3. ### Start the development server:

* After the installation is complete, you can start the frontend server by running:

 npm run dev

* This command will start a development server, usually on **'http://localhost:3000'**, where you can view the frontend of the Yoga App.


## 3. Setting Up the Backend

The backend of the Yoga App is powered by PHP. It handles the server-side logic and provides the necessary APIs for the frontend.

### Steps:

1.  Navigate back to the root directory:

* If you are still in the '**frontend**' directory, navigate back to the root directory where the backend files are located:

2. ### Start the PHP built-in server:

* To run the backend, use PHP's built-in server. Run the following command:

php -S localhost:8001 -t backend

* Here's what this command does:

* **'php -S localhost:8001'** : Starts a PHP server on **'localhost'** (your local machine) and listens on port **'8001'**.

* **'-t backend'**: Specifies the directory where the backend files are located.

## 4. Accessing the Application

Now that both the frontend and backend are running, you can access the Yoga App in your web browser.

* Frontend: Open your browser and navigate to **'http://localhost:3000'**.

* Backend: The backend API can be accessed at **'http://localhost:8001'**.

Make sure that both the frontend and backend servers are running simultaneously to ensure the app functions correctly.

## 5. Additional Guide 

* If you encounter any issues with ports (e.g., the port is already in use), you can change the port numbers in the commands to something else (e.g., **'localhost:3001'** for the frontend and **'localhost:8002'** for the backend).

* Ensure that you have Node.js and PHP installed on your system. The required version of Node.js can typically be found in the **'package.json' ** file under **'engines'**.


## User App Guide 


This guide will walk you through the key features of the app, ensuring you can make the most of your yoga practice. Whether you're a guest trying out the app for the first time, or a registered user with full access, this guide covers everything you need to know.


## 1. Getting Started

When you first visit Yoga_App, you'll land on the Home Page, where you can explore the app's features. Users can try out a limited version of the app before signing up or logging in.

* Guest Users: You can try the Generate feature to create a yoga sequence, but saving sequences and videos requires registration.

* Logged-In Users: Once you log in or sign up, you can unlock full access to saving poses, tracking progress, and more.

Navigation Bar (Visible for all users):

Home
Categories
Generate
Saved (Logged-in only)
Profile (Logged-in only)

## 2. Exploring the Generate Feature as a Guest

As a guest user, you can try out the Generate feature on the home page to see how Yoga_App works before signing up. Here’s how to use it:

### How It Works:

* Go to the Generate Section: Click on the Generate tab in the navigation bar.

* Select Poses: Browse through the yoga poses provided. You can select a few poses to create a sequence.


* Try Out the Sequence: After selecting your poses, you can see a preview of your sequence. However, as a guest, you won’t be able to save it.

* Prompt to Sign Up: If you want to save your sequence, a prompt will suggest signing up or logging in to save your work.

Example Prompt:
“Liked this sequence? Sign up now to save and track your progress!”

## 3. Accessing Full Features as a Logged-In User
Once you’ve signed up or logged in, you’ll gain full access to the following additional features:

* Saved Poses and Videos: Access and manage all your saved yoga poses and generated videos.

* Profile: Track your progress and view detailed activity statistics.

## 4. Creating Custom Yoga Sequences
Creating a custom yoga sequence allows you to tailor a yoga session to your personal needs. This feature is available for both guests and logged-in users, though saving the sequence requires login.

### Steps to Create a Custom Sequence:

* Go to the Generate Page: From the navigation bar, click on the Generate tab.

* Select Your Poses: Browse the available poses and add them to your sequence by clicking Add to Sequence.


* Arrange the Sequence: Once you’ve added your poses, rearrange the order by dragging and dropping them.

* Save the Sequence (Logged-in Users Only): Logged-in users can name and save the sequence for future use. Guest users will be prompted to sign up to save the sequence.

## 5. Saving Favorite Yoga Poses

* As a logged-in user, you can save your favorite poses for quick access. Here’s how to do it:

### Steps to Save Poses:
* Browse Poses: Navigate to the Categories section.

* Save a Pose: Click the Save Pose button under any pose to add it to your favorites list.


* Access Saved Poses: Go to the Saved tab in the navigation bar to view all your saved poses.

## 6. Generating Yoga Videos

* Logged-in users can generate video sequences from their selected poses. This feature allows you to follow along with the sequence using video and audio instructions.

### Steps to Generate a Video:
* Select Poses: Go to the Generate section and choose poses for your video sequence.

* Generate the Video: Once you’ve selected your poses, click Generate Video.


* Play and Save: Logged-in users can save the video for future use or play it directly from the app.

## 7. Tracking Your Yoga Practice

* Yoga_App helps you stay consistent and motivated by tracking your yoga sessions.

### Steps to Track Your Progress:

* Log Sessions: After completing a session, log your progress in the Profile section.

* View Your Stats: Navigate to your Profile to view your activity history, including the number of sessions completed, time spent, and poses practiced.


## 8. Searching for Yoga Poses

* Searching for specific poses by name is easy with Yoga_App’s search functionality.

### Steps to Search for Poses:
* Go to Categories: Navigate to the Categories page from the navigation bar.

* Use the Search Bar: Enter the name of the pose you’re looking for in the search bar. Suggestions will appear as you type.


## 9. Navigation and Accessibility

* Yoga_App is designed to be easy to navigate and fully accessible for all users.

### Key Features:

* Navigation Bar: Access to key sections of the app is always available at the top of the screen, including Home, Categories, Generate, Saved (logged-in users), and Profile (logged-in users).

* Accessibility: The app supports keyboard navigation and is designed with high-contrast text for easy readability.

## 10. Filtering Yoga Poses

* To make it easier to find the right poses, Yoga_App provides advanced filtering options based on difficulty level, focus area, and age range.

### Steps to Filter Poses:

* Go to the Generate Page: Click on Generate from the navigation bar.

### Use the Filter Options: On the right-hand side, you’ll see filter options for:

* Age Range

* Difficulty Level (Beginner, Intermediate, Advanced)

* Focus Area (Core, Flexibility, Balance, Strength)

### Apply Filters: 

* Select the desired filters and click Apply Filters to see the filtered poses. 

* Logged-in users can also save a sequence after filtering.

Yoga_App offers a comprehensive platform for both guest and registered users. Guests can try the basic features, like generating yoga sequences, while registered users can access the full suite of features, including saving poses, tracking progress, and generating video sequences. 


## Conclusion 

This user guide offers clear and detailed instructions for both the installation process and a comprehensive app walkthrough, enabling users to effectively navigate the app and make full use of its features.




