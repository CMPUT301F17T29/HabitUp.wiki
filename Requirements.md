| **Use Case** |1: AddNewHabit |
|:--- | --- |
| **Related User Story** | US 01.01.01, US 01.02.01, US 01.06.01, |
| **Participating Actors** | User |
| **Goal** | User adds a new type of Habit |
| **Trigger** | User chooses the New Habit option | 
| **Precondition** | User knows the name of the Habit, reason for the Habit, a date to start, and what days of the week it should occur |
| **Postcondition** | On success, new Habit is stored and a success message is displayed |
| **Basic Flow** | 1. The system prompts the User to enter a name for the Habit
|                | 2. The User enters a name for the Habit
|                | 3. The system prompts the User to enter a reason for the Habit
|                | 4. The User enters a reason for the Habit
|                | 5. The system prompts the User to enter a start date for the Habit
|                | 6. The User selects a start date for their Habit from a calendar
|                | 7. The system prompts the User to select the days of the week for the Habit to occur
|                | 8. The User selects which days of the week the Habit should occur
|                | 9. System stores habit information
|                | 10. System displays success message |
| **Exceptions** | 2.  Habit name already exists
|                |     * System displays an error
|                |     * System returns to step 1
|                | 2.  Habit name is over 20 characters
|                |     * System displays an error
|                |     * System returns to step 1
|                | 2.  Habit name not provided
|                |     * System prompts user for mandatory habit name
|                | 4.  Reason not provided
|                |     * System prompts user for mandatory reason
|                | 6.  Start date not provided
|                |     * System prompts user for mandatory start date
|                | 6.  Start date before today
|                |     * System prompts user that start date must be at least today
|                | 8.  Days of the week not provided
|                |     * System prompts user for mandatory days of the week |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |


| **Use Case** |2: ViewHabit |
|:--- | --- |
| **Related User Story** | US 01.03.01 | 
| **Participating Actors** | User |
| **Goal** | User views Habit details |
| **Trigger** | User chooses the View Habit option| 
| **Precondition** | 1. User knows which Habit they want to view
|                  | 2. The Habit exists|
| **Postcondition** | On Success the user views the details of the Habit |
| **Basic Flow** | Displays habit info |
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** |3: EditHabit |
|:--- | --- |
| **Related User Story** | US 01.04.01 |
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
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 4: DeleteHabit |
|:--- | --- |
| **Related User Story** | US 01.05.01|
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
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 5: ViewTodaysHabits |
|:--- | --- |
| **Related User Story** | US 01.07.01 |
| **Participating Actors** | User |
| **Goal** | User views habits that they have to do for today |
| **Trigger** | User chooses the ViewTodaysHabits option | 
| **Precondition** |User has habit event for today|
| **Postcondition** |On success, User can view the today habit event|
| **Basic Flow** |Display today habit event|
| **Exceptions** ||
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 6: ViewHabitOverview |
|:--- | --- |
| **Related User Story** | US 01.08.01|
| **Participating Actors** | User |
| **Goal** | User views a graphical and statistical habit status indicator |
| **Trigger** | User choose the ViewHabitOverview option | 
| **Precondition** |User has habits|
| **Postcondition** |On success, User can view the detail of habit|
| **Basic Flow** |Display User’s habit including how closely I am following its plan|
| **Exceptions** ||
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 7: AddHabitEvent |
|:--- | --- |
| **Related User Story** | US 02.01.01 |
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
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 8: ViewHabitEvent |
|:--- | --- |
| **Related User Story** | US 02.04.01|
| **Participating Actors** | User |
| **Goal** | User views the details of a HabitEvent |
| **Trigger** | User choose the ViewHabitEvent option | 
| **Precondition** |1.User knows which habit event they want to view|
|                  |2.Habit Event exist|
| **Postcondition** |On success, user can view the detail of habit event|
| **Basic Flow** |Display the detail of habit event they select |
| **Exceptions** ||
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 9: EditHabitEvent |
|:--- | --- |
| **Related User Story** | US 02.05.01|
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
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 11: AddProfile |
|:--- | --- |
| **Related User Story** | US 03.01.01|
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
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 12: ViewHabitHistory |
|:--- | --- |
| **Related User Story** | US 04.01.01|
| **Participating Actors** | User |
| **Goal** | User views their Habit history |
| **Trigger** | User chooses the ViewHabitHistory option| 
| **Precondition** | User wants to view their habit history|
| **Postcondition** | On Success system displays a reverse chronological order of the habit history|
| **Basic Flow** | System displays the list of habit history|
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 13: ViewFilteredHabitHistory |
|:--- | --- |
| **Related User Story** | US 04.02.01|
| **Participating Actors** | User |
| **Goal** | User views a Habit history filtered by Habit |
| **Trigger** | User chooses the ViewFilteredHabitHistory option| 
| **Precondition** | User knows which particular type they want to search in habit history|
| **Postcondition** | On success, system displays the list of habit history, filtered by habit type in reverse chronological order|
| **Basic Flow** | System displays the list of habit history filtered by a particular type|
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 14: ViewSearchedHabitHistory |
|:--- | --- |
| **Related User Story** | US 04.03.01|
| **Participating Actors** | User |
| **Goal** | User views a filtered Habit history based on a string to search in Habit event comments |
| **Trigger** | User choose the ViewSearchedHabitHistory option| 
| **Precondition** | User knows which string they want to search in habit event comments.|
| **Postcondition** | On success, system displays the list of habit event|
| **Basic Flow** | System displays the list of habit event filtered by comments|
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 15: ViewMappedHabitHistory |
|:--- | --- |
| **Related User Story** | US 06.02.01|
| **Participating Actors** | User |
| **Goal** | User views a map with their Habit history mapped onto it |
| **Trigger** | User choose the ViewMappedHabitHistory option| 
| **Precondition** | User knows which habit events they want to see maps|
| **Postcondition** | On success, system displays a map with the user Habit history location mapped onto it|
| **Basic Flow** | System displays a map with the list of habit history from filtered habit history list.|
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 16: ViewMappedFriendsHabitHistory |
|:--- | --- |
| **Related User Story** | US 06.03.01|
| **Participating Actors** | User |
| **Goal** | User views a map with their Friends’ Habit history mapped onto it |
| **Trigger** | User choose the ViewMappedFriendsHabitHistory option| 
| **Precondition** | 1. User has friends.
|                  | 2. User knows they want to see their friends' habit history|
| **Postcondition** | On success, system displays a map with their Friends Habit history mapped onto it|
| **Basic Flow** | System displays a map with their friends’ list of habit history from habit history list.|
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 17: ViewMapLocalHistory |
|:--- | --- |
| **Related User Story** | US 06.04.01|
| **Participating Actors** | User |
| **Goal** | User views a map with all the Habit history from the User and their Friends mapped onto it within 5km of my current location |
| **Trigger** | User choose the ViewMapLocalHistory option| 
| **Precondition** | User knows they want to see a map with all the Habit history from the User and their Friends mapped onto it within 5km of my current location|
| **Postcondition** | On success, system displays a map with the user and their friends location|
| **Basic Flow** | System displays a map with himself and their friends’ list of habit history from habit history list.|
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 18: SearchForFriends |
|:--- | --- |
| **Related User Story** | US 05.01.01|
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
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 19: SendFollowRequest |
|:--- | --- |
| **Related User Story** | US 05.01.01|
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
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 20: ApproveFollowRequest |
|:--- | --- |
| **Related User Story** | US 05.02.01|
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
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 21: ViewFriendsHabitHistory |
|:--- | --- |
| **Related User Story** | US 05.03.01|
| **Participating Actors** | User |
| **Goal** | User views a Habit history list from the Friends they are following |
| **Trigger** | User choose the ViewFriendsHabitHistory option| 
| **Precondition** | User wants to view followed friends habit history |
| **Postcondition** | System displays all habit event of followers ordered by identifier |
| **Basic Flow** | 1. System prompts the user to choose the ViewFriendsHabitHistory option
|                | 2. User chooses this option
|                | 3. System displays all habit event of followers ordered by identifier |
| **Exceptions** |  |
| **Qualities** |  |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |
