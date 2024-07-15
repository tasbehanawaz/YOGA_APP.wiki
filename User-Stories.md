
## User Story 1:  Saving Personal Yoga Poses.

 - **As a** user, I want to be able to save my favourite yoga poses,
So that I can quickly access them during my practice.

**Conversation:** 

- User: “I often forget the names of poses I like. It would be great if I could have them all in one place!”

- Dev: “We could provide a ‘Favorite’ feature where users can add poses to a personalised list.”

**Acceptance Criteria:**
- Users can view a list of yoga poses with descriptions and images.
-  Each pose has an “Add to Favourites” button.
- Users can access a separate list of their favourited poses.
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

- User: “It's important for us to update the database regularly with new poses.”

- Dev: “We’ll need a secure form for admins to upload new pose data, including images and descriptions.”

**Acceptance Criteria:**
- Admins can access a form to input new yoga pose information.
- The form includes fields for the pose name, description, category, benefits, and an image upload option.
- The system validates the input to ensure completeness and correctness.
- New poses are added to the database and immediately available to users.
- The form and its processes must comply with WCAG 2.1 accessibility standards.


## User Story 4: Ability to generate video

- **As a** user I want to be able to generate video sequences of selected yoga poses, so that I can follow along with the poses and audio during my practice. For this user story, I want to create an end-to-end test which would give me confidence that my users would be able to navigate to this page by clicking the appropriate buttons.

**Conversation:**
User: “I often find it hard to remember the sequence of poses during my yoga practice. It would be helpful if I could generate a video that shows the poses with audio instructions.”
Dev: “We could create a feature where users can select their desired poses, and then generate a video sequence with corresponding audio instructions for each pose.”

**Testing/Acceptance Criteria:**

Scenario: Generating a Video Sequence

- Given the user is on the landing page,
- When the user clicks on "Generate A Sequence,"
- And the user clicks on "Butterfly,"
- And the user clicks on "Cow,"
- Then the user should see a video displaying the selected "Butterfly" and "Cow" poses with corresponding audio instructions.


