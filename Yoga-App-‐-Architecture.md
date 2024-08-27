**Backend Architecture**

The backend architecture diagram outlines the structure and workflow of a Yoga application, focusing on how user interactions with the frontend (built in React) are handled by the backend (using PHP) and how data is managed and processed. Below is a detailed diagram and explanation of the components and their interactions:

<img width="1039" alt="Screenshot 2024-08-27 at 5 05 40 PM" src="https://github.com/user-attachments/assets/dcb780bf-ae80-4b45-b34a-fc06bc8803ef">


### **1. User Interaction**
- **User Interaction**: The process begins with the user interacting with the frontend of the application, typically through a web interface built using React. Users can perform actions such as selecting yoga poses, creating sequences, or saving their preferences.

### **2. Frontend (React)**
- **Frontend React**: This module represents the user interface where all user actions are initiated. It sends requests to the backend server based on the user's interactions. The frontend can make both `POST` and `GET` requests to the server, depending on the action the user performs (e.g., saving a pose, generating a video).

### **3. Backend Communication**
- **PHP Server Interaction**: The PHP server is the backend component that processes requests coming from the frontend. It can handle various requests such as fetching data, saving user input, or interacting with external APIs. Once the server processes the request, it sends a response back to the frontend, completing the user’s action.

### **4. Yoga App Server**
- **Yoga App Server**: This server component runs the PHP backend. It acts as the central hub that manages all backend logic, processes user requests, and coordinates with different services and modules to fulfil these requests.

### **5. Backend (PHP)**
- **Backend (PHP)**: The core of the backend, written in PHP, handles all the critical functions, including connecting to the database, interacting with external APIs, and managing business logic. The backend uses different APIs and services to fulfill user requests and processes data accordingly.
  - **API Interaction**: The backend can make HTTP requests to external services or APIs using methods such as `GET` or `POST`. It can also handle classification algorithms for categorizing yoga poses and can use services like OpenAI to generate text or voice instructions.

### **6. External APIs**
- **External Yoga Poses API**: This API is called by the backend to fetch yoga poses data. The API returns data about various yoga poses, which the backend uses to build sequences or provide information to the frontend.
- **Text to Voice API**: This API is used to generate voice instructions for the yoga poses. The backend sends requests to this API, which generates audio files that can be added to the video sequences.
- **Classifying Yoga Poses API**: The backend uses this API to classify yoga poses based on difficulty or other criteria. The API processes the poses and returns classifications that are used by the application to filter and display poses to the user.

### **7. Video Generation**
- **Video Generation Module**: This service is responsible for generating yoga videos based on selected poses. The backend sends poses and associated audio files to this module. The module uses FFmpeg to combine the poses into video frames, adding audio files for selected poses, and then generates the final video. These videos can be stored in the database for future retrieval.

### **8. Session Management**
- **Session Cookies**: The backend generates session tokens when a user logs in or performs certain actions. These session cookies are used to maintain the user session across different interactions with the app, ensuring that the user’s data and preferences are saved and available throughout their session.

### **9. SQL Database**
- **SQL Database**: The SQL database stores all the critical data for the application, including:
  - **User Credentials**: Stores user information such as usernames, emails, passwords, and IDs.
  - **Yoga Poses**: Detailed information about various yoga poses, including classifications by difficulty level.
  - **Video Sessions**: Stores generated video sequences, allowing users to access or retrieve them later.
  - **Yoga Sequences and Pose Audios**: Stores custom sequences created by users and the associated audio files.

### **10. Type of Data Storage**
- **Type of Data Storage Module**: This service or module manages the storage of different types of data within the SQL database. It organises and categorises data such as yoga poses, user credentials, video sessions, and audio files, ensuring that data is efficiently stored and easily retrievable.

### **11. Data Flow**
- **Data Flow and Interaction**: 
  - The backend (PHP) interacts with the SQL database through PDO (PHP Data Objects) configuration, allowing it to send and retrieve data efficiently.
  - User-generated data (such as selected poses or saved sequences) is sent from the frontend to the backend, where it is processed and then stored in the SQL database.
  - Generated videos and audio files are created by the video generation module and stored in the SQL database for later retrieval.

### **12. Frontend and Backend Integration**
- **Frontend Data Storing to Database by Users**: Data created or modified by the user on the frontend is sent to the backend, processed, and then stored in the database. This ensures that user data, such as saved yoga poses, video sequences, or preferences, is persistent across sessions.

### **13. API Data Storing in Database**
- **API Data Storing**: Data retrieved from external APIs (e.g., yoga poses from the External Yoga Poses API) is processed by the backend and stored in the SQL database. This allows the application to have up-to-date information about yoga poses and to offer users a rich set of options when creating sequences or learning poses.



Frontend Architecture


Overview
The front-end of the Yoga App is designed to deliver an intuitive and engaging experience for both guest and logged-in users. The architecture allows users to explore yoga poses, generate custom sequences, track their progress, and stream yoga videos.

For guest users, limited access is provided to try out features like the Generate Page, which showcases yoga poses and offers the ability to create sequences. For logged-in users, full access is unlocked, including saving sequences, tracking progress, and generating custom yoga videos.

Technology Stack
The Yoga App leverages the following technologies to deliver a modern, responsive, and scalable user experience:

React/React Native: Core frameworks for building web and mobile versions of the Yoga App.
Redux/Context API: For state management across different components, ensuring consistent data flow (e.g., user progress and selected yoga poses).
Axios: Used to handle HTTP requests to the back-end for fetching data like yoga poses, user progress, and video streams.
React Router (for Web) / React Navigation (for Mobile): Manages app navigation, allowing smooth transitions between pages/screens such as the Home Page, Generate Page, and Profile Page.
Material-UI / Native UI Components: Provides a clean, responsive design framework, enhancing user experience across all devices.
Architecture Overview
The front-end of the Yoga App is structured into multiple layers and components to maintain modularity and ease of scaling. These components work together to offer a personalized, seamless experience for both guest and logged-in users.


![image](https://github.com/user-attachments/assets/b6abb869-1f35-4284-b482-0776201d94f5)


1. Presentation Layer (UI Components)
This layer handles the visual elements that the users interact with and is divided into the following core components:

Home Page/Dashboard:

For guest users, this page serves as the Generate Page, allowing users to explore yoga poses and create custom sequences. They are prompted to sign up to save sequences or access additional features.
For logged-in users, this page displays a comprehensive dashboard showing the user’s progress, upcoming yoga classes, recommended content, and quick access to the Generate Page for creating sequences.
Profile Page:

Available only to logged-in users, this page includes a Progress Tracker, which helps users monitor their yoga performance, track completed classes, maintain daily streaks, and view achievements. This is the central page for reviewing activity and progress.
Generate Page:

Accessible to both guest and logged-in users, this page allows users to browse through various yoga poses and apply filters like difficulty, focus area, and duration. Guest users can preview sequences but need to sign up to save them. Logged-in users can save their sequences and generate yoga videos.
Video Player Component:

This component enables users to follow along with yoga sessions via video. The video player integrates with third-party services like YouTube or Vimeo to stream high-quality content.
2. Application Logic Layer
This layer manages the app’s functionality and interactions between the UI and the back-end services:

State Management:

The application state is centrally managed using Redux or Context API, ensuring consistent data flow across components such as the Home Page, Generate Page, and Profile Page.
Routing and Navigation:

React Router (for web) and React Navigation (for mobile) handle transitions between different pages, such as moving from the Generate Page to the Profile Page or the Home Page.
Error Handling & Forms:

The app manages API errors and form submissions (e.g., when saving sequences or logging in). This ensures users are informed of issues and can take corrective actions.
3. Data Access Layer (API Communication)
This layer manages all communication between the front-end and back-end services to fetch or update data in real time:

Axios: Used for HTTP requests to retrieve and send data. For instance, Axios fetches the list of yoga poses on the Generate Page or updates user progress after a class.

API Endpoints:

GET /poses: Fetches yoga poses displayed on the Generate Page.
POST /progress: Updates user progress when they complete a yoga session.
GET /user: Retrieves user profile details for display on the Profile Page.
4. Third-Party Services
Several external services are integrated to deliver key functionalities:

Video Streaming (YouTube/Vimeo): The Video Player relies on these services to deliver yoga videos, ensuring seamless streaming without hosting the content locally.
Authentication (Firebase/Auth0): Manages user registration, login, and session management.
Push Notifications (FCM): Sends reminders to users about upcoming classes or encourages them to maintain daily streaks.
Front-End Flow
User Interaction: Users interact with components like the Generate Page, Profile Page, or Video Player.
State Management: The application’s global state is updated via Redux or Context API, ensuring consistent data flow across the app.
API Requests: Axios handles requests to the back-end for data like yoga poses and user progress.
Response Handling: Data fetched from the back-end updates the UI, such as displaying user progress on the Profile Page.
Front-End Architectural Diagram
Here’s a diagram representing the architecture of the front-end:


┌───────────────────────────────────────────────┐
│               User Interface (UI)              │
│ ┌─────────────────┐ ┌────────────────────────┐ │
│ │ Home Page       │ │ Profile Page (Progress)│ │
│ │ (Guest/Logged)  │ │ (Logged-in Users)      │ │
│ └─────────────────┘ └────────────────────────┘ │
│ ┌─────────────────┐ ┌────────────────────────┐ │
│ │ Generate Page    │ │ Video Player Component │ │
│ │ (Pose Filters)   │ │                        │ │
│ └─────────────────┘ └────────────────────────┘ │
└───────────────────────────────────────────────┘
                     ▲
                     │
┌────────────────────┴─────────────────────────┐
│           Application Logic Layer             │
│ ┌────────────────┐  ┌───────────────────────┐│
│ │ State Mgmt     │  │ Routing/Navigation    ││
│ │ (Redux/Context)│  │ (React Router/Navig.) ││
│ └────────────────┘  └───────────────────────┘│
│ ┌────────────────────┐  ┌───────────────────┐│
│ │ Error Handling/Forms│  │ Custom Hooks      ││
│ └────────────────────┘  └───────────────────┘│
└───────────────────────────────────────────────┘
                     ▲
                     │
┌────────────────────┴─────────────────────────┐
│        Data Access & Service Layer            │
│ ┌───────────────┐ ┌─────────────────────────┐│
│ │ API Requests  │ │ Authentication Service  ││
│ │ (Axios)       │ │ (Firebase/Auth0)         ││
│ └───────────────┘ └─────────────────────────┘│
│ ┌───────────────┐ ┌─────────────────────────┐│
│ │ Video Service │ │ Push Notifications      ││
│ │ (YouTube/Vimeo)│ │ (FCM)                  ││
│ └───────────────┘ └─────────────────────────┘│
└───────────────────────────────────────────────┘



Conclusion
The Yoga App front-end is structured to provide a user-friendly experience that caters to both guest and logged-in users. Guests can explore yoga poses and create sequences, while logged-in users have access to additional features like saving sequences, tracking progress, and generating yoga videos. The modular architecture ensures scalability and maintainability, supporting future feature enhancements.

The backend architecture ensures a robust flow of data between the frontend and backend, enabling a smooth user experience in interacting with the Yoga application. The backend handles all the heavy lifting, such as data processing, API interactions, and database management, while the frontend provides an interactive interface for users to engage with the application. The modular design with distinct services like video generation and data storage ensures scalability and maintainability of the application.


