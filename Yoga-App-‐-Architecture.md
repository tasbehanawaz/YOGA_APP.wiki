### **Backend Architecture**

The backend architecture diagram outlines the structure and workflow of a Yoga application, focusing on how user interactions with the frontend (built in React) are handled by the backend (using PHP) and how data is managed and processed. Below is a detailed diagram and explanation of the components and their interactions:

<img width="1039" alt="Screenshot 2024-08-27 at 5 05 40 PM" src="https://github.com/user-attachments/assets/dcb780bf-ae80-4b45-b34a-fc06bc8803ef">


## **1. User Interaction**
- **User Interaction**: The process begins with the user interacting with the frontend of the application, typically through a web interface built using React. Users can perform actions such as selecting yoga poses, creating sequences, or saving their preferences.

## **2. Frontend (React)**
- **Frontend React**: This module represents the user interface where all user actions are initiated. It sends requests to the backend server based on the user's interactions. The frontend can make both `POST` and `GET` requests to the server, depending on the action the user performs (e.g., saving a pose, generating a video).

## **3. Backend Communication**
- **PHP Server Interaction**: The PHP server is the backend component that processes requests coming from the frontend. It can handle various requests such as fetching data, saving user input, or interacting with external APIs. Once the server processes the request, it sends a response back to the frontend, completing the user’s action.

## **4. Yoga App Server**
- **Yoga App Server**: This server component runs the PHP backend. It acts as the central hub that manages all backend logic, processes user requests, and coordinates with different services and modules to fulfil these requests.

## **5. Backend (PHP)**
- **Backend (PHP)**: The core of the backend, written in PHP, handles all the critical functions, including connecting to the database, interacting with external APIs, and managing business logic. The backend uses different APIs and services to fulfill user requests and processes data accordingly.
  - **API Interaction**: The backend can make HTTP requests to external services or APIs using methods such as `GET` or `POST`. It can also handle classification algorithms for categorizing yoga poses and can use services like OpenAI to generate text or voice instructions.

## **6. External APIs**
- **External Yoga Poses API**: This API is called by the backend to fetch yoga poses data. The API returns data about various yoga poses, which the backend uses to build sequences or provide information to the frontend.
- **Text to Voice API**: This API is used to generate voice instructions for the yoga poses. The backend sends requests to this API, which generates audio files that can be added to the video sequences.
- **Classifying Yoga Poses API**: The backend uses this API to classify yoga poses based on difficulty or other criteria. The API processes the poses and returns classifications that are used by the application to filter and display poses to the user.

## **7. Video Generation**
- **Video Generation Module**: This service is responsible for generating yoga videos based on selected poses. The backend sends poses and associated audio files to this module. The module uses FFmpeg to combine the poses into video frames, adding audio files for selected poses, and then generates the final video. These videos can be stored in the database for future retrieval.

## **8. Session Management**
- **Session Cookies**: The backend generates session tokens when a user logs in or performs certain actions. These session cookies are used to maintain the user session across different interactions with the app, ensuring that the user’s data and preferences are saved and available throughout their session.

## **9. SQL Database**
- **SQL Database**: The SQL database stores all the critical data for the application, including:
  - **User Credentials**: Stores user information such as usernames, emails, passwords, and IDs.
  - **Yoga Poses**: Detailed information about various yoga poses, including classifications by difficulty level.
  - **Video Sessions**: Stores generated video sequences, allowing users to access or retrieve them later.
  - **Yoga Sequences and Pose Audios**: Stores custom sequences created by users and the associated audio files.

## **10. Type of Data Storage**
- **Type of Data Storage Module**: This service or module manages the storage of different types of data within the SQL database. It organises and categorises data such as yoga poses, user credentials, video sessions, and audio files, ensuring that data is efficiently stored and easily retrievable.

## **11. Data Flow**
- **Data Flow and Interaction**: 
  - The backend (PHP) interacts with the SQL database through PDO (PHP Data Objects) configuration, allowing it to send and retrieve data efficiently.
  - User-generated data (such as selected poses or saved sequences) is sent from the frontend to the backend, where it is processed and then stored in the SQL database.
  - Generated videos and audio files are created by the video generation module and stored in the SQL database for later retrieval.

## **12. Frontend and Backend Integration**
- **Frontend Data Storing to Database by Users**: Data created or modified by the user on the frontend is sent to the backend, processed, and then stored in the database. This ensures that user data, such as saved yoga poses, video sequences, or preferences, is persistent across sessions.

## **13. API Data Storing in Database**
- **API Data Storing**: Data retrieved from external APIs (e.g., yoga poses from the External Yoga Poses API) is processed by the backend and stored in the SQL database. This allows the application to have up-to-date information about yoga poses and to offer users a rich set of options when creating sequences or learning poses.



## Frontend Architecture


Frontend Architecture Overview:
The frontend is the user-facing part of the Yoga App. It is built using React, managing user interactions such as browsing yoga poses, creating sequences, saving preferences, and viewing progress. The frontend communicates with the backend (via API requests) and external services (e.g., for authentication or video streaming). It handles state management, user authentication, and rendering the UI based on data fetched from the backend.




### Frontend Architecture Based on Technologies Used

```mermaid
graph TD;
    A[User Interface] -->|Interacts with| B[React JS];
    B -->|Manages| C[State];
    B -->|Renders| D[Components];
    D -->|Styled by| E[Tailwind CSS];
    B -->|Fetches Data via| F[Axios];
    F -->|Integrates with| G[Yoga API];
    C -->|Handles| H[User Actions];
    F -->|Interacts with| I[Backend API];
    I -->|Processes Requests in| J[PHP];
    J -->|Queries| K[MySQL Database];
    I -->|Returns Data to| B;

```


### Breakdown

**1. User Interaction**:
User Interaction: Users interact with the UI by performing actions like selecting poses, saving sequences, generating yoga videos, practicing yoga poses timed or viewing their profile etc. These interactions initiate API requests to the backend.

**2. Frontend (React)**:
React App: The React frontend is responsible for rendering the user interface, handling navigation, and managing state. It sends GET or POST requests to the backend depending on the action being performed (e.g., retrieving yoga poses or saving progress).

**3. State Management (useAuth and authContext)**:
State Management: The global state of the application is handled using useAuth and authContext, allowing data (like selected poses, user progress, and generated sequences) to be shared across components.

**4. Routing & Navigation**:
React Router: Manages transitions between different pages in the app, such as navigating from the home page to the generate page or the profile page.

**5. API Communication (Axios)**:
Axios: Handles all HTTP requests to the backend. Depending on the user's action, Axios sends requests to the backend to fetch data (yoga poses, progress) or perform actions (save sequence, generate videos).

**6. Custom Authentication (authContext/php)**:
Authentication: For secure user login and session management, the frontend uses custom Authentication to handle user authentication and store tokens. for frontend authContext and backend PHP.

**7. Video Generation Module**:
Video Generation: This service is responsible for generating yoga videos based on the selected or random poses. The backend sends the random or selected poses along with audio instructions to this module.

**FFmpeg Library**: The FFmpeg library is used to create video sequences from the selected or random yoga poses. It adds the poses to video frames, combines them with audio instructions, and creates the final video.

**8. Frontend-to-Backend Communication**:
The frontend interacts with the PHP backend by sending API requests (via Axios) and receiving data responses (such as yoga pose data, user progress, and generated videos).

**9. Session Management**:
Session Tokens: Once authenticated, session tokens or cookies are used to maintain the user’s session during their interactions.

### Video Generation Module

```mermaid
graph TD;
    subgraph Video_Generation
        Q[Video Generation Module] -->|Interacts with| V[FFmpeg Library]
        V -->|Generates| W[Yoga Videos]
    end

    subgraph Backend_Communication
        R[Backend PHP] -->|Processes API Requests| Q
        R -->|Returns Data to| G[Frontend React]
    end
```

The backend architecture ensures a robust flow of data between the frontend and backend, enabling a smooth user experience in interacting with the Yoga application. The backend handles all the heavy lifting, such as data processing, API interactions, and database management, while the frontend provides an interactive interface for users to engage with the application. The modular design with distinct services like video generation and data storage ensures scalability and maintainability of the application.


