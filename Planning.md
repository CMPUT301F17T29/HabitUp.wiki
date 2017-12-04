# Overall Breakdown:

#### Project Planning Update 13 Nov 2017
We have met our targets for Project 4 and have over 50% coverage on intended Use Cases.  What remains to be done for Project 5 are Map operations, Friend operations, Habit Stats (the logic of which is already implemented and tested, we just need the stats page now), and Offline operations.  We have already conceptualized how we will approach the Offline functionality using a Command design, and most of our Friend operation logic is also already figured out.

One lesson we've learned is the workflow of building an Android app.  We have a heavy reliance on up-front work on Views and linking them up to listeners and interaction objects, and Shari and Shuyang have been invaluable as dedicated UI builders who have done incredible work.  We've also learned many lessons about UI elements, and Shari has refactored almost all our current views to reduce the massive visual lags we were experiencing.  While costly in time, this taught us a lot of lessons about up-front design to reduce future refactoring cost.

Another lesson we've learned is the importance of backend building.  We did not have a clear idea of how to use ElasticSearch or what kind of queries we would need, and our model design did not fit well with ElasticSearch, forcing us to completely redesign our models a week before the deadline.  This resulted in all of our tests from Project 3 being invalidated, another costly refactor.  Now that we have a better understanding of how to work with ElasticSearch, we can build what we know will be the required queries concurrently with the UIs so that developers are not waiting for things to be done, losing valuable dev time.  Ty has been our dedicated backend developer and has learned a lot about ElasticSearch to support our operations.

We have reached a very good flow with project management thanks to the board that Shari set up, and our workflow in terms of self-assign, branch, develop, pullreq, review, and merge has been highly successful.  We had some issues early on with branches not being resynced to dev branch, which was causing database pollution, but this has been sorted now.  Jeff keeps an eye on the overall project management, pace, and quality.  Communication is flowing well over Slack.  Integration tests are being performed with each pullreq to ensure continuity.

We anticipate a smoother flow for Project 5, resulting in a polished deliverable that is the culmination of our strong teamwork.  While we are measuring progress in terms of Use Cases, our internal workflow looks more at the chain dependencies between UI, ElasticSearch, Controllers, linking the logic together, reviewing, testing, and bugfixing.  The Project board is the most accurate and up-to-date indicator of our progress and team cohesion, and serves as a good tracking mechanism for who has done what.

#### Project 3: Mon, 23 Oct
We will be meeting on Mon, 16 Oct to complete Project 3.  Whatever we are unable to complete during co-working time will be split up and assigned as deliverables for a follow-up meeting on Fri, 20 Oct for finalization, with interim communication and coordination occurring over Slack.  As we have already conceptualized our app with an object-oriented approach, and clarified much of our design decisions and interactions during the work for Project 2, we believe this will be a smooth project segment.

#### Project 4: Mon, 13 Nov
We have identified a set of core functionalities and associated classes, methods, and views which will be essential for delivering a functional vertical slice for Project 4.  Starting construction on these after the delivery of Project 2 gives us 4 weeks of work to complete them.  We are also cognizant that most members have midterms during these four weeks.

UPDATE: Shari and Shuyang will start implementing the Views while the rest of us work on Controllers and fleshing out the actual implementation for our Entity classes.  As the Views become complete, we will start switching over to working on the Activity classes that interface with those Views.

#### Project 5: Mon, 4 Dec
From there, we have the additional functionality, intensive bugtesting, and polish which will take us to Project 5, an additional 3 weeks of work, but with Reading Week in that span.  Therefore, the majority of the work comes in for Project 4, giving us a little more leeway for Project 5, and also accounting for the possibility that we are unable to fully complete some planned tasks for Project 4, which gives us overflow capacity.

#### Notes:
As a team, we are committed to consistent, incremental work toward deadlines over last-minute crunch.  We understand that software delivery processes require a good amount of lead-time before shipping for bugtesting and polish.  We favor working iterative processes over bulk offline work and a project management style that emphasizes quantified targets and realistic, balanced workloads that target each member's strengths.  

For consistency of coding conventions, UI design, and common knowledge, we plan to begin work for Project 4 with a paired-programming approach.  By working initially in pairs and in person, and switching off pairs with one person who previously worked on the category working with another member who did not, our team will stimulate discussion and conscientiousness in our programming, learn each others' styles better and agree on a common style, and promote better communication and team cohesion.  This comes at an initial cost of efficiency, as scheduling and pace of work will be slower initially due to this approach; however, we believe that this will save much more valuable time later on down the road by avoiding potential conflicts, misunderstandings, or code convention clashes.

By the time we are working on Project 5, we should be well into the workflow and pace of our project, and be well meshed as a team, able to work on individual portions of the project while maintaining team style and vision.  

## Milestone 4: Mon, 13 Nov

### Habit Activities: 
- [x] Use Case 1: AddNewHabit 

- [x] Use Case 2: ViewHabit 

- [x] Use Case 3: EditHabit 

- [x] Use Case 4: DeleteHabit

### User Home View: 
- [x] Use Case 5: ViewTodaysHabits 

### Habit Event Activities: 
- [x] Use Case 7: AddHabitEvent 

- [x] Use Case 8: ViewHabitEvent

- [x] Use Case 9: EditHabitEvent

- [x] Use Case 10: DeleteHabitEvent

### User Activities: 
- [x] Use Case 11: AddUserAccount

- [x] Use Case 12: ViewHabitHistory 

- [x] Use Case 13: ViewFilteredHabitHistory

- [x] Use Case 14: ViewSearchedHabitHistory


## Milestone 5: Mon, 4 Dec

### User Home View
- [x] Use Case 6: ViewHabitsOverview

### Map Activities: 
- [x] Use Case 15: ViewMappedHabitHistory

- [x] Use Case 16: ViewMappedFriendsHistory

- [x] Use Case 17: ViewMappedLocalHabitHistory

### Friend Activities: 
- [x] Use Case 18: SearchForFriends

- [x] Use Case 19: SendFollowRequest

- [x] Use Case 20: ApproveFollowRequest

- [x] Use Case 21: ViewFriendsHabitHistory
