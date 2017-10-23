# Overall Breakdown:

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
- [ ] Use Case 1: AddNewHabit - _Assigned @someone1, @someone2_
   * Class: Habit
   * View: HabitList, AddHabit

- [ ] Use Case 2: ViewHabit - _Assigned @someone2, @someone3_
   * Class: Habit
   * View: ViewEditHabit

- [ ] Use Case 3: EditHabit - _Assigned @someone3, @someone4_
   * Class: Habit
   * View: ViewEditHabit

- [ ] Use Case 4: DeleteHabit - _Assigned @someone4, @someone5_
   * Class: Habit
   * View: HabitList

### User Home View: 
- [ ] Use Case 5: ViewTodaysHabits - _Assigned @barboza, @someone2_
   * Class: Habit
   * View: UserHomeView

### Habit Event Activities: 
- [ ] Use Case 7: AddHabitEvent - _Assigned @someone1, @someone2_
   * Class: HabitEvent
   * View: HabitHistory
      - View: AddHabitEvent

- [ ] Use Case 8: ViewHabitEvent - _Assigned @someone2, @someone3_
   * Class: HabitEvent
   * View: ViewEditHabitEvent

- [ ] Use Case 9: EditHabitEvent - _Assigned @someone3, @someone4_
   * Class: HabitEvent
   * View: ViewEditHabitEvent

- [ ] Use Case 10: DeleteHabitEvent - _Assigned @someone4, @someone5_
   * Class: HabitEvent
   * View: HabitHistory

### User Activities: 
- [ ] Use Case 11: AddUserAccount - _Assigned @someone1, @someone2_
   * Class: UserAccount
   * View: Login
   * View: Signup
   * View: UserHomeView

- [ ] Use Case 12: ViewHabitHistory - _Assigned @someone2, @someone3_
   * Class: HabitEvent
   * View: UserHabitHistory

- [ ] Use Case 13: ViewFilteredHabitHistory - _Assigned @someone3, @someone4_
   * Class: HabitEvent
   * View: UserHabitHistory

- [ ] Use Case 14: ViewSearchedHabitHistory - _Assigned @someone4, @someone5_
   * Class: HabitEvent
   * View: UserHabitHistory



## Milestone 5: Mon, 4 Dec

### User Home View
- [ ] Use Case 6: ViewHabitsOverview - _Assigned @someone1_
   * Class: Habit
   * View: ViewHabitStats

### Map Activities: 
- [ ] Use Case 15: ViewMappedHabitHistory - _Assigned @someone2_
   * Class: HabitEvent
   * View: ViewMap

- [ ] Use Case 16: ViewMappedFriendsHistory - _Assigned @someone3_
   * Class: HabitEvent
   * View: ViewMap

- [ ] Use Case 17: ViewMappedLocalHabitHistory - _Assigned @someone4_
   * Class: HabitEvent
   * View: ViewMap

### Friend Activities: 
- [ ] Use Case 18: SearchForFriends - _Assigned @someone5_
   * Class: UserProfile
   * View: FindFriends

- [ ] Use Case 19: SendFollowRequest - _Assigned @someone1_
   * Class: UserProfile, FollowRequest
   * View: FindFriends

- [ ] Use Case 20: ApproveFollowRequest - _Assigned @someone2_
   * Class: UserProfile, FollowRequest
   * View: UserFollowRequests

- [ ] Use Case 21: ViewFriendsHabitHistory - _Assigned @someone3_
   * Class: UserProfile, Habit
   * View: FriendsHabitHistory