## Mood 
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Knows colour  | - MoodEvent  |
| - Knows emoticon  |   |
| - Knows emotional state  |   |
| -Define different types of moods (e.g. Anger, Happiness, Sadness, etc)  |   |
| -Provide an emoticon associated with a colour for each mood  |   |
| -Retrieve mood details  |   |



## Profile
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Knows username  | - Database  |
| - Knows password  | - MoodEvent  |
| - Knows email  |   |
| - Knows age  |   |
| - Knows FollowingBook  |   |
| - Knows MoodEventBook  |   |
| - Can edit user username, password, email, age  |  |
| - Store unique username  |   |
| - Keep mood event history  |   |
| - Manage permissions for followers  |   |
| - Allow filtering of mood history based on date, mood state, or keywords  |   |

## MoodEvent
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|-Adds and Stores the following attributes: mood, triggers, social situation, current date and time of the post, a REQUIRED emotional state, OPTIONAL triggers, OPTIONAL emoticons, A brief explanation of an event |-Mood  |
| -Stores mood entry with time stamp  | - MoodEventBook  |
|-Record emotional state, optional trigger, and optional social situation  | - Database  |
|-Allow brief text for user to explain feelings with a max of 20 characters |   |
|-Store optional photo  |   |
|-Store optional location  |   |
|-Allow viewing, editing, and deleting mood events  |   |

## FollowingBook
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| -Store list of users the participant follows  | -Profile  |
| -Store received follow requests  | -MoodEventBook  |
| -Accept or reject follow requests  | -Database  |
| -Fetch and store the most recent mood events from followed users  |   |
| -Filter followed mood events by: Date, Mood type, Text explanation keyword  |   |
| - Knows followers  |   |
| - Knows following  |   |
| - Knows number of followers  |  |
| - Knows number following  |   |
| - Can increment number of followers/following  |   |
| - Can decrement number of followers/following  |   |
| - Can add profiles to and delete profiles from followers  |  |
| - Can add profiles to and delete profiles from following  |   |

## MoodEventBook
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| - Knows Mood Events  | -MoodEvent  |
| - Knows number of Mood events  | -Database  |
| - Can fetch a single mood Event  |   |
| - Can increment/decrement number of Mood events  |   |
| - Can add a mood to, and delete a mood event from Mood Events list  |   |
| -Store and manage a collection of MoodEvents  |   |
| -Sort moods in reverse chronological order |   |
| -Filter events by: Date, Mood type, Text explanation keywords |   |
| -Display a list of mood events  |   |
| -Display mood events on map if geolocation is attached   |   |


## Database
| Responsibilities  | Collaborators |
| ------------- | ------------- |
|-Store and retrieve all user profiles, mood events, and follow relationships  | -Profile  |
|-Synchronize data with the backend  | -MoodEventBook  |
|-Handle offline storage and sync data once connectivity is restored  | -FollowingBook  |
|-Store photographs  |   |
|-Methods for adding, editing and deleting the following on the database  |   |

## MainActivity
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| -Serve as main user interface  | -Mood  |
| -Allow users to view and add mood events  | -Profile  |
| -Allow users to edit or delete mood events  | -MoodEvent  |
| -Allow users to filter mood events  | -FollowingBook  |
| -Allow users to manage profile settings  | -MoodEventBook  |
| -Allow users to send and accept follow requests  | -Database  |
| -Display maps of mood events  |   |
| - Displays UI such as buttons, texts, images,etc. Also calls methods from other classes to make changes to what's being displayed(such as displaying a new fragment) and what's on the database  |   |
| - Should also contain general flow of program(such as which fragment to transition from and to  | |








