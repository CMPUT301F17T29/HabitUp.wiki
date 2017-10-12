Template - copy and paste the following markdown, then edit the information between <Angle Brackets>:

    ### Use Case #<Number>: <Use Case Name>
    * **Participating Actors**: <Actors>
    * **Goal**: <Goal>
    * **Trigger**: <Trigger>
    * **Precondition**:  <Precondition(s): nested ul if more than one>
    * **Postcondition**:  <Postcondition(s): nested ul if more than one>
    * **Basic Flow**:
        1. Stuff
        2. Things
    * **Exceptions**:
        1. Stuff
           1. Things
        2. Things
           1. Stuff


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

|US |  |
|:--- | --- |
| **Use Case Number** |10  |
| **Use Case Name** | DeleteHabitEvent |
| **Participating Actors** | User |
| **Goal** | User deletes a HabitEvent |
| **Trigger** | User chooses the DeleteHabitEvent option| 
| **Precondition** | 1.User knows which HabitEvent they want to view
|                  | 2.The HabitEvent exists|
| **Postcondition** | On Success the HabitEvent is deleted |
| **Basic Flow** | 1. System prompts user to proceed
|                | 2. System updates habit event information
|                | 3. System displays success message |
| **Exceptions** |  |

|US |  |
|:--- | --- |
| **Use Case Number** |11  |
| **Use Case Name** | AddProfile |
| **Participating Actors** | User |
| **Goal** | User defines their Profile |
| **Trigger** | User chooses the AddProfile option| 
| **Precondition** | User wants to define their profile|
| **Postcondition** | On Success the new profile is created|
| **Basic Flow** | 1. System prompts user to create their profile: 
|                | a. User name
|                | 2. System stores their profile information
|                | 3. System displays success message |
| **Exceptions** | If username is not unique, system display a warning message |

|US |  |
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

|US |  |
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

