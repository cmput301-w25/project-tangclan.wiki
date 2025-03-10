## Mood 
|   |  |
| ------------- | ------------- |
| - Represent an emotional state (anger, sadness, happiness, etc)  | - MoodEvent  |
| - Store associated colour & emoticon for the mood  |   |
| - Provide a method to retrieve mood details |   |




## Profile
|   |  |
| ------------- | ------------- |
| - Store user information (username, mood history, following list)  | - Database  |
| - Manage user authentication & profile settings | - MoodEventBook |
| - Allow users to follow or be followed by other users  |  -FollowingBook |


## MoodEvent
|   |  |
| ------------- | ------------- |
|- Store details of a mood event (date, time, mood, trigger, optional photo, social situation, geolocation) |- Mood  |
|- Allow editing/deletion of mood events  | - MoodEventBook  |
|- Handle offline mode + synchronization when internet is connected  | - Database  |
|-Allow brief text for user to explain feelings with a max of 20 characters |  - Profile |



## FollowingBook
|   |  |
| ------------- | ------------- |
| - Manage the list of users a participant follows | -Profile  |
| - Store recent mood events from followed users  | -MoodEventBook  |
|  | -Database  |


## MoodEventBook
|  | |
| ------------- | ------------- |
| - Store and manage all mood events of a participant  | -MoodEvent  |
| - Provide sorting & filtering of mood history | -Database  |
|   |  - Profile |
|   |  - Filter |



## Database
|   |  |
| ------------- | ------------- |
|- Store & retrieve user profiles, mood events, & follow relationships  | -Profile  |
|- Handle offline synchronization & data storage  | -MoodEventBook  |
| | -FollowingBook  |


## MainActivity
|   |  |
| ------------- | ------------- |
| - Main entry point for the app | -Mood  |
| - Handles navigation between different features (profile, mood history, feed) | -Profile  |
|  | -MoodEvent  |
|  | -FollowingBook  |
|   | -MoodEventBook  |
|  | -Database  |

## Feed
|   |  |
| ------------- | ------------- |
| - Display most recent mood events from followed users  | - FollowingBook  |
| - Provide sorting & filtering options for the feed | - Filter  |
|  | - Database  |

## Filter
|   |  |
| ------------- | ------------- |
| - Filter mood history & feed based on time range, emotional state, keyword/trigger, geolocation(optional) | - MoodEventBook  |
|   | - Feed  |

## Login
|  |  |
| ------------- | ------------- |
| - Handle user authentication via Firebase | - FirebaseAuth  |
| - Retrieve and validate username and password input  | - DatabaseBestie  |
| - Navigate to SignUp, RecoverActivity, and VerifyEmail screens  | - SignUpActivity  |
| - Display error messages for invalid login attempts  | - RecoverActivity |
|   | - VerifyEmail  |

## SignUpActivity
|   |  |
| ------------- | ------------- |
| - Handle user registration via Firebase | - FirebaseAuth  |
| - Validate user input (name, email, username, password) | - DatabaseBestie  |
| - Check if email or username already exists  | - Profile |
| - Store new user information in the database | - VerifyEmail  |
| - Navigate to LogIn and VerifyEmail screens  | - LogIn |

## VerifyEmail
|   |  |
| ------------- | ------------- |
| - Handle the email verification process after user registration  | - FirebaseAuth  |
| - Display verification status and instructions to the user  | - FirebaseUser |
| - Send a new verification link if needed  | - FeedActivity  |
| - Navigate to FeedActivity when the email is verified or when "Continue" is clicked  |   |
| - Allow user to resend the verification email  |   |

## AddEmotionFragment
|  |  |
| ------------- | ------------- |
| - Provide a UI for the user to select an emotion  | - WizActivity  |
| - Handle interaction with emoticon buttons for emotion selection| - WizardViewModel  |
| - Navigate to the next fragment upon selecting an emotion and pressing "Next"  |   |
| - Allow user to cancel and close the fragment with the "Close" button |   |
| - Display a toast if no emotion is selected before proceeding  |   |

## AddSocialSituation
|   |  |
| ------------- | ------------- |
| - Allow user to input and save a social situation.  | - WizActivity  |
| - Validate the entered social situation and save it to WizardViewModel.  | - WizardViewModel |
| - Create a MoodEvent based on the collected data (Emotional state, Triggers, Social situation).  | - MoodEventBook  |
| - Handle navigation: return to previous fragment or finish the activity. | - MoodEvent  |
| - Handle UI interactions like the "Back" and "Save" buttons.  |   |
| - Display and process data when saving the social situation.  |  |
| - Handle errors during the creation of the MoodEvent.  |   |

## AddTriggersFragment
|   |  |
| ------------- | ------------- |
| - Display and manage triggers input by the user.  | - WizActivity  |
| - Handle UI interactions (Add trigger, Back, Next).  | - WizardViewModel  |
| - Add a trigger to the WizardViewModel when the user inputs and confirms it.  | |
| - Update the displayed list of triggers dynamically.  |   |
| - Navigate between fragments (Back and Next buttons).  |  |
| - Handle errors such as empty or invalid triggers.  |   |
| - Display a message if no triggers are added yet.  |   |

## DatabaseBestie

|  |  |
| ------------- | ------------- |
| - Manages interactions with Firebase Firestore for user data, mood events, and follow relationships.| - Database |
| - Provides methods to generate unique IDs for users, mood events, and follow relationships.  | - Profile  |
| - Adds, updates, and deletes users and mood events in the Firestore database  | - MoodEvent  |
| - Retrieves user data and mood events based on various criteria.  |   |
| - Provides callback interfaces for asynchronous data retrieval.  |   |

## FeedActivity
|   |  |
| ------------- | ------------- |
| - Initialize and manage the user interface for displaying a list of mood events in a ListView.  | - FollowingBook  |
| - Handle user interactions, such as adding a new mood event and displaying the details of a selected mood event.  | - MoodEventBook  |
| - Create and manage the connection between FollowingBook, MoodEventBook, and the Feed. | - Feed  |
| - Handle click events for buttons   | - MoodEventAdapter  |
| - Display a dialog with detailed information about a selected mood event.  | - AddEmotionFragment  |


## FollowRelationship
|   | |
| ------------- | ------------- |
| - Represent the relationship between a follower and a followee in a social system.  | - FollowingBook  |
| - Store the uidFollowee (the user being followed) and uidFollower (the user who follows). | - Database  |
| - Provide methods to get and set the id, uidFollowee, and uidFollower values.  |   |
| - Support the creation of a FollowRelationship object for managing follow relationships in the system |   |

## ImageValidator
|  |  |
| ------------- | ------------- |
| - Validate the size of an image based on a maximum size limit  | - Bitmap  |
| - Provide a method isImageSizeValid() to check if an image exceeds the size limit by compressing it.  | - ByteArrayOutputStream  |
| - Compress the image to a smaller size using a compressBitmapToSize() method while maintaining the quality within acceptable limits.  |  |
| - Display error messages via Toast if the image is too large or if there is an issue reading the image.  |  |

## LoginOrSignupActivity
|   |  |
| ------------- | ------------- |
| - Display the login/signup page to the user.  | - Database  |
| - Check if a user is already logged in (via Firebase Authentication) when the activity starts.  | - FeedActivity  |
| - Navigate to the FeedActivity if a user is already logged in.  | - SignupActivity  |
| - Provide navigation options to either the SignUpActivity or LogIn activity based on the user's interaction with the UI.| LogIn  |

## MoodEventAdapter
|   |  |
| ------------- | ------------- |
| - Adapt a list of MoodEvent objects into a format suitable for display in a ListView. | - FollowingBook  |
| - Format each MoodEvent's associated username and emotional state for display, using SpannableString for text styling. | - MoodEvent  |
| - Provide the ability to display additional information about the mood event, such as its associated situation, date, time, and optional image. | - Profile  |
| - Map each MoodEvent to a corresponding username using a Map.  |  |

## ProfileHistoryAdapter
|  |  |
| ------------- | ------------- |
| - Adapt a list of MoodEvent objects into a format suitable for display in a ListView with additional details, including the username, mood, situation, triggers, date, and time.
  | - MoodEvent  |
| - Format the username and mood emotion with text styling (e.g., bold for the username, coloured text for the emotional state).  | - FollowingBook  |
| - Dynamically populate a ChipGroup with tags representing the triggers associated with each mood event, if available. | - Profile  |
| - Handle cases where certain data (e.g., situation or triggers) may be absent and adjust visibility accordingly. |  |
| - Ensure proper management of views for recycling and reuse in a ListView.  |   |

## ProfilePictureUpload
|   |  |
| ------------- | ------------- |
| - Handle the profile picture upload flow, allowing users to select or capture an image for their profile.  | - ImageValidator |
| - Display options for selecting an image from the camera or gallery through a dialog.  |  |
| - Capture images from the camera and process them (validate size, crop, and display).  |   |
| - Handle image selection from the gallery and validate the selected image's size before proceeding.  |   |
| - Crop the image if necessary, and handle the results after cropping (either display the cropped image or the original).  |   |
| - Manage the navigation to the next screen   |  |
| - Display appropriate error messages or success notifications when required  |   |
| - Set the profile picture in the CircleImageView  |   |

## User
|   |  |
| ------------- | ------------- |
| - Represent a user with a unique ID (uid), account creation date , and the last post date.  | - MoodEventBook |
| - Manage a user's mood events via a MoodEventBook and their followers and following via a FollowingBook. | - FollowingBook  |
| - Initialize the MoodEventBook and FollowingBook from the database.  | - DatabaseBestie |
| - Handle the posting of new mood events, updating the MoodEventBook and the database simultaneously.  | - MoodEvent  |
| - Keep track of the date of the last post made by the user. | - MoodEventBook  |

## WizActivity
|   |  |
| ------------- | ------------- |
| - Manage the user interface and interactions for a wizard-style flow of fragments. | - WizViewModel  |
| - Hold and provide access to the WizViewModel  | - AddEmotionFragment  |
| - Navigate between different fragments within the wizard   | - AddTriggersFragment |
| - Initialize and display the first fragment (AddEmotionFragment) when the activity is created.  | - AddSocialSituation  |
| - Optionally handle navigation to the next fragment and back to previous fragments   |   |

## WizView
|  |  |
| ------------- | ------------- |
| - Manage the data for the wizard flow in the application, specifically: Emotional state of the user,Triggers that influence the emotional state, Social situation related to the emotional state. | - WizActivity |
| - Provide methods to get and set the values of emotional state and social situation.  |   |
| - Provide methods to manage the list of triggers, including adding new triggers.  |   |
| - Store and maintain state data across the lifecycle of the wizard activity or fragment   |   |


## EditProfileActivity
|   |  |
| ------------- | ------------- |
| - Provide the user interface for editing the user's profile information (name, email, username, password).  | - Profile  |
| - Validate the user input (username, password, etc.) and handle errors.  |   |
| - Update the profile object with the new information if the input is valid. |   |
| - Navigate to another activity (profileActivity) if the profile change is successful.  |  |
| - Handle the password validation according to specific rules (uppercase, lowercase, number, special character, length).  |   |
| - Ensure the form is properly displayed, with padding for system bars on devices with edge-to-edge displays.  |   |

## ProfileActivity
|   |  |
| ------------- | ------------- |
| - Display the user's profile information (username, display name) in the UI.  | - Profile  |
| - Provide a button to navigate to the profile editing screen |  |
| - Handle receiving the Profile object from another activity and displaying the profile details.  |   |
| - Ensure that the profile information is correctly displayed after receiving the Profile object.  |   |