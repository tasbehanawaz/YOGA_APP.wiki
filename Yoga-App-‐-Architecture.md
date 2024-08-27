Backend Architecture



Frontend Architecture

Front-End Architecture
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

scss
Copy code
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




