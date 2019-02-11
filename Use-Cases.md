## Physics in Motion by Cheryl Nielsen
An interactive 3D Tutorial Lab experience for undergraduate students in Physics and Engineering.
Graduate Project for MS in Computer Science, San Francisco State University, 2019
***
## Primary use cases

### Use case: visitor (not a member)
* Register for membership
* View home page with introduction
* View tutorial lab lists
* View specific tutorial lab information
* Search for tutorial lab by topic
* View current quote of the month
* View past quotes of the month
* View membership terms & conditions
* Print nicely formatted web pages
* Report website bugs
### Use case: student member
* **All actions available to visitors (see above list)**
* **Membership**
* --Sign in
* --Retrieve personal member name
* --Reset personal password
* --View personal student information page
* --Update personal registration information
* **Notices**
* --View notices from sections (where student is a current member)
* --Send notices to sections with attachments (where student is a current member)
* --Respond to a received notice
* --Download notice attachments
* --Flag a notice for review as inappropriate
* --Flag received notice as important
* --Flag send notice as important
* --Save draft notice
* --Modify draft notice
* **Sections**
* --View personal section memberships
* --Request to join a section
* --Request to leave a section
* **Assignments & homework**
* --View section tutorial lab assignments
* --View assignment attached notes
* --Download assignment attached notes
* --View tutorial lab assignment homework
* --Download tutorial lab assignment homework
* --Submit tutorial lab assignment homework
* --Start a tutorial lab assignment
* --Resume a tutorial lab assignment in progress
* --Report tutorial lab bugs
* **Ratings**
* --Rate a tutorial lab (available after verified use of the lab)
* --Rate a section (anonymously)
* --Flag a rating comment for review as inappropriate
### Use case: professor member
* **All actions available to visitors (see above list)**
* **Membership**
* --Sign in
* --Retrieve personal member name
* --Reset personal password
* --View personal professor information page
* --Update personal registration information
* **Notices**
* --View notices from sections (where professor is a current member)
* --Send notices to sections with attachments (where professor is a current member)
* --View notices from administrator
* --Send notices to administrator with attachments
* --Download notice attachments
* --Respond to a received notice
* --Flag a notice for review as inappropriate
* --Flag received notice as important
* --Flag send notice as important
* --Save draft notice
* --Modify draft notice
* **Sections**
* --View personal section memberships
* --Request to mentor a section
* --Request to stop mentoring a section
* **Assignments & homework**
* --Assign tutorial labs to a section
* --Attach notes to an assignment
* --Modify assignments and note attachments
* --View section tutorial lab assignments
* --View assignment attached notes
* --Download assignment attached notes
* --View tutorial lab assignment submitted homework
* --Download tutorial lab submitted assignment homework
* --Assign points earned to submitted homework
* --View a report of the frequent problems encountered by the students of a particular section had with a particular tutorial lab. 
* --Download the reports of the frequent problems encountered. 
* **Tutorial labs**
* --Start any tutorial lab
* --Resume a tutorial lab in progress
* --View list of personal tutorial labs completed
* --Report tutorial lab bugs
* **Ratings**
* --Rate a tutorial lab (available after verified use of the lab by the professor or their section students)
* --Flag a rating comment for review as inappropriate
### Use case: administrator member
* **All actions available to visitors (see above list)**
* **Membership**
o	Sign in
o	Update personal registration information
o	View the administration information pages specific to that admin type
	Different admin types have different permissions
	Admin type = “admin” currently for all administrators
o	Add new administrator members
* **Sections**
o	Add new sections
o	Modify section information
o	Add student(s) to section
o	Drop student from section
o	Add professor as section mentor
o	Remove professor from section mentor
o	Make changes via website forms or using csv list 
	(csv = comma separated values)
* **Add/modify tutorial lab descriptions**
o	Make changes via website forms or using csv list 
* **Notices**
o	Send and receive notices to/from sections or professor with attachments
o	Monitor notices for inappropriate comments 
o	Receive bug report notices from visitors and members
* **Ratings (tutorial labs and sections)**
o	Monitor ratings for potential problems or bugs or suggestions
o	Respond to member comments in ratings
o	Monitor ratings for inappropriate comments
### Use case: all web pages
* **Header **
o	Name of project (this also acts as a link to home page)
o	Links to sign in & sign out
o	Link to register as a new member
o	Welcome member by name
* **Navigation links for other pages**
o	Home
o	Tutorial labs
o	Student page
o	Professor page
o	Admin pages (only if admin signed in)
o	Other??
* **Quote of the month (most web pages)**
o	Link to view past quotes of the month
* **Main section**
o	Main content for that web page
* **Footer**
o	Legal statement re student project
o	Links to GitHub & SFSU
### Use case: home page (index page)
* **Header / navigation links / quote / footer**
* **Main section**
o	Project summary with tutorial lab images
o	List of new tutorial labs 
	Link for more information 
	Brief lab description
	Image of lab
	Lab status (new, development, …)
	Average student rating for the lab
	Average professor rating for the lab
### Use case: tutorial lab list page
* **Header / navigation links / quote / footer**
* **Main section**
o	Grid of all tutorial labs 
	Grouped by topic
	Search for lab by key words or topic
o	For each tutorial lab
	Link for more information 
	Brief lab description
	Image of lab
	Lab status (new, in development, …)
	Average student rating for the lab
	Average professor rating for the lab
### Use case: tutorial lab information page
* **Header / navigation links / quote / footer**
* **Main section**
o	Link to start the lab?
o	Brief lab description
o	Images of the lab
o	Lab status (new, in development, …)
o	Average student rating for the lab
o	Average professor rating for the lab
o	Link to view rating comments
o	Prerequisites
o	Key topics
o	Key equations
o	Full description
o	Lab instructions
### Use case: registration page
* **Header / navigation links / quote / footer**
* **Main section**
o	Form to enter registration information
	First & last name
	Email
	School
	Student or professor
	Member name and password
o	Shows errors if not successful
o	Redirects to sign in page if successful
o	Contains a link to the member terms and conditions page
o	Member name and password must have at least one lower case letter, at least one upper case letter, at least one number, and at least 8 characters in length
### Use case: member terms and conditions page
* **Header / navigation links / quote / footer**
* **Main section**
o	A reminder near the top similar to the footer warning that this is a graduate student project, and not a real company or school website
o	List of some standard website user terms and conditions
### Use case: sign in page & signing out
* **Header / navigation links / quote / footer**
o	On successful sign in:
	Sign out option added to the header
	Sign in & registration links removed from the header
	Welcome added to the header
* **Main section**
o	Form to enter member name and password
o	Shows errors if not successful
o	On successful sign in redirect to student or professor or administration page
o	Links for forgotten member name and password
### Use case: student page
* **Header / navigation links / quote / footer**
o	Remove professor page link?
o	Add navigation links for student services?
* **Main section - if not signed in as a student**
o	Give generic description of what it would contain if signed in?
o	Or prevent viewing?
* **Main section - signed in student**
o	List of sections where student is currently a member
o	Summary table for each section listing tutorial labs assigned
	Links to view/download/submit assignment/homework information for each section
o	Summary table for notices
	Links to read/write/respond to notices
o	Search for sections to join by topic or key word or school or professor
o	Link to update personal information 
### Use case: professor page
* **Header / navigation links / quote / footer**
o	Remove student page link?
o	Add navigation links for professor services?
* **Main section - if not signed in as a professor**
o	Give generic description of what it would contain if signed in?
o	Or prevent viewing?
* **Main section - signed in professor**
o	List of sections where professor is currently a member
	Link to request new section
	Link to assign a tutorial lab
o	Summary table for each section listing tutorial labs assigned
	Links to view/download submitted homework arranged by section and student
	Flags for students with submitted or late homework assignments
	Flags for graded or ungraded homework submitted
	Links to rate tutorial labs
o	Summary table for notices
	Links to read/write/respond to notices
o	Summary table of tutorial labs personally done by the professor
o	Link to update personal information
### Use case: administration page
* **Header / navigation links / quote / footer**
o	Remove professor & student page links
o	Add navigation links for administration services??
* **Main section - if not signed in as an administrator**
o	Page is not accessible
* **Main section - signed in administrator**
o	Possible different services/pages depending on type of administrator
o	Summary table for notices sent & received
	Links to read/write/respond to notices
o	Summary table for notices that need to be reviewed for inappropriate content
o	Summary table for ratings that need to be review for inappropriate content
o	Links to forms for adding/removing sections
o	Links for adding/removing professors and students from sections via form or csv file
o	Links to add/modify tutorial lab information via form or csv file
o	Access to any other above listed administrative duties
### Use case: quote of the month page
* **Header / navigation links / quote / footer**
* **Main section**
o	List of old quotes of the month in chronological order of date posted
o	Some uplifting images 
o	Included to encourage members to succeed at their goals
### Use case: bug report page
* **Header / navigation links / quote / footer**
* **Main section**
o	Form to report a bug found in the web pages or in the tutorial labs
o	Sends a notice to the appropriate administrator type
## Use case actions: visitor & member general items
Register for membership
* **Actor: visitor (not a member)**
o	For becoming a member student or professor only
o	Visitors cannot register as an administrator
o	Enter personal information into form
	First & last name, email, school, student or professor
o	Enter member name and password to be used for signing in
o	Enter two security question/answers to be used if needed
o	Retry if needed due to errors displayed
* **Actor: website & server**
o	Check form entries for formatting and duplications
o	If ok, save information to database tables for members
o	If ok, redirect new member to sign in page
View home page with introduction
* **Actor: visitor or member**
o	Navigate to home page from navigation list or header logo link
View tutorial lab lists
* **Actor: visitor or member**
o	Navigate to tutorial lab list page from navigation list
View specific tutorial lab information
* **Actor: visitor or member**
o	Navigate to specific tutorial lab page
	From tutorial lab short description on tutorial lab list page
	Or from home page list of new labs
	Or from link in assignment list on student page or professor page
	Or from search results on tutorial lab list page or professor page
Search for tutorial lab by topic
* **Actor: visitor or member**
o	Search by topic or key words from a text box
	Located on the tutorial lab list page or the professor page
	Auto populates possible text matches from the tutorial lab table in the database
View current quote of the month
* **Actor: visitor or member**
o	Posted on the side of most web pages or near the main navigation
View past quotes of the month
* **Actor: visitor or member**
o	Navigate to previous quotes page from link under the current quote of the month
View membership terms & conditions
* **Actor: visitor or member**
o	Navigate to the member terms and conditions page from a link in the main navigation
o	Possible extra link on the registration page?
Print web pages
* **Actor: visitor or member**
o	From the web browser menu print a nicely formatted easily readable page
o	Printed page should use a simplified header to reduce colored ink use in printing
o	Printed page should not include main navigation links or other unnecessary elements
Report website & tutorial lab bugs
* **Actor: visitor or member**
o	Add link to footer for a bug report page
o	Bug report page has a form for reporting bugs
o	Submitted form results in a notice sent to the appropriate administrative type member

## Use case actions: member registration & sign in

Member sign in
* **Actor: member (student or professor)**
o	Enter member name and password
o	Retry if needed due to errors displayed
* **Actor: website & server**
o	Check form entries for formatting
o	If ok, look at database for matching member
o	If found, 
	Save member name and id to global session until sign out
	Remove inappropriate links from main navigation?
	Redirect member to personal student/professor/administrator page
View personal page
* **Actor: member (student or professor only)**
o	Navigate to home page from navigation list
o	Or redirect member to personal page from successful sign in
Retrieve personal member name
* **Actor: member (student or professor or administrator)**
o	Click link from sign in page to go to retrieve member name page
o	Use form to enter information to verify user
	First and last name, email, school, student or professor
	Answer two security questions
* **Actor: website & server**
o	Check form entries for formatting
o	If ok, look at database for matching member
o	If found,
	Display member name and link to sign in page
Reset personal password
**Actor: member (student or professor or administrator)**
o	Click link from sign in page to go to reset password page
o	Or click link on personal information page
o	Use form to enter information to verify user
	Member name
	First and last name, email, school, student or professor
	Answer two security questions
* **Actor: website & server**
o	Check form entries for formatting
o	If ok, look at database for matching member
o	If found,
	Display form to enter new password twice
	Check new password for formatting
	Display errors and redo if needed
	If ok, 
•	Save new password to database
•	Redirect member to sign in page
Update personal registration information
•	Actor: member (student or professor or administrator)
o	From personal student or professor page use link to navigate to page to view current personal registration information
o	Pick an item to update and enter updated information
•	Actor: website & server
o	Updated information verified for format
o	If ok, updated information saved to database
Administrator Registration
•	Actor: existing administrator
o	For security purposes, new administrators cannot register themselves
o	The form is only accessible from the admin pages
o	Existing administrator must navigate to the form page
o	Enter personal information into form
	First & last name, email, admin type
o	Enter member name and password to be used for signing in
o	Retry if needed due to errors displayed
•	Actor: new administrator
o	At first sign in, 
	New administrator is redirected to a form to enter two security question/answers to be used if needed
	New administrator must enter a new password, using the existing form for resetting a password
	The new admin will not be able to view other admin pages until these two steps have been completed
	Retry if needed due to errors displayed
•	Actor: website & server
o	Check form entries for formatting and duplications
o	If ok, save information to database tables for members
o	If ok, redirect new administrator to sign in page
Administrator sign in
•	Actor: administrator
o	Enter member name and password
o	Retry if needed due to errors displayed
•	Actor: website & server
o	Check form entries for formatting
o	If ok, look at database for matching member
o	If found, 
	Check for new admin flag and redirect if needed to complete registration process
	Remove inappropriate links from main navigation?
	Save member name and id to global session until sign out
	Redirect member to correct admin type page
View administrator page
•	Actor: administrator
o	After successful sign in, redirect administrator to the admin page specific to their admin type
o	different admin types have different permissions that define what will be displayed on their admin type page
## Use case actions: ratings

Rate a tutorial lab
•	Actor: student
o	Rating is available as a link or button next to tutorial lab assignment listing
o	A lab can only be rated after using a tutorial lab
•	Actor: professor
o	Rating is available as a button next to tutorial lab assignment listing
o	A lab can only be rated after an assigned tutorial lab has been used by at least one student in that section
•	Actor: student or professor
o	The lab can be rated without being fully completed
o	Rating can be updated by clicking on button again
o	Member is taken to the tutorial lab rating page
o	Member can click on 1 to 5 stars and optionally add a comment 
o	Other questions may be added to the rating?
•	Actor: website & server
o	New or updated rating is saved to the database
o	New or updated rating starts are displayed on the member page next to the tutorial lab assignment listing
Rate a section
•	Actor: student
o	Only students can rate a section
o	Option to rate a section is provided near the of a section or when submitting request to leave a section
o	Member can click on 1 to 5 stars and optionally add a comment 
o	Member is taken to the tutorial lab rating page
o	Member can click on 1 to 5 stars and optionally add a comment 
o	Other questions may be added to the rating?
•	Actor: website & server
o	Rating of sections are anonymous, so the member id is not saved to the database
o	Section is flagged as rated in student record, so multiple ratings by the same student are not possible
•	Actor: professor
o	Notice will be sent to the professor of that section with a link to a reporting of the anonymous ratings available for viewing and printout after the section has ended
o	This provides feedback to the professor and to physics in motion
Flag a rating comment for review as inappropriate
•	Actor: visitor or student or professor
o	Ratings are displayed with a button to flag for review as inappropriate
•	Actor: website & server
o	Flag a rating comment as needing review in the database
o	Add rating to list for the assigned administrator type for review
o	Display a flag on the comment so members and visitors can see that it has been marked for review
Monitor Rating Comments
•	Actor: administrator 
o	Ratings for tutorial labs
	Respond to member comments in ratings if needed, by adding an admin comment to the rating
	Monitor ratings for inappropriate comments 
	Block comment if needed by selecting notice and choosing block
	Monitor ratings for potential problems or bugs or suggestions, and send print out or copy in email to correct person or department for action
o	Ratings for sections
	Reviewed for potential problems or bugs or suggestions, and send print out or copy in email to correct person or department for action
## Use case actions: notices

View notices 
•	Actor: student or professor
o	Student or professor personal page has a list of notices
o	Student or professor clicks on a notice to see the full message
o	Notices listed by section & topic in date order
•	Actor: professor
o	Notices to professor from administrator listed in date order
o	Professor clicks on a notice to see the full message


Flag received notice as important
•	Actor: student or professor or administrator
o	Select notice from list and select flag as important
o	Or from full message view select flag as important
Flag a notice for review as inappropriate
•	Actor: student or professor or administrator
o	Select notice from list and select flag as inappropriate
o	Or from full message view select flag as inappropriate
Send notices 
o	Actor: student or professor
o	Can be sent to section where the student or professor is a current member
o	Select new notice to access notice form
o	Or select draft notice from list of draft notices not yet sent
o	Select section from list of current member sections
o	Input subject and notice text
o	Select flag to set notice as important if desired
o	Click send to send
o	Or click clear to reset form and start over
o	Or click save draft to complete later
o	Actor: administrator or professor
o	Professor or administrator can select send a notice to an administrator
Respond to a notice
•	Actor: student or professor or administrator
o	From full notice view, select respond
o	Sent to and subject are automatically populated in form
o	Input notice text
o	Select flag to set notice as important if desired
o	Click send to send
o	Or click clear to reset form and start over
o	Or click save draft to complete later
Send notice with attachments
•	Actor: student or professor or administrator
o	From new notice form, select add attachment
o	In pop up browser navigate to file and select to upload
Download notice attachments
•	Actor: student or professor or administrator
o	From full notice view, select attachment to download
o	In pop up browser navigate to desired location and select save
Bug notices
•	Actor: member or visitor
o	Bug report form accessed from link in web page footer
o	Notice is sent from the bug report form page to an administrator
o	Form has subject and message text boxes for bug details
o	Form has boxes for selection of web browser and operating system
•	Actor: administrator
o	Receive bug report notices from visitors and members on an admin bug report page
o	Bug reports listed in date order
o	Admin sends copy of message to appropriate department or staff
Monitor Notices
•	Actor: administrator 
o	List of notices flagged for review for inappropriate content
o	Block notice if needed by selecting notice and choosing block notice
## Use case actions: sections

View personal section memberships
•	Actor: professor or student 
o	Navigate to personal page
o	Lists of current and past sections viewable on or from personal page
Request to start or modify a section
•	Actor: professor
o	Navigate to personal page
o	Select start a section
o	Fill out the form about the new section
o	Click send and notice is sent to admin to setup the new section
•	Actor: administrator
o	Receive notice from professor to start or modify section with information from the form data
o	Approve new section and save form data to database
Request to join a section
•	Actor: student or professor
o	Navigate to personal page
o	Should this be done by professor? or student? or both?
o	Select join, and select section from list?
o	Click send and notice is sent to admin? professor? or both?
Request to leave a section
•	Actor: student or professor
o	Navigate to personal page
o	Select drop, and select section from list?
o	Click send and notice is sent to admin? professor? or both?
Add student(s) to section
•	Actor: professor
o	Navigate to personal page
Drop student from section
•	Actor: professor
o	Navigate to personal page
Add professor to section
•	Actor: professor
o	Navigate to personal page
Remove professor from section
•	Actor: professor
o	Navigate to personal page
Add/modify tutorial lab
•	Actor: administrator
o	Changes or new lab data received from department 
o	From appropriate admin page
o	Modify: input changes into form or upload csv file with changes
o	New lab: input data into form or upload csv file
o	(csv = comma separated values file)
o	Submit changes or new data to be saved in database
o	Correct any errors if found
•	Actor: website & server
o	Check form entries for formatting
o	If ok, modify matching lab or save new lab
## Use case actions: assignments & homework

Assign tutorial lab to a section
•	Actor: professor
o	Navigate to personal page
o	Select assign tutorial lab option
o	Choose tutorial lab to assign from list of available labs
	Use search feature if needed
o	Select section to assign lab to from list of current sections
o	Select due date and points possible
o	Upload notes file attachment if needed
o	Click submit
•	Actor: website & server
o	Check form entries 
o	Update database with new assignment so it can be displayed on student and professor lists
Modify assignment
•	Actor: professor
o	Navigate to personal page
o	Select modify assignment tutorial lab option
o	Current assignment information is displayed in the form
o	Select part of assignment to modify
o	Make new selections for changes
o	Detach and upload new notes file attachment if needed
o	Click save new, or save draft, or cancel
•	Actor: website & server
o	Check form entries 
o	Update database with new assignment
o	Save draft assignments will only display on the professor page until they are saved as new
o	Save new assignments will display on both student and professor pages
View section tutorial lab assignments
•	Actor: professor or student
o	Navigate to personal page
o	Select section from list and view assignment list
o	If needed, select notes attachment to view or download
Start or resume a tutorial lab
•	Actor: student or professor
o	Navigate to personal page
o	Select section from list and view assignment list
o	Select the option to start the tutorial lab
View or download assignment homework
•	Actor: student
o	Homework is uploaded to the student personal page automatically from the tutorial lab after a lab is completed or exited by the student
o	Navigate to personal page
o	Select section from list and view assignment list
o	Select the homework items to view or download
o	Some files may only be downloadable instead of viewing online such as zipped files etc.
Submit tutorial lab assignment homework
•	Actor: student
o	Navigate to personal page
o	Select section from list and view assignment list 
o	Select the homework items submit to the professor
o	Click submit and confirm submit
View or download assignment submitted homework
•	Actor: professor
o	Navigate to personal page
o	Select section from list 
o	Select assignment from list
o	View list of homework submitted by students  
o	Select the homework items and select view or download
o	Some files may only be downloadable instead of viewing online such as zipped files etc.
Assign points earned to submitted homework
•	Actor: professor
o	Navigate to personal page
o	Select section from list 
o	Select assignment from list
	View list of homework submitted by students  
	Select the homework and input the number of points earned
o	Or select assignment from list
	To update multiple students simultaneously 
	Select to upload points earned 
	Select the csv file to upload
	Review data uploaded and accept changes
Download or view report of frequent problems encountered with an assigned lab
•	Actor: professor
o	Navigate to personal page
o	Select section from list 
o	Select assignment from list
o	Select frequent problem report for that assignment
o	Report will be generated from the submitted homework data if it is available
o	Select view or download 
View list of personal tutorial labs completed or in progress
•	Actor: professor or student
o	Navigate to personal page
o	Select option to view list of all tutorial labs completed or in progress
o	List is arranged in date order

