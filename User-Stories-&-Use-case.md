## User Stories
**Habits**

+ US 01.01.01
As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start.

+ US 01.02.01
As a participant, I want a habit to have a plan for what days of the week it should regularly occur.

+ US 01.03.01
As a participant, I want to view a given habit and its details.

+ US 01.04.01
As a participant, I want to edit the details of a habit of mine.

+ US 01.05.01
As a participant, I want to delete a habit of mine.

+ US 01.06.01
As a participant, I want a habit title to be no more than 20 characters and habit reason to be no more than 30 characters.

+ US 01.07.01
As a participant, I want to see what habits I need to do today.

+ US 01.08.01
As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.

**Habit Events**

+ US 02.01.01
As a participant, I want to add a habit event to my habit history when I have done a habit as planned.

+ US 02.02.01
As a participant, I want a habit event to have an optional comment of no more than 20 characters.

+ US 02.03.01
As a participant, I want a habit event to have an optional photograph to record what happened.

+ US 02.04.01
As a participant, I want to view a given habit event and all its available details.

+ US 02.05.01
As a participant, I want to edit the details of a habit event of mine.

+ US 02.06.01
As a participant, I want to delete a habit event of mine.

+ US 02.07.01
As a system administrator, I want the storage for each photographic image to be under 65536 bytes.

**Profile**

+ US 03.01.01
As a participant, I want to be uniquely identifiable.

**Habit History**

+ US 04.01.01
As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first).

+ US 04.02.01
As a participant, I want to filter my habit history list to show only a particular type of habit.

+ US 04.03.01
As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.

**Habit Following and Sharing**

+ US 05.01.01
As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event.

+ US 05.02.01
As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.

+ US 05.03.01
As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title.

**Geolocation and Maps**

+ US 06.01.01
As a participant, I want to optionally attach my current location to a habit event.

+ US 06.02.01
As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.

+ US 06.03.01
As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.

+ US 06.04.01
As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.

**Offline Behavior**

+ US 07.01.01
As a participant, I want to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.

## Use Case
|US 01.01.01|  |
|:--- | --- |
| **Use Case Number** |1  |
| **Use Case Name** | AddNewHabit |
| **Participating Actors** | User |
| **Goal** | User adds a new type of habit |
| **Trigger** | User chooses the New Habit option| 
| **Precondition** | User knows the name of the habit, reason for the habit, a date to start, and what days of the week it should occur|
| **Postcondition** | On success, new habit is stored and a success message is displayed|
| **Basic Flow** |1.The system prompts the User to enter for the habit: 
|                |1.a name (max 20 chars) 
|                |1.b reason
|                |1.c start date
|                |1.d days of the week for the habit to occur
|                |2.User enters habit information
|                |3.System stores habit information
|                |4.System displays success message
| **Exceptions** | 1a.  Habit name already exists
|                |System displays an error
|                |System returns to step 1
|                |1a.  Habit name not provided
|                |System prompts user for mandatory habit name
|                |1b.  Reason not provided
|                |System prompts user for mandatory reason
|                |1c.  Start date not provided
|                |System prompts user for mandatory start date
|                |1c.  Start date before today
|                |System prompts user that start date must be at least today
|                |1d.  Days of the week not provided
|                |System prompts user for mandatory days of the week


|US 01.03.01 |  |
|:--- | --- |
| **Use Case Number** |2  |
| **Use Case Name** | ViewHabit |
| **Participating Actors** | User |
| **Goal** | User views Habit details |
| **Trigger** | User chooses the View Habit option| 
| **Precondition** | 1. User knows which Habit they want to view
|                  | 2. The Habit exists|
| **Postcondition** | On Success the user views the details of the Habit |
| **Basic Flow** | Displays habit info |
| **Exceptions** |  |

|US 01.04.01| |
|:--- | --- |
| **Use Case Number** |3  |
| **Use Case Name** | EditHabit |
| **Participating Actors** | User |
| **Goal** | User edit a habit |
| **Trigger** | User choose the EditHabit option| 
| **Precondition** | 1.User knows which habit they want to edit|
|                  | 2.The Habit exists|
| **Postcondition** | On success, modified habit is stored and a success message is displayed|
| **Basic Flow** |Display habit info
|                |User modifies habit information
|                |System stores habit info
|                |System displays success message
| **Exceptions** | 1.Edit habit name to the name has existed
|                | 1.1 System display an error


|US 01.05.01|  |
|:--- | --- |
| **Use Case Number** |4  |
| **Use Case Name** | DeleteHabit |
| **Participating Actors** | User |
| **Goal** | The selected Habit is deleted |
| **Trigger** |User chooses the delete option| 
| **Precondition** |1.User knows which habit they want to delete|
|                  |2.The Habit exists|
| **Postcondition** |On success: 
|                   |   1.The habit is deleted|
|                   |   2.Any habit events associated with the habit are deleted|
| **Basic Flow** |1.System warns user that any habit events associated with the habit will also be deleted|
|                |2.System prompts user to proceed|
|                |3.System updates habit information|
|                |4.System displays success message|
| **Exceptions** |1.User cancels the deletion|
|                |2.System returns to the previous screen|

|US 01.07.01 |  |
|:--- | --- |
| **Use Case Number** |5  |
| **Use Case Name** | ViewTodaysHabits |
| **Participating Actors** | User |
| **Goal** | User views habits that they have to do for today |
| **Trigger** | User chooses the ViewTodaysHabits option | 
| **Precondition** |User has habit event for today|
| **Postcondition** |On success, User can view the today habit event|
| **Basic Flow** |Display today habit event|
| **Exceptions** ||

|US 01.08.01|  |
|:--- | --- |
| **Use Case Number** |6  |
| **Use Case Name** | ViewHabitOverview |
| **Participating Actors** | User |
| **Goal** | User views a graphical and statistical habit status indicator |
| **Trigger** | User choose the ViewHabitOverview option | 
| **Precondition** |User has habits|
| **Postcondition** |On success, User can view the detail of habit|
| **Basic Flow** |Display User’s habit including how closely I am following its plan|
| **Exceptions** ||

|US 02.01.01 |  |
|:--- | --- |
| **Use Case Number** |7  |
| **Use Case Name** | AddHabitEvent |
| **Participating Actors** | User |
| **Goal** | User adds a HabitEvent |
| **Trigger** | User choose the AddHabitEvent option | 
| **Precondition** |User knows which habit they select and they want to add habit events including comments(optional) and photograph(optional)|
| **Postcondition** |On success, new habit event is stored and a success message is displayed|
| **Basic Flow** |1.System prompts the User to enter for the habit: |
|                |    a.comments(optional)|
|                |    b.photograph(optional)|
|                |    c.Current location(optional)|
|                |2.User enters habit event information|
|                |3.System stores habit event information|
|                |4.System displays success message|
| **Exceptions** ||

|US 02.04.01|  |
|:--- | --- |
| **Use Case Number** |8  |
| **Use Case Name** | ViewHabitEvent |
| **Participating Actors** | User |
| **Goal** | User views the details of a HabitEvent |
| **Trigger** | User choose the ViewHabitEvent option | 
| **Precondition** |1.User knows which habit event they want to view|
|                  |2.Habit Event exist|
| **Postcondition** |On success, user can view the detail of habit event|
| **Basic Flow** |Display the detail of habit event they select |
| **Exceptions** ||


|US 02.05.01|  |
|:--- | --- |
| **Use Case Number** |9  |
| **Use Case Name** | EditHabitEvent |
| **Participating Actors** | User |
| **Goal** | User edits the details of a HabitEvent |
| **Trigger** |User choose the EditHabitEvent option| 
| **Precondition** | 1.User knows which HabitEvent they want to view
|                  | 2.The HabitEvent exists|
| **Postcondition** | On success, modified habit event is stored and a success message is displayed |
| **Basic Flow** | 1.Display habit event info|
|                | 2.User modifies habit event information (comments, photograph,current location)|
|                | 3.System stores habit event info |
|                |  4.System displays success message|
| **Exceptions** |  |

|US 03.01.01|  |
|:--- | --- |
| **Use Case Number** |11  |
| **Use Case Name** | AddProfile |
| **Participating Actors** | User |
| **Goal** | User defines their Profile |
| **Trigger** | User chooses the AddProfile option| 
| **Precondition** | User wants to define their profile|
| **Postcondition** | On Success the new profile is created|
| **Basic Flow** | 1. The system prompts user to create their profile: 
|                | a. Username
|                | 2. System stores their profile information
|                | 3. System displays success message |
| **Exceptions** | If username is not unique, system display a warning message |

|US 04.01.01|  |
|:--- | --- |
| **Use Case Number** |12  |
| **Use Case Name** | ViewHabitHistory |
| **Participating Actors** | User |
| **Goal** | User views their Habit history |
| **Trigger** | User chooses the ViewHabitHistory option| 
| **Precondition** | User wants to view their habit history|
| **Postcondition** | On Success system displays a reverse chronological order of the habit history|
| **Basic Flow** | System displays the list of habit history|
| **Exceptions** |  |

|US 04.02.01|  |
|:--- | --- |
| **Use Case Number** |13  |
| **Use Case Name** | ViewFilteredHabitHistory |
| **Participating Actors** | User |
| **Goal** | User views a Habit history filtered by Habit |
| **Trigger** | User chooses the ViewFilteredHabitHistory option| 
| **Precondition** | User knows which particular type they want to search in habit history|
| **Postcondition** | On success, system displays the list of habit history, filtered by habit type in reverse chronological order|
| **Basic Flow** | System displays the list of habit history filtered by a particular type|
| **Exceptions** |  |


|US 04.03.01|  |
|:--- | --- |
| **Use Case Number** |14  |
| **Use Case Name** | ViewSearchedHabitHistory |
| **Participating Actors** | User |
| **Goal** | User views a filtered Habit history based on a string to search in Habit event comments |
| **Trigger** | User choose the ViewSearchedHabitHistory option| 
| **Precondition** | User knows which string they want to search in habit event comments.|
| **Postcondition** | On success, system displays the list of habit event|
| **Basic Flow** | System displays the list of habit event filtered by comments|
| **Exceptions** |  |

|US 06.02.01|  |
|:--- | --- |
| **Use Case Number** |15  |
| **Use Case Name** | ViewMappedHabitHistory |
| **Participating Actors** | User |
| **Goal** | User views a map with their Habit history mapped onto it |
| **Trigger** | User choose the ViewMappedHabitHistory option| 
| **Precondition** | User knows which habit events they want to see maps|
| **Postcondition** | On success, system displays a map with the user Habit history location mapped onto it|
| **Basic Flow** | System displays a map with the list of habit history from filtered habit history list.|
| **Exceptions** |  |

|US 06.03.01|  |
|:--- | --- |
| **Use Case Number** |16  |
| **Use Case Name** | ViewMappedFriendsHabitHistory |
| **Participating Actors** | User |
| **Goal** | User views a map with their Friends’ Habit history mapped onto it |
| **Trigger** | User choose the ViewMappedFriendsHabitHistory option| 
| **Precondition** | 1. User has friends.
|                  | 2. User knows they want to see their friends' habit history|
| **Postcondition** | On success, system displays a map with their Friends Habit history mapped onto it|
| **Basic Flow** | System displays a map with their friends’ list of habit history from habit history list.|
| **Exceptions** |  |

|US 06.04.01|  |
|:--- | --- |
| **Use Case Number** |17  |
| **Use Case Name** | ViewMapLocalHistory |
| **Participating Actors** | User |
| **Goal** | User views a map with all the Habit history from the User and their Friends mapped onto it within 5km of my current location |
| **Trigger** | User choose the ViewMapLocalHistory option| 
| **Precondition** | User knows they want to see a map with all the Habit history from the User and their Friends mapped onto it within 5km of my current location|
| **Postcondition** | On success, system displays a map with the user and their friends location|
| **Basic Flow** | System displays a map with himself and their friends’ list of habit history from habit history list.|
| **Exceptions** |  |

|US 05.01.01|  |
|:--- | --- |
| **Use Case Number** |18  |
| **Use Case Name** | SearchForFriends |
| **Participating Actors** | User |
| **Goal** | User searches for friends to follow |
| **Trigger** | User choose the SearchForFriends option| 
| **Precondition** | 1. User knows which person they want to follow
|                  | 2. This person exists |
| **Postcondition** | On success, follow info is stored and a success message is displayed|
| **Basic Flow** | 1. System prompts the User to enter their friend name they want to follow
|                | 2. User enters their friends' name
|                | 3. System search this name in the profile list
|                | 4. System displays the search results|
| **Exceptions** |  |

|US 05.01.01|  |
|:--- | --- |
| **Use Case Number** |19  |
| **Use Case Name** | SendFollowRequest |
| **Participating Actors** | User |
| **Goal** | User sends a follow request to another User |
| **Trigger** | User choose the SendFollowRequest option| 
| **Precondition** | User knows which person they want to send follow request message |
| **Postcondition** | On success, system display sending request messages success message|
| **Basic Flow** | 1. System prompts the user to choose the SendFollowRequest option
|                | 2. User choose SendFollowRequest option
|                | 3. System send message to the other user
|                | 4. Waiting for that User decision|
| **Exceptions** |  |

|US 05.02.01|  |
|:--- | --- |
| **Use Case Number** |20  |
| **Use Case Name** | ApproveFollowRequest |
| **Participating Actors** | User |
| **Goal** | User approves a follow request from another User |
| **Trigger** | User choose the ApproveFollowRequest option| 
| **Precondition** | 1. Someone has sent a follow request to user
|                  | 2. User approves the follow request |
| **Postcondition** | System display success message|
| **Basic Flow** | 1. User get follow request
|                | 2. User approve the request
|                | 3. System stores the user's decision
|                | 4. System display success message|
| **Exceptions** |  |

|US 05.03.01|  |
|:--- | --- |
| **Use Case Number** |21  |
| **Use Case Name** | ViewFriendsHabitHistory |
| **Participating Actors** | User |
| **Goal** | User views a Habit history list from the Friends they are following |
| **Trigger** | User choose the ViewFriendsHabitHistory option| 
| **Precondition** | User wants to view followed friends habit history |
| **Postcondition** | System displays all habit event of followers ordered by identifier |
| **Basic Flow** | 1. System prompts the user to choose the ViewFriendsHabitHistory option
|                | 2. User chooses this option
|                | 3. System displays all habit event of followers ordered by identifier |
| **Exceptions** |  |

