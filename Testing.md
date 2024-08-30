







## User Acceptance Testing (UAT) 

### Overview

User Acceptance Testing (UAT) is the process of verifying that the Yoga_App meets user requirements and works as expected in real-world scenarios. This testing phase ensures that the application is ready for deployment and satisfies the user stories defined during the project planning.


## Test Scenarios and Results


* All test scenarios carried out between July and August

* Test subjects : Friends and Family 

## Scenario 1: Exploring the Generate Feature as a Guest

Test Case ID: TC01

Date: August  22, 2024

### Test Steps:

* Click the "Generate a Sequence" button on the homepage.

* Verify redirection to the Generate page.

* Select and highlight poses, apply filters, and generate a random sequence.

* Attempt to save the sequence and observe the sign-up prompt.

**Expected Outcome**: Guest users can generate and filter sequences. A sign-up prompt appears when saving.
Actual Outcome: The sign-up prompt did not always appear, causing confusion due to a "saved to profile" message.

**Issue Classification: Critical**

**Recommendation**: Ensure the sign-up prompt appears when a guest attempts to save a sequence.

**Issue Resolved: No**

**Tester Feedback**:

* Liked: "Easy to start generating sequences without signing up."

* Could Do: "Highlighted poses and applied filters worked well."

* Couldn’t Do: "Confused when trying to save, as the prompt didn’t appear."

* Suggested Improvements: "Clearly indicate when sign-up is needed to save work."


## Scenario 2: Accessing Full Features as a Logged-In User

Test Case ID: TC02

Date: July 20, 2024

Test Steps:

* Log in and access the "Saved" tab.

* Check the Profile section for activity history.

* Expected Outcome: Full access to saved poses, videos, and activity history.

* Actual Outcome: Users accessed saved content and history but suggested sorting/filtering options.

**Issue Classification: Suggestion/minor**

**Recommendation**: Implement sorting and filtering in the Saved tab.

**Issue Resolved: No**

**Tester Feedback**:

* Liked: "Easy access to saved poses and activity history."

* Could Do: "Quickly found and checked progress on saved items."

* Couldn’t Do: "No way to sort saved items, making navigation harder."

* Suggested Improvements: "Sorting by date or type would help organize saved content."


## Scenario 3: Saving Favorite Yoga Poses

Test Case ID: TC03

Date: July 28, 2024

### Test Steps:

* Save a pose from the Categories section.

* Verify the pose in the Saved tab or Profile page.

* Search for the saved pose using the search bar.

* Expected Outcome: Poses should be saved and searchable.

**Actual Outcome**: Poses were saved and searchable, with confirmation upon saving.

**Issue Classification: minor** 

**Issue Resolved**: Yes

**Tester Feedback**:

* Liked: "Saving poses was convenient, and the confirmation was helpful."

* Could Do: "Easily searched for saved poses."

* Couldn’t Do: "No issues encountered."

* Suggested Improvements: None at this time.


## Scenario 4: Viewing Yoga Pose Details

Test Case ID: TS04

Date: August 12, 2024

Test Steps:

Select a pose from the Categories page.
Verify the display of pose details, including name, description, benefits, and images.

**Expected Outcome**: Accurate and clear display of pose details.

**Actual Outcome**: Details were clear, but users suggested adding video demonstrations.

**Issue Classification: Suggestion/minor**

**Recommendation**: Add short video demonstrations for each pose.

**Issue Resolved**: No

**Tester Feedback**:

* Liked: "Detailed descriptions and clear images."

* Could Do: "Easily accessed information about each pose."

* Couldn’t Do: "No video demonstrations to aid understanding."

* Suggested Improvements: "Adding short videos would enhance the learning experience."


## Scenario 5: Filtering Yoga Poses

Test Case ID: TS05

Date: August 10, 2024

**Test Steps**:

* Apply filters by difficulty, focus area, and age on the Generate page.

* Verify that only poses matching the criteria are displayed.

* Expected Outcome: Display only poses matching the selected filters.

**Actual Outcome**: Filtering worked well, with relevant poses displayed.

Issue Classification: N/A

**Issue Resolved**: None

**Tester Feedback**:

* Liked: "Filters were effective in narrowing down poses."

* Could Do: "Filtered by difficulty and focus area to find suitable poses."

* Couldn’t Do: "No major issues."

* Suggested Improvements: "None needed, the filtering works well."


## Scenario 6: Logging In

Test Case ID: TS06

Date: August 14, 2024

**Test Steps:**

* Enter valid credentials on the login page.

* Click "Log In" and verify redirection to the dashboard (Homepage).

**Expected Outcome**: Successful login and redirection to the main page.

**Actual Outcome**: Login worked smoothly, but some users missed the "Remember Me" option.

**Issue Classification: Suggestion/Minor**

**Issue Resolved: No**

**Tester Feedback**:

* Liked: "Logging in was quick and straightforward."

* Could Do: "Easily accessed my account."

* Couldn’t Do: "No 'Remember Me' option meant logging in each time."

* Suggested Improvements: "Adding 'Remember Me' would save time."


## Scenario 7: Tracking Your Yoga Practice

Test Case ID: TC07

Date: August 19, 2024

**Test Steps**:

* Log sessions in the Profile section.

* Review session stats and start a new session.

* Expected Outcome: Accurate logging of sessions and display of stats.

**Actual Outcome**: Visual stats were motivating, but data logging had issues.

**Issue Classification: Critical** 

**Issue Resolved**: No

**Tester Feedback**:

* Liked: "Visual stats were motivating."

* Could Do: "Practice and pause sessions easily."

* Couldn’t Do: "Data wasn’t always accurate, affecting tracking."

* Suggested Improvements: "More detailed stats and accurate data would enhance tracking."



## Scenario 8: Generating Yoga Videos

Test Case ID: TC08

Date: August 2, 2024

**Test Steps**:

* Select poses or generate a random sequence for a video.

* Generate and save the video, then view it in the Saved tab or video history.

**Expected Outcome**: Smooth video generation and saving.

**Actual Outcome**: Video generation was smooth, with easy access to saved videos.

**Issue Classification: N/A**

**Issue Resolved: N/A**

**Tester Feedback**:

* Liked: "Generating and saving videos was easy and convenient."

* Could Do: "Accessed previously watched videos in the history sidebar."

* Couldn’t Do: "No major issues."

* Suggested Improvements: None at this time.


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
