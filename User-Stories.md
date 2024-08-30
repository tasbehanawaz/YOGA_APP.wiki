
## User Story 1:  Saving Personal Yoga Poses.

 - **As a** user, I want to be able to save my favourite yoga poses,or my generated video poses
So that I can quickly access them during my practice.

**Conversation:** 

- User: “I often forget the names of poses I like. It would be great if I could have them all in one place!”

- Dev: “We could provide a ‘Favorite’ feature where users can add poses to a personalised list.”

**Acceptance Criteria:**
- Users can view a list of yoga poses with descriptions and images.
-  Each pose has an “Add to Favourites” button.
- Users can access a separate list of their favourite poses.
-  Favourited poses should be saved in the user’s profile and be available on subsequent logins.
-  Ensure the interface uses large, easy-to-click buttons with high contrast for accessibility.



## User Story 2:  Creating Customs Yoga Sequence.

 - **As a** user, I want to create custom yoga sessions by combining different poses,
So that I can have a personalised yoga practice tailored to my needs.

**Conversation:** 

- User: “I would like to combine specific poses into a sequence i can follow!”

- Dev: “We could allow users to drag and drop poses to create a sequence and then save it as a custom session.”

**Acceptance Criteria:**
- Users can select poses from a database(API) to add to their session.
- Users can rearrange the order of poses within the session.
- The created sessions can be named and saved.
- Ensure session creation is accessible via keyboard navigation and screen readers.


## User Story 3:  Adding New Yoga Poses. 

 - **As an** admin, I want to be able to add new yoga poses to the databases, and keep up with current trends.

**Conversation:** 

- User: “We need to update the database regularly with new poses.”

- Dev: “We’ll need a secure form for admins to upload new pose data, including images and descriptions.”

**Acceptance Criteria:**
- Admins can access a form to input new yoga pose information.
- The form includes fields for the pose name, description, category, benefits, and an image upload option.
- The system validates the input to ensure completeness and correctness.
- New posts are added to the database and immediately available to users.
- The form and its processes must comply with WCAG 2.1 accessibility standards.


## User Story 4: Ability to generate video

- **As a** user I want to be able to generate video sequences of selected yoga poses, so that I can follow along with the poses and audio during my practice. For this user story, I want to create an end-to-end test which would give me confidence that my users would be able to navigate to this page by clicking the appropriate buttons.

**Conversation:**
- **User:** “I often find it hard to remember the sequence of poses during my yoga practice. It would be helpful if I could generate a video that shows the poses with audio instructions.”

- **Dev:** “We could create a feature where users can select their desired poses, and then generate a video sequence with corresponding audio instructions for each pose.”

**Testing/Acceptance Criteria:**

Scenario: Generating a Video Sequence

- Given the user is on the landing page,
- When the user clicks on "Generate A Sequence,"
- And the user clicks on "Butterfly,"
- And the user clicks on "Cow,"
- Then the user should see a video displaying the selected "Butterfly" and "Cow" poses with corresponding audio instructions.


## User Story 5: Clear and Consistent Navigation

- **As a** user, I want to navigate the app using a clear and consistent navigation menu,
  So that I can easily access different sections of the application.

**Conversation:**

- **User:** “I sometimes struggle to find what I’m looking for in apps. A clear navigation menu would make it so much easier.”

- **Dev:** “We can design a navigation menu that is always accessible and clearly labelled, with a logical grouping of related sections.”

**Acceptance Criteria:**

- A navigation menu is accessible from all major screens of the app.
- The menu includes links to all key sections: Home, Poses, Sequences, Generate, and Profile.
- Navigation labels are clear and concise.
- The menu layout is consistent across different devices and screen sizes.
- Ensure high contrast and readable fonts for accessibility.
- Test the menu for ease of use and intuitive flow.

## User Story 6: Searching for Yoga Poses by Name

- **As a** user, I want to search for yoga poses by name,
  So that I can find specific poses quickly.

**Conversation:**

- **User:** “Sometimes I know the name of a pose but can’t remember what it looks like. A search feature would be really helpful.”

- **Dev:** “We could implement a search bar that filters poses by name, showing results as you type.”

**Acceptance Criteria:**

- A search bar is available on the yoga poses page.
- Users can enter partial or full pose names to search.
- The search results include images and names of matching poses.
- Handle typos and provide suggestions for similar poses.


## User Story 7: Learning About the Application and Its Features

- **As a** user, I want to learn about the application and its features on the About page,
  So that I can understand how to use it effectively.

**Conversation:**

- **User:** “I’m new to the app and would love a quick overview of what it can do.”

- **Dev:** “We can create an About page that explains the app’s features and how to navigate it.”

**Acceptance Criteria:**

- An About page is accessible from the navigation menu.
- The page includes a brief overview of the app’s purpose and main features.
- Include tutorials or links to guides on using specific features.
- The page should be visually appealing and easy to read.
- Provide contact information for support and feedback.

## User Story 8: Generating a Video of Selected Yoga Sequence with Voice Instructions

- **As a** user, I want to generate a video of my selected yoga sequence with voice instructions,
  So that I can follow along easily during my practice.

**Conversation:**

- **User:** “Sometimes I get confused about the order of poses or how to perform them correctly. A video with instructions would be really helpful.”

- **Dev:** “We can create a feature that allows users to select poses and generate a video that guides them through the sequence, complete with voice instructions.”

**Acceptance Criteria:**

- Users can select multiple yoga poses to create a sequence.
- The app provides an option to generate a video from the selected sequence.
- The video includes visual demonstrations of each pose.
- The video contains voice instructions that describe how to perform each pose and transition smoothly between them.
- Users can play, pause, rewind, and fast-forward the video.
- The video and voice instructions should be available offline once generated.
- Ensure the video is available in high quality and can be adjusted for different playback speeds.
- The interface for generating and playing the video should be intuitive and user-friendly.
