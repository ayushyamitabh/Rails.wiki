Listed below are the use cases/user stories for the project – Rails.

### Sign Up 
a new user should be able to sign up as either as a course instructor or as a student. The user should select their college from a list of available colleges – the list of colleges should be fetched from an appropriate API. A teacher should be able to create a new class; accordingly, students should be able to select a class to join from a list.

### Sign In
once a user has signed up they can login from a common portal and then be redirected to their appropriate screens.

### Create Class
a teacher will be able to create a class. In order to create a class, the teacher should select an institution then input a class code, section number, and a security key to prevent false entries from being created. The teacher will also provide a list of approved student emails that will be able to join the class.

### Join Class
a student should be able to select an institution and then classes for that institution. If the students’ email exists in the approved email list, then the student can join the class right away, otherwise, the student can request to be approved.

### Create Event
a teacher should be able to create events for their class – events should be classified by type (the teacher should pick from a list of event type). When creating an event the teacher should mark a due date, time, comments, links, files, and choose whether a discussion forum will be available for the event. The teacher should also have an option to select whether submissions should be allowed online.

### Overview
teachers and students should have a calendar overview available to them. All events should be available in a chronological events. Most important (based on due date, could be the next up or missed submissions) events should be emphasized but past events should still be accessible.

### Event Detail
students should be able to click on an event from their Overview screen and view the discussion forum for the event. Any attached links, and files should be shown along with an option to make a submission if the course instructor allowed submissions. 

### Communication Center
teachers should be able to send push notifications to classes. Similarly the professor should be notified if the “@professor” tag is used in the discussion forum.

### Settings
teachers and students should be able to edit certain aspects of their profile, for example, their profile picture, password, and other appropriate fields. User e-mail shouldn’t be editable because this would require re-validation. User should also be able to  delete their account from this screen.
