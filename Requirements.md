| **Use Case** |1: AddNewHabit |
|:--- | :--- |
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
| **Exceptions** | If a Constraint is violated, the System displays an error message and prompts the User to correct their inputs before proceeding. |
| **Qualities** | System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored. |
| **Constraints** | 2a. Habit name is required |
|                 | 2b. Habit name must be unique |
|                 | 2c. Habit name must not be more than 20 characters |
|                 | 4a. Habit reason is required |
|                 | 4b. Habit reason must not be more than 30 characters |
|                 | 6a. Start date is required |
|                 | 6b. Start date must be on today's date or later |
|                 | 8a. At least one day of the week must be selected |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |


| **Use Case** |2: ViewHabit |
|:--- | :--- |
| **Related User Story** | US 01.03.01 | 
| **Participating Actors** | User |
| **Goal** | User views Habit details |
| **Trigger** | User chooses the View Habit option| 
| **Precondition** | User knows which Habit they want to view; Habit must exist |
| **Postcondition** | On Success the user views the details of the Habit |
| **Basic Flow** | System displays Habit info |
| **Exceptions** |  |
| **Qualities** | System is responsive and reactive. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 3: EditHabit |
|:--- | :--- |
| **Related User Story** | US 01.04.01, US 01.06.01 |
| **Participating Actors** | User |
| **Goal** | User edits a Habit |
| **Trigger** | User chooses the Edit Habit option | 
| **Precondition** | 1. User knows which habit they want to edit |
|                  | 2. The Habit exists |
| **Postcondition** | On success, modified Habit is stored and a success message is displayed |
| **Basic Flow** | 1. System displays Habit name
|                | 2. User optionally modifies Habit name
|                | 3. System displays Habit reason
|                | 4. User optionally modifies Habit reason
|                | 5. System displays Habit start date
|                | 6. User optionally modifies Habit start date
|                | 7. System displays Habit days of the week
|                | 8. User optionally modifies Habit days of the week
|                | 9. System stores habit info
|                | 10. System displays success message
| **Exceptions** | If a Constraint is violated, the System displays an error message and prompts the User to correct their inputs before proceeding. |
| **Qualities** | System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored. |
| **Constraints** | 2a. Habit name is required |
|                 | 2b. Habit name must be unique |
|                 | 2c. Habit name must not be more than 20 characters |
|                 | 4a. Habit reason is required |
|                 | 4b. Habit reason must not be more than 30 characters |
|                 | 6a. Start date is required |
|                 | 6b. Start date must be on original start date or later |
|                 | 8a. At least one day of the week must be selected |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 4: DeleteHabit |
|:--- | :--- |
| **Related User Story** | US 01.05.01|
| **Participating Actors** | User |
| **Goal** | The selected Habit is deleted |
| **Trigger** | User chooses the Delete Habit option|  
| **Precondition** | 1. User knows which Habit they want to delete |
|                  | 2. The Habit exists |
| **Postcondition** |On success: 
|                   |   1. The Habit is deleted |
|                   |   2. Any HabitEvents associated with the Habit are deleted |
| **Basic Flow** | 1. System warns User that any HabitEvents associated with the Habit will also be deleted |
|                | 2. System prompts User to proceed |
|                | 3. System removes Habit |
|                | 4. System removes all associated HabitEvents |
|                | 5. System displays success message |
| **Exceptions** | 2. User cancels the deletion |
|                |    * System returns to the previous screen |
| **Qualities** | System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 5: ViewTodaysHabits |
|:--- | :--- |
| **Related User Story** | US 01.07.01 |
| **Participating Actors** | User |
| **Goal** | User views Habits that they have to do for today |
| **Trigger** | User chooses the ViewTodaysHabits option | 
| **Precondition** | Habit(s) is/are set for a day of the week that corresponds to today |
| **Postcondition** | On success, User views the Habit list for today |
| **Basic Flow** | 1. System displays Habits |
| **Exceptions** | 1. No Habits are set for today |
|                |    * System displays a message stating that no Habits are set for today |
| **Qualities** | System is responsive and reactive. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 6: ViewHabitOverview |
|:--- | :--- |
| **Related User Story** | US 01.08.01|
| **Participating Actors** | User |
| **Goal** | User views a graphical and statistical Habit status indicator |
| **Trigger** | User choose the ViewHabitOverview option | 
| **Precondition** | User has Habits |
| **Postcondition** | On success, User views the stats of their Habits |
| **Basic Flow** | 1. System displays User Habit statistics |
| **Exceptions** |  |
| **Qualities** | System is responsive and reactive. |
| **Constraints** |  |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 7: AddHabitEvent |
|:--- | :--- |
| **Related User Story** | US 02.01.01, US 02.07.01 |
| **Participating Actors** | User, System Administrator |
| **Goal** | User adds a HabitEvent |
| **Trigger** | User chooses the AddHabitEvent option | 
| **Precondition** | User knows the Habit for which they want to add a HabitEvent |
| **Postcondition** | On success, new HabitEvent is stored and a success message is displayed |
| **Basic Flow** | 1. System prompts the User to select the corresponding Habit for the HabitEvent |
|                | 2. User selects the HabitEvent
|                | 3. System prompts the User to enter a comment
|                | 4. User optionally enters a comment
|                | 5. System prompts the user to attach a photograph
|                | 6. User optionally attaches a photograph from the camera or photo library
|                | 7. System prompts the user to identify a location
|                | 8. User optionally enables location tagging
|                | 9. System creates and stores HabitEvent |
|                | 10. System displays success message |
| **Exceptions** | 4. Comment contains inadmissible characters |
|                |    * System displays an error message and prompts the User to correct the comment input |
|                | 6. Photo is corrupt or cannot be attached |
|                |    * System displays an error message and prompts the User to select another photo |
|                | 8. Location data is disabled or cannot be retrieved |
|                |    * System displays an error message and notifies the User that location tagging was unsuccessful |
| **Qualities** | System is responsive and reactive. If offline, system stores data locally to sync when connectivity is restored. |
| **Constraints** | 4a. Comment must be no more than 20 characters |
|                 | 6a. Photo must be less than 65536 bytes |
|                 | 8a. Location data must be active and available |
| **Includes** |  |
| **Extends** |  |
| **Related Artifacts** |  |
| **Notes** |  |
| **Open Issues** |  |

| **Use Case** | 8: ViewHabitEvent |
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
|:--- | :--- |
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
