# Posts

### Read
* As a user, I can navigate to a page that displays all of the posts...
  * so that I can see all recent activity on the site

Acceptance Criteria:
  * There should be a nav link to the /posts page
  * The list of posts should be easy to read and tell apart from one another
  * Each post should include a link to that post's single resource page (/posts/:id)

### Create
* As a logged in user, I can create a new post
  * so that I can contribute to the site and share my bread knowledge

Acceptance Criteria:
  * There should be a button in the nav bar to take me to a form for creating a new post
  * The form should clearly indicate what information is necessary
  * If the form is submitted with invalid data, the form should re-render with error messages
  * If the form is submitted correctly, I should be redirected to the posts page

### Update
* As a logged in user, I can edit my own posts
  * so that I can make changes to my posts as desired

Acceptance Criteria:
  * There should be a button under posts I created to edit that post
  * Edit button should reveal a form prepopulated with post info and a submit and cancel button
  * Form should contain valid data, if not errors should be displayed for user
  * Fetch new post data on successful submission
  * If submitted without error, form should close/hide and post should be updated with new data

### Delete
* As a logged in user, I can delete my own posts
  * so that I can remove my own content if I decide I'd like to

Acceptance Criteria:
  * Each post should have a delete button if I created the post
  * Perform a check to ensure the user is deleting their own post
  * After clicking delete, prompt user to confirm or cancel
  * Upon successful submission of request, remove post from page (without refreshing)
