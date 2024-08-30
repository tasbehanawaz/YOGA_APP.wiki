







## User Acceptance Testing (UAT) 

### Overview

User Acceptance Testing (UAT) is the process of verifying that the Yoga_App meets user requirements and works as expected in real-world scenarios. This testing phase ensures that the application is ready for deployment and satisfies the user stories defined during the project planning.


## Test Scenarios and Results

### Scenario 1: Exploring the Generate Feature as a Guest

* Test Case ID: TC01
* Test Steps:
    1. On the homepage, click the "Generate a Sequence" button below the carousel section.
    2. Verify that the user is directed to the Generate page.
    3. Select poses from the available options, ensuring the selected poses are highlighted.
    4. Apply filters to narrow down the poses by age ,difficulty level and focus area.
    5. Generate a random sequence by clicking the "Generate Random Session" button.
    6. Attempt to save the sequence and note the sign-up prompt.
* Expected Outcome: The guest user is able to generate a sequence by selecting and filtering poses. Highlighted poses are correctly displayed, and the user is prompted to sign up when attempting to save the sequence.
* Actual Outcome:
    * Positive: The "Generate a Sequence" button successfully directed users to the Generate page. Poses were correctly highlighted when selected, and the filtering functioned as expected. The random session generation also worked well.
    * Issue: A critical issue was found where the sign-up prompt did not always appear when the guest user attempted to save the sequence to profile instead a message pop of ‘saved to profile’ appeared. This left the user confused as they don’t have the option to view the profile page.

Tester Feedback:
* What They Liked: "I liked how easy it was to start generating a sequence without signing up. The filtering options were clear and effective."
* What They Could Do: "I could easily pick poses and see them highlighted, which helped me track what I selected."
* What They Couldn’t Do: "I couldn’t save my sequence because the sign-up prompt didn’t always show up, which was confusing."
* Suggested Improvements: "It would be great if the app clearly indicated when I need to sign up to save my work, and maybe even offer a preview of the saved sequences before prompting."
 
Issue Classification: Critical
    * Description: The sign-up prompt for guest users did not appear when attempting to save a sequence to the profile.
    * Recommendation: Ensure the sign-up prompt is triggered reliably whenever a guest user attempts to save a sequence.
* Issue Status: Critical
* Issue Resolved: [Yes/No]
* Date: [Insert Date]


## Scenario 2: Accessing Full Features as a Logged-In User
* Test Case ID: TC02
* Test Steps:
    1. Log in with a registered account.
    2. Access the "Saved" tab to view any previously saved poses and videos.
    3. Navigate to the "Profile" section to check the user’s activity history.
* Expected Outcome: The logged-in user should have full access to the Saved tab and Profile section, displaying previously saved poses, videos, and activity history.
* Actual Outcome:
    * Positive: Logged-in users successfully accessed their saved poses and videos. The Profile section accurately displayed user activity history.
    * Feedback: Users suggested adding a feature to sort or filter saved poses and videos by date or category for easier navigation.
* Issue Classification: Suggestion
    * Description: Users would benefit from additional sorting and filtering options in the Saved tab.
    * Recommendation: Implement sorting and filtering functionalities in the Saved tab for better organization of saved content.
Tester Feedback:
* What They Liked: "I liked that I could easily access all my saved poses and videos. It was nice to see my activity history too."
* What They Could Do: "I could quickly find the sequences I saved and check my progress."
* What They Couldn’t Do: "There wasn’t a way to sort my saved items, which made it a bit harder to find specific sequences."
* Suggested Improvements: "It would be useful to have a sorting feature in the Saved tab, so I can organize my poses and videos by date or type."
 
* Issue Status: Suggestion
* Issue Resolved: [Yes/No]
* Date: [Insert Date]
 

## Scenario 4: Saving Favorite Yoga Poses
* Test Case ID: TC04
* Test Steps:
    1. Navigate to the Categories section.
    2. Click the "Save Pose" button under any pose.
    3. Go to the Saved tab or Profile page to view saved poses.
    4. Use the search bar in the Profile page to find specific saved poses.
* Expected Outcome: The selected poses should be saved and accessible from the Saved tab or Profile page. The search function should accurately return results.
* Actual Outcome:
    * Positive: Poses were successfully saved and displayed in the Saved tab. The search bar functioned well, returning accurate results for saved poses.
Tester Feedback:
* What They Liked: "It was great to be able to save my favorite poses and easily find them later."
* What They Could Do: "I could search for saved poses without any problems, which made it easy to find what I needed and confirmation of pose being saved was nice."
* Issue Status: Suggestion
* Issue Resolved: [Yes/No]
* Date: [Insert Date]
 

## Test Scenario 5: Viewing Yoga Pose Details
* Test Case ID: BS12
* Objective: To ensure that users can view detailed information about a specific yoga pose.
* Test Steps:
    1. Navigate to the Categories page.
    2. Select a yoga pose from the list.
    3. Verify that the details of the pose, including name, description, benefits, and images, are displayed correctly.
    4. Check if the information is complete and visually clear.
* Expected Outcome: The pose details should be displayed accurately and clearly, with all relevant information accessible.
* Actual Outcome:
    * Positive: Pose details were displayed correctly, with clear and informative descriptions and images.
    * Issue: No major issues were identified, but some users suggested adding a short video demonstration of the pose.
* Issue Classification: Suggestion
    * Description: Users wanted a short video demonstration of each pose to help them better understand how to perform it.
    * Recommendation: Consider adding a video demonstration feature to complement the text and image descriptions.
 
 
Tester Feedback:
* What They Liked: "The descriptions were very detailed, and the images were clear."
* What They Could Do: "I could easily find out more about each pose, including its benefits."
* What They Couldn’t Do: "There wasn’t a video demonstration, which would have been helpful."
* Suggested Improvements: "Adding a short video to demonstrate each pose would make the descriptions even better."
 
* Issue Status: Suggestion
* Issue Resolved: [Yes/No]
* Date: [Insert Date]


## Test Scenario 6: Filtering Yoga Poses
* Test Case ID: BS08
* Objective: To verify that users can filter yoga poses by specific criteria.
* Test Steps:
    1. Navigate to the Generate page.
    2. Use the filter options to select criteria such as difficulty level (Beginner, Intermediate, Advanced), focus area (Core, Flexibility, Balance), or age range(18-25 - above 50).
    3. Apply the filters and verify that only the poses matching the selected criteria are displayed.
* Expected Outcome: The app should display only the poses that match the selected filters.
* Actual Outcome:
    * Positive: The filtering functionality worked correctly, with the appropriate poses displayed according to the selected criteria.

Tester Feedback:
* What They Liked: "The filters were very effective in narrowing down the poses to exactly what I was looking for."
* What They Could Do: "I could filter poses by difficulty and focus area, which made finding the right ones easier."

* Issue Status: Suggestion
* Issue Resolved: [Yes/No]
* Date: [Insert Date]


## Test Scenario 7: Logging In
* Test Case ID: BS02
* Objective: To ensure that an existing user can log in to their account.
* Test Steps:
    1. Navigate to the login page.
    2. Enter a valid email and password.
    3. Click the "Log In" button.
    4. Verify that the user is redirected to the home page or dashboard.
* Expected Outcome: The user should be able to log in successfully and be redirected to their account's main page.
* Actual Outcome:
    * Positive: Users were able to log in without any issues. The login process was quick, and users were correctly redirected to the dashboard.
    * Issue: Some users noted that the "Remember Me" option was not available.
* Issue Classification: Suggestion
    * Description: The absence of a "Remember Me" option meant users had to log in each time they accessed the app, which some found inconvenient.
    * Recommendation: Consider adding a "Remember Me" option on the login page to improve user convenience.
* Issue Status: Suggestion
* Issue Resolved: [Yes/No]
* Date: [Insert Date]
Tester Feedback:
* What They Liked: "Logging in was easy and didn’t take much time."
* What They Could Do: "I was able to access my account quickly after logging in."
* What They Couldn’t Do: "There was no 'Remember Me' option, so I had to log in every time I used the app."
* Suggested Improvements: "Adding a 'Remember Me' option would save time for users who frequently log in."

## Scenario 8: Tracking Your Yoga Practice
* Test Case ID: TC06
* Test Steps:
    1. Log sessions after completing a practice by marking the days in the Profile section ‘Your Yoga Streak’ and ‘Your Yoga Practice’.
    2. Review the number of sessions completed, time spent, and poses practiced in the Your Yoga Stats section.
    3. Start a new session from the Profile page.
* Expected Outcome: The app should accurately log sessions, display user stats, and allow users to start new sessions from the Profile page.
* Actual Outcome:
    * The logging of sessions and tracking of yoga stats didn’t work as expected.
    * Positive: Users found the visual representation of their progress motivating.
    * Feedback: Testers suggested adding more detailed analytics, such as progress over time or comparison with previous weeks, making sure the practice session is logging the poses attempted correctly.
* Issues
*  
Tester Feedback:
* What They Liked: "The visual stats were really motivating, and it was easy to log my sessions."
* What They Could Do: "I was able to practice yoga poses in the session and pause the timer when I wanted to."
* What They Couldn’t Do: "There weren’t any detailed comparisons or trends over time, which I would have liked to see." “ I couldn’t  track my practice history and see how often I’ve been using the app as data was projecting incorrectly ”
* Suggested Improvements: "Adding more detailed stats and comparisons, like how I’m improving over time, would make the tracking even more useful; make the data accurate."
Issue Resolved: [Yes/No]
Date: [Insert Date]
 


## Scenario 9: Generating Yoga Videos
* Test Case ID: TC05
* Test Steps:
    1. Select poses from the Generate section to create a video sequence.
    2. Alternatively, use the "Generate Random Session" button with or without filters.
    3. Click "Generate Video" to create the sequence video.
    4. Save the generated video and view it in the Saved tab or in the video history sidebar.
* Expected Outcome: The video should be generated correctly, saved to the user’s account, and accessible from the Saved tab or video history.
* Actual Outcome:
    * Positive: The video generation and saving processes were smooth. Users appreciated the video history feature in the sidebar for quick access.
Tester Feedback:
* What They Liked: "I loved being able to generate videos of my sequences and save them to watch later."
* What They Could Do: "I could easily find my previously watched videos in the history sidebar, which was very convenient."
 
Issue Status: Suggestion

Issue Resolved: [Yes/No]

Date: [Insert Date]






## Testing with Cypress and deployment:

In the software development lifecycle are absolutely critical, ensuring that the final product meets required standards for functionality, performance, and usability. We utilize Cypress, a robust testing framework, for comprehensive end-to-end testing of modern web applications. 
This framework is particularly well-suited for React applications built with Vite due to its seamless integration and ease of setup.

##### Setting up Cypress 
A React project built with Vite involves straightforward steps to ensure the testing environment is configured correctly from the start. We install Cypress using npm Cypress on homebrew and initialize it through the command `npx cypress open`, which automatically generates the necessary folder structure and configuration files. 
Additionally, we customize the configuration file (`cypress.config.js`) to define various settings such as base URLs, timeouts, and environment-specific variables. Integration with specific scripts in the `package.json` file further streamlines the process of launching Cypress.

Cypress provides flexibility in managing different environments, allowing the same tests to be executed across various stages of development. This is accomplished through environment-specific configurations within the `cypress.env.json` file or passing environment variables directly via the command line. This capability ensures that tests remain consistent and reliable, regardless of the environment in which they are executed.

##### Writing Cypress tests
involves an intuitive approach,  we structure our tests using Gherkin syntax to define user stories, conversations, and acceptance criteria, ensuring alignment with expected user behaviors and application requirements. For example, we utilize Gherkin syntax to structure our tests and ensure they are aligned with the expected user behaviors and application requirements.

 ##### Test execution
 Cypress integrates with Chrome DevTools, allowing developers to set breakpoints, inspect elements, and debug directly within the browser. This real-time debugging capability is particularly useful when testing React components, as it provides immediate feedback and aids in troubleshooting complex issues.

Cypress provides detailed logs, video recordings, and screenshots when a test fails, which are instrumental in identifying and resolving issues quickly. This level of detail is crucial for maintaining the quality and reliability of the application.


<img alt="Writing a test using Cypress" src="https://github.com/user-attachments/assets/6758c29d-2ea9-453e-ad47-e4b53aa8f103"><caption>Writing a test using Cypress</caption>
<img alt="Debugging on Cypress using the Chrome Dev Tool" src="https://github.com/user-attachments/assets/9dc05853-28ee-43e8-8c97-97d7124ade96"> <caption>Debugging on Cypress using the Chrome Dev Tool</caption>



### **Frontend Testing: React Components**

## **Testing Environment SetUp**

**1. Initial Test Setup:**
- The initial test setup involved, primarily installing multiple dependencies and configuration of Jest and Babel.
- Installed Babel and Jest dependencies.
- Updated Jest configuration files to properly integrate with the project’s setup.

**2. Configuration Files:**
- **jest.config.cjs:** 
  - A configuration file added to set up Jest specifically for the environment. This file helps Jest recognise the necessary modules, transforms, and environment variables.
- **jest.setup.js:** 
  - This file was configured to properly to load environment variables and support `Vite-React` imports. It acts as a global setup for tests, ensuring consistent behavior across different test cases.
- **babel.config.js:** 
  - This file allows to use the latest JavaScript features by automatically determining the necessary transformations and polyfills based on target environment (e.g., Node.js, browsers).
  - This enables Babel to transform JSX syntax and other React-specific code into standard JavaScript that can be understood by the browser or Node.js.
  - **Purpose:** `babel.config.cjs` configuration is set up to ensure that both modern JavaScript and React code are correctly compiled into a format that environment (Node.js or browsers) can execute. It omits any specific target environment, relying on default settings to apply appropriate transformations.

**3. Dependency Management:**
- **Installed Dependencies:** 
  - `@testing-library/jest-dom` for extended DOM assertions.
  - `axios` and other utilities needed for simulating API calls and user interactions in tests.


## **Categories Component**

## **Test Case: Save Pose Button**
* **Summary**: This test checks the save pose button functionality by simulating user interaction, verifying that the correct API calls are made, and ensuring that the poses are loaded correctly.

### Writing the Unit Test
Jest test suite was used for testing the `Categories` component in a React application. It checks the functionality of the "Save Pose" button, ensuring that the button triggers the correct API calls when clicked.

## **Key Components:**

1. **Imports:**
   - `React`: The core library for building the React component.
   - 'render', 'screen', 'act', 'waitFor', 'fireEvent': Utility functions from the '@testing-library/react' library used for rendering components, querying the DOM, and simulating user interactions.
   - `Categories`: The React component being tested.
   - `axios`: The HTTP client used to make API requests, which is mocked in this test.
   - `MemoryRouter`: A router component from `react-router-dom` used to handle in-app routing during the test.
   - `@testing-library/jest-dom`: Provides additional DOM assertions for testing (e.g., 'toBeInTheDocument').

2. **Mocking Axios:**
   - `jest.mock('axios')`: Mocks the `axios` module, allowing you to simulate API responses without making real HTTP requests.

3. **Environment Variable Setup:**
   - `jest.mock('dotenv', ...)` and `process.env.VITE_BACKEND_URL`: Mocks and sets environment variables to simulate the backend URL during testing.

4. **Mocking 'useNavigate':**
   - Mocks the `useNavigate` hook from `react-router-dom`, which is often used for navigation within React components.

5. **Test Suite ('describe' block):**
   - Wraps all tests related to the `Categories` component.

6. **`beforeEach` Hook:**
   - Resets the mocked `axios.post` function before each test to ensure tests run in isolation without side effects from previous tests.

7. **Test Case ('test' block):**
   - **Purpose**: The test case simulates the user interaction of saving a yoga pose and checks that the correct API calls are made.
   - **Steps**:
     1. **Mock Poses Fetching**: The first `axios.post.mockResolvedValueOnce` simulates fetching yoga poses and returns a mock response.
     2. **Render the Component**: Uses 'act' and 'render' to render the `Categories` component within a `MemoryRouter`.
     3. **Wait for Poses to Load**: Waits for the UI to display that poses have been fetched (verifies by checking for the text "Found 1 results").
     4. **Simulate Save Pose Click**: Finds the "Save Pose" button in the DOM and simulates a click.
     5. **Verify API Call**: Waits for the API call to be made and checks that it was called with the correct data (pose details) and headers.

## **Expected Outcome:**
- The test ensures that when the "Save Pose" button is clicked, the `Categories` component correctly sends a POST request to the backend API with the appropriate data and headers. The test also verifies that the API is called twice: once for fetching poses and once for saving the selected pose.

<img width="682" alt="Screenshot 2024-08-27 at 5 20 48 PM" src="https://github.com/user-attachments/assets/e871a30f-9e22-46ca-b44c-653009a183a2">

## Running the test
- Using **`npm test`** inside the frontend folder to run the test for categories component.

## Outcome

<img width="952" alt="Screenshot 2024-08-22 at 11 37 05 PM" src="https://github.com/user-attachments/assets/25127957-a119-4d3e-931a-2a78b9fe0933">


## **Backend Testing: PHPUnit**

### **PHPUnit**
- PHPUnit is the most widely used testing framework for PHP. It allows to write and run unit tests, and it's highly integrated with most PHP development environments. It was used to test the PHP backend for the Yoga Application.

## **Installation:**
- Installed PHPUnit via Composer: composer require --dev phpunit/phpunit
## **Running Tests:**
- vendor/bin/phpunit --bootstrap vendor/filenameTest.php

## **Step 1: Create a Test Directory**
- The tests directory was created in backend folder to create and save the testing files.

## **Step 2: Create a Test File**
- Each file with extension `Test.php` was created inside the tests folder.

## **Step 3: Write Test Cases**
## **Writing test cases for db.php Script:**

The PHPUnit test script `DBTest.php` is designed to validate the functionality of a database connection function (`getDbConnection()`) in a PHP application. The script includes two test cases:

## **1. Test Case: 'testGetDbConnectionSuccess'**
- **Purpose:** 
  - This test checks if the `getDbConnection()` function successfully establishes a connection to the database and returns a 'PDO' (PHP Data Object) instance.
- **Implementation:**
  - The function 'getDbConnection()' is called, and the returned object is checked using the 'assertInstanceOf' method to ensure it is an instance of the 'PDO' class.
  - If the connection is successful, a `PDO` object is returned, indicating that the database connection was correctly established.
- **Assertion:** 
  - 'assertInstanceOf(PDO::class, $conn, `Expected a PDO instance for successful connection`);'
  - This line asserts that `$conn` is an instance of `PDO`. If the assertion fails, the message 'Expected a PDO instance for successful connection' is displayed.

## **2. Test Case: 'testGetDbConnectionFailure'**
- **Purpose:**
  - This test simulates a failed database connection by providing incorrect database credentials and checks if the function correctly returns 'null' when the connection cannot be established.
- **Implementation:**
  - The test manually constructs a Data Source Name (DSN) with incorrect credentials and attempts to create a new `PDO` connection.
  - A `try-catch` block is used to catch any `PDOException` that occurs if the connection fails, setting the connection variable ('$conn') to 'null'.
  - The test then asserts that `$conn` is `null`, indicating that the connection attempt was unsuccessful.
- **Assertion:**
  - 'assertNull($conn, 'Expected null for failed connection');'
  - This line checks that '$conn' is 'null'. If the connection fails as expected, this assertion will pass.

<img width="645" alt="Screenshot 2024-08-27 at 6 05 25 PM" src="https://github.com/user-attachments/assets/f389860b-4717-4a5e-84b7-5ec892a933be">


## **Outcome:**
- **Successful Execution:**
  - Both tests passed, indicating that the `getDbConnection()` function correctly handles both successful and unsuccessful connection scenarios.
  - When run with PHPUnit (e.g., using `vendor/bin/phpunit --bootstrap db.php tests/DbTest.php`), the output would confirm that both tests ran successfully, with two assertions being checked.

<img width="945" alt="Screenshot 2024-08-23 at 11 23 50 PM" src="https://github.com/user-attachments/assets/fc34ce7f-64fa-4e23-94ed-9b55183eae1d">
