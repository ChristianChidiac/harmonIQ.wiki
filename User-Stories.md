# Contents:
1. [Login Stories](https://github.com/ChristianChidiac/harmonIQ/wiki/User-Stories#login-stories)
2. [Profile Stories](https://github.com/ChristianChidiac/harmonIQ/wiki/User-Stories#profile-stories)
3. [Quiz Stories](https://github.com/ChristianChidiac/harmonIQ/wiki/User-Stories#quiz-stories)
# Login Stories:

- _Regular Login_ (Iteration 1) - A regular user would like to login to harmonIQ so that they can play harmonIQ quizzes. They click the "Sign in With Spotify" button and are redirected to the Spotify OAuth portal.
	- Does the user have a Spotify Account?
		- -> True: 
			- Has the user logged in recently?
				- -> True: The user is automatically redirected to their harmonIQ profile page.
				- -> False: The user is prompted by Spotify to sign in using their Spotify account credentials. Upon authentication the user is redirected to their automatically generated harmonIQ profile.  
		- -> False: The user is prompted by Spotify to create a new Spotify account.

***

- _Admin Login_ (In Progress) - An Administrative user would like to login to harmonIQ so that they can view the current user list. They click the "Sign in With Spotify" button and are redirected to the Spotify OAuth portal.
	- Does the users account have Admin privileges? 
		- -> True: 
			- Has the user logged in recently?
				- -> True: The Administrative user is automatically redirected to their admin harmonIQ profile page, where they have access to admin only features, such as the user list.
				- -> False: The Administrative user is prompted by Spotify to sign in using their Spotify account credentials. Upon authentication the user is redirected to their Administrative harmonIQ profile.
		- -> False: The user will have to reach out to the development team and apply for Admin privileges to be granted to their account.

# Profile Stories:

- User View, Top Tracks (Iteration 1) - A regular user would like to view their top Spotify tracks through harmonIQ.
	- Does the user have a listening history with their Spotify account?
		- -> True: Their top tracks will be pulled from Spotify and displayed on their harmonIQ profile.
		- -> False: The top tracks section of their profile will be empty until they generate a listening history.

***

- _User View, Quiz Score_ (In Progress) - A regular user would like to view their harmonIQ quiz total score.
	- Has the user played at least 1 quiz?
		- -> True: The user may see their harmonIQ quiz total score by navigating to their profile, where it will be displayed among other statistics and information.
		- -> False: The user will see that their harmonIQ quiz total score is defaulted to 0 until they have played at least 1 quiz.

***

- _Admin View, User List_ (In Progress) - A administrator would like to view the current active user list.
	- Is there at least 1 other user on harmonIQ?
		- -> True: The administrator may see all other active users, as well as other **admin only** information by navigating to their profile page.
		- -> False: The user list will be empty and state that their are no active users on harmonIQ.

# Quiz Stories:

- _Album Match Quiz_ (Iteration 1) - A user starts the Album Match Quiz, a game where they are given the artwork from a random album in their library and have to pick from a few choices which is the correct album name.
	- -> The user answers incorrectly: The users score **does not** increase and the next question loads.
	- -> The user answers correctly: The users score **does** increase, and the next question loads.
	- -> The user answers the final question, either correctly or incorrectly: The user is brought to a results screen which shows how many questions they answered correctly.


**Logout Stories**

- _User Logout Process_ (Iteration 1) - A user is done currently using harmonIQ and wishes to logout from their profile.
	- -> The user clicks the logout button: They are redirected to the harmonIQ login page and can no longer view their profile until the log back in.

#

_If you have any questions or would like to make an addition to our User Stories page, feel free to ask!_

