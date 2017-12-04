## License

HabitUp is an Open Source software made available through the GNU General Public License Version 3 (GNU GPLv3).  

>    HabitUp: level up for good, consistent habit completion!
>    Copyright (C) 2017  Luis Alido, Shari Barboza, Jeff Cho, Ty Heise, Shuyang Li
>
>    This program is free software: you can redistribute it and/or modify
>    it under the terms of the GNU General Public License as published by
>    the Free Software Foundation, either version 3 of the License, or
>    (at your option) any later version.
>
>    This program is distributed in the hope that it will be useful,
>    but WITHOUT ANY WARRANTY; without even the implied warranty of
>    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
>    GNU General Public License for more details.
>
>    You should have received a copy of the GNU General Public License
>    along with this program.  If not, see <http://www.gnu.org/licenses/>.

## Reuse Statement
* **[JestDroid for ElasticSearch](https://github.com/searchbox-io/Jest/tree/master/jest-droid)** 
   * Used IAW Apache License v2.0 - Copyright 2013 www.searchly.com
   * Version 2.0.1
   * JAR obtained from lab GitHub repo

* **[Robotium Solo for Intent Testing](https://github.com/RobotiumTech/robotium/releases/tag/robotium-5.6.3)**
   * Used IAW Apache License v2.0 - Copyright www.robotium.org
   * Version 5.6.3
   * Library dependency in Android Studio

* **[CircleImageView for Profile Photo](https://github.com/hdodenhof/CircleImageView)**
   * Used IAW Apache License v2.0 - Copyright 2014 - 2017 Henning Dodenhof
   * Version 2.2.0
   * Library dependency in Android Studio

* **[MPAndroidChart for Habit Stats](https://github.com/PhilJay/MPAndroidChart)**
   * Used IAW Apache License v2.0 - Copyright 2016 Philipp Jahoda
   * Version 3.0.2
   * Library dependency in Android Studio

* **Other Packages Used from Android**:
   * AppCompat v26.+
   * Constraint-Layout v1.0.2
   * Design v26.1.0
   * CardView v26.0+
   * RecyclerView v26.0+
   * Support-Vector-Drawable 26.+
   * JUnit v4.12
   * Support-Annotations v26.1.0
   * Test Runner v1.0.1
   * Play-Services-Maps v11.0.4
   * Play-Services-Base v11.0.4
   * Play-Services-Location v11.0.4
   * Android-Gif-Drawable v1.2.8

## Glossary

* **User**: a User refers to a human end-user of the application, who invoke methods and interactions on the application (adapted from Wikipedia definition of [End User](https://en.wikipedia.org/wiki/User_(computing)#End_user))

* **User Account**: a User Account is the system's way of storing and interacting with Users.  A User Account has Levels, Attributes, a unique username, a display name, and optionally a photo.  It is associated with Habits, and HabitEvents.  As Users and User Accounts are very closely linked concepts, the documentation will sometimes refer to both with the umbrella term of User.  However, semantically, the User is the external agent invoking methods and interactions and the User Account is a system implementation which represents the User.

* **Sign Up**: the process of creating a new User Account.  Once signed up, a User can sign in to the app using their unique username, and access all of their stored data.

* **User Profile**: the User Profile refers to the information about the UserAccount, often in the context of a UI view.  For example, the home view displays the User's photo, real name, current level, and Attribute statistics: this is their User Profile.

* **Friend**: a User Account that is not the User's which the User follows.  Friendships are not automatically reciprocated; User A can be a Friend of User B but not vice versa.

* **Follow**: following refers to the act of adding a User Account as a Friend.  A User can send a follow request to another User Account, and if that request is approved, that User Account is added as a Friend of the User.

* **Habit**: a Habit is defined as a category of planned actions which can be undertaken by the user on defined days of the week; examples include "Go to the gym on Mon Wed Fri" or "review class readings every Tue".  A Habit necessarily also represents the forecasting of actions to be taken on those days, but those actions are not considered completed until a HabitEvent is created for them.

* **Habit Statistics**: Habit Statistics denote the User's progress in a specific Habit measured by how many times the Habit was completed according to the schedule, as measured from the Habit's set start date.  The statistics also track how many times a Habit was completed outside of the intended schedule, counting these as extras.  If a User completes the Habit on every scheduled date since its start, they would be said to have a 100% rate on that Habit.

* **HabitEvent**: a HabitEvent describes a specific instance of the Habit on a specific date, where a HabitEvent exists only for actions completed, not projected.  For example, there could be a HabitEvent for Mon, 9 Oct 2017 corresponding to the habit "Go to the gym on Mon Wed Fri".  HabitEvents can contain additional data, such as a photo or comments.

* **Habit History**: the Habit history refers to a list of HabitEvents pertaining to one or more User Accounts, usually listed in reverse chronological order.  Since there are multiple kinds of Habit Histories, this term will be further specified in documentation whenever referenced.

* **Filtered Habit History**: a Filtered Habit History is the Habit History of a User which is selective, specifically by Habit.  While a Habit History displays all HabitEvents pertaining to the User, a Filtered Habit History shows the Habit History for a specific Habit as selected by the User.

* **Searched Habit History**: a Searched Habit History is a selective Habit History, displaying the HabitEvents from all Habits for a User, where those HabitEvents have comments matching a search string specified by the User.

* **Level**: the Level of a User Account is a quantified indicator of their overall progress, with higher levels representing higher Habit fulfillment and engagement with the app.  Like an RPG system, Users begin at Level 1 and gain levels as they fulfill more Habits.  Levels confer additional perks, such as increased Attributes.

* **XP**: XP, or eXPerience, is the reward gained by completing planned Habits.  Each Level has a target EXP, which, once met, advances the User to the next Level.

* **Attribute**: an Attribute is a quantified field of a User Account which corresponds to their profile's RPG stats.  They are the gamified incentives for the User to continue to fulfill their Habit patterns without missing any planned occurrences.

## Information

Useful References:
* [Elasticsearch JSON Query Examples](http://queirozf.com/entries/elasticsearch-json-querying-reference-and-examples)
* [Android Sync Adapter](https://developer.android.com/training/sync-adapters/index.html) - for offline sync

Competitive Products:
* [EpicWin](http://www.rexbox.co.uk/epicwin/) - RPG-like Task List App
* [Habitica](https://habitica.com/static/home) - RPG-like Habit App