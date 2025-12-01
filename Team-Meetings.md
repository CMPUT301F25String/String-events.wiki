
**October 7th**

zliang12,wyma2, Hua-yy attended this meeting.

UI & Storyboards. UI Mockups: Every screen/page in the app must have its own mockup. Mockups must be detailed enough to represent the actual app layout. Storyboard: Storyboard = UI mockups + arrows. Arrows must clearly show user actions, navigation flow, and system responses. Each storyboard page corresponds to a single UI screen. Must reflect exactly how the app works step by step. Design Expectations: Add color, layout, and style so the mockups are attractive. Presentation-quality visuals are expected. Avoid last-minute UI changes → changing the UI requires storyboard changes too.

2. UML & CRC Cards. UML Diagrams: Required as part of Part 1 deliverable. Must clearly illustrate system architecture and relationships. CRC Cards: Each card must specify: Responsibilities → what the class does. Collaborators → which other classes it interacts with. CRC helps identify class design and communication patterns.

3. Meetings & TA Responsibility. Meetings: Must be recorded every time. Attendance is mandatory for all team members. Meeting outcomes and files must be uploaded to GitHub after each session. TA’s Role: Responsible for clarifying what tasks need to be done. Identifies what holds members back (blockers). Ensures team members are accountable for their assigned work.

4. GitHub Workflow & Version Control. Issues & Tracking: GitHub Issues should be used to log tasks, bugs, and progress. Uploads: UI mockups, storyboard, UML, and CRC cards should all be stored on GitHub. Commit Rules: Each team member commits only their own work. No committing on behalf of others. Each person must add their own comment in commits → ensures accountability. Commit messages must be clear, descriptive, and meaningful. Garbage or vague commit messages are not acceptable.

5. Accountability & Transparency. Meeting recordings ensure accountability → members can be traced to contributions. Equal participation must be demonstrated by: Each person making their own commits. Each person documenting their contributions. TA and team can review recordings and GitHub logs to verify contributions.

6. Workflow & Deliverables. Workflow: Maintain real-time communication across the team. Ensure consistent and regular GitHub updates. Stick to agreed workflow for documentation and development. Deliverables for Part 1: CRC Cards. UML Diagrams. Storyboard with complete UI mockups. Team Expectations: Equal distribution of work among all members. Everyone must know what they have done and be able to explain it. Contributions should be balanced to demonstrate fair workload.

#

**October 10th**

All group members met online to discuss the availability time for working on the project.

zliang12, Alex-god281, STG402 will work on the UI mockups for the app on Figma together sometime over the weekend

AO-L-1001, Hua-yy, wyma2 will be in charge of storyboards for the UI mockup and CRC cards

#

**October 12th**

zliang12, Alex-god281, and STG402 met together online for around 4 hours to work on the UI mockups in Figma

zliang12 was responsible for the Events Screen, Events Details Fragment, and Notification Screen

Alex-god281 was responsible for the Scanner Screen and the Lottery Fragment

STG402 was responsible for the Profile Screen

Most of the UI mockups are completed now

#

**October 14th**

All members went to lab section to discuss project progress with the TA

Things to Focus On:
Ranking story points based on risk level from a scale of 1-7 in the projects tab (product backlog)

Assigning story points to implement to team members

Creating new UI screens for login, registration, admin, and creating events

Finishing storyboard

Finishing CRC cards and uploading them to GitHub using markdown

#

**October 17th**

All members met online to discuss the product backlog, user stories, and risk levels/story points
We decided that each member should do around 20 story points (hours) worth of user stories for the development of the app, and work together equally to replicate the design of the app in XML

Additional UI mockup screens that are missing will be added to the Figma during the weekend
CRC cards will be finalized during the weekend of Oct 17th and posted to GitHub in Markdown format

#

**October 21**

All members except Hua-yy attended the in-person lab section meeting  

User stories on the project board need to have labels and estimates  

Rework storyboard so that users can be entrants and organizers at the same time without having to log out  

Current focus should be on getting started on project part 3 early

#

**October 24**

All members attended an online meeting  
Discussed what each person should do first on the project  
zliang12 is responsible for making XML for the profile screen  
wyma2 is responsible for making the login, register, and notification screens
Alex-god281 is responsible for making the event details screen  
STG402 is responsible for making the events screen (browsing events)  
AO-L-1001 is responsible for the lottery information and edit information screens  
These screens mostly make up the app and are used extensively in the core features, so they should be done first

#

**October 28**

All members except Alex-god281 attended the in-person lab meeting  
Discussed progress with project part 3 with TA  
The next steps within the next few days are to finish up the XML for the major screens (even if they're not perfect) and start implementing the backend Java logic for those major screens

#

**October 31**

All members met online to discuss their progress with tasks to have mostly done by the upcoming Tuesday November 4th lab session  
Earlier in the week, everyone was assigned tasks on the project to do  
Everyone practiced Scrum methods during the meeting  

wyma2:  
implement database connection with user login and register screens and admin login  
implement database layout with sections for profile info, joined events, created events, event notifications, etc...  
link screens together using java  
add xml for admin dashboard screen  
when event is created or when event is clicked, it leads to the event overview screen  

STG402:  
setup listview in events screen to display events  
when event is clicked, it leads to a new fragment which contains the event details for that event (similar to weiyang's task)  
add xml for lottery screen  
implement lottery participants rolling (except the sending notifications part)  

zliang12: 
add button to switch to organizer view in profile screen  
add xml for create event screen  
fully implement creating events in create event screen  
set up listview in notification screen to display notifications  
when notification is clicked, it leads to a new fragment which contains the event details for that notification  

Alex-god281:  
add xml for organizer event details screen  
when roll participants button is clicked, it leads to lottery screen  
add xml for canceled, participating, and waitlist users screens (they are all very similar)  
setup listview for canceled, participating, and waitlist users screens  

AO-L-1001:  
when edit button in profile screen is clicked, it leads to edit information screen (try to make this a fragment)  
when lottery information in profile screen is clicked, it leads to lottery information screen (try to make this a fragment)  
when log out button in profile screen is clicked, it goes back to the welcome screen  
add xml for admin screens (admin event management, admin event details, admin profile management etc...)  

**November 4th**

All members met during the lab session to discuss their progress with tasks and get feedback on what has already been done  
zliang12 and wyma2 will continue implementing user stories and getting the app demo prepared  
STG402 and Alex-god281 will finish up their tasks from last week and add UI testing + method testing into the app  
AO-L-1001 will finish up his task from last week and add Javadocs into the app  

**November 18th**

All members except Alex-god281 met during the lab session to discuss their progress with tasks and get feedback on what has already been done. more feedback was given regarding imcompletion of javadocs and apporiate use of github. 


**November 25th**

All members except AO-L-1001 met during the lab session to discuss their progress with tasks and get feedback on what has already been done. Harshit enphsizes on the importance of sharing the work load. All user stories suppose to be completed by 27th.

**November 29th**

zliang12 conducts sprint meeting on all members following the style of scrum. all work is on track so far. due dates are further clarified.  AO-L-1001 given hard deadline of 29th to complete javadocs.

**November 30th**

zliang12 conducted pair programming with wyma2 to debug and discuss progress. AO-L-1001's javadocs are not completed.