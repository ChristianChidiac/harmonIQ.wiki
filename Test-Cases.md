# Contents:

1. [TC001: User Profile Data for New Spotify Account](https://github.com/ChristianChidiac/harmonIQ/wiki/Test-Cases#tc001-user-profile-data-for-new-spotify-account)
2. [TC002: Album Match Quiz for New Spotify Account](https://github.com/ChristianChidiac/harmonIQ/wiki/Test-Cases#tc002-album-match-quiz-for-new-spotify-account)
3. [TC003: User Account Not Registered in Spotify Developer Dashboard](https://github.com/ChristianChidiac/harmonIQ/wiki/Test-Cases#tc003-user-account-not-registered-in-spotify-developer-dashboard)
4. [TC004: Multiple People Using Test Account at the Same Time](https://github.com/ChristianChidiac/harmonIQ/wiki/Test-Cases#tc004-multiple-people-using-test-account-at-the-same-time)

### TC001: User Profile Data for New Spotify Account:

- **Test Case ID**: TC001
- **Title**: User Profile Data for New Spotify Account
- **Preconditions**: User has just created a new Spotify account.
- **Test Data**:
    - New Spotify account with no listening history, no favorites, and no playlists.
- **Steps to Execute**:
    1. Create a new Spotify account.
    2. Log in to the newly created account.
    3. Navigate to the user profile page.
- **Expected Results**:
    - Sections for listening history, favorites, and playlists should indicate that there is no data available.
    - Suggestions for adding favorites or exploring playlists may be provided.
***
### TC002: Album Match Quiz for New Spotify Account:

- **Test Case ID**: TC002
- **Title**: Album Match Quiz for New Spotify Account
- **Preconditions**: User has just created a new Spotify account.
- **Test Data**:
    - New Spotify account with no top tracks.
- **Steps to Execute**:
    1. Create a new Spotify account.
    2. Log in to the newly created account.
    3. Navigate to the Album Match Quiz page.
    4. Attempt to play the quiz
- **Expected Results**:
    - Quiz should indicate that the user has no top tracks to generate questions from.
    - Suggestions for user to explore playlist in order to generate listening history.
***
### TC003: User Account Not Registered in Spotify Developer Dashboard:

- **Test Case ID**: TC003
- **Title**: User Account Not Registered in Spotify Developer Dashboard
- **Preconditions**: harmonIQ has not been green-lit by Spotify yet, & user's account is not registered in the Spotify Developer Dashboard.
- **Test Data**:
    - Spotify account not registered in the developer dashboard.
- **Steps to Execute**:
    1. Log in to the user account.
    2. Attempt to access a feature that requires registration in the Spotify Developer Dashboard.
- **Expected Results**:
    - An error message should be displayed indicating that the account is not registered in the Spotify Developer Dashboard.
    - Guidance on how to register the account in the Spotify Developer Dashboard should be provided.
***
### TC004: Multiple People Using Test Account at the Same Time:

- **Test Case ID**: TC004
- **Title**: Multiple People Using Test Account at the Same Time
- **Preconditions**: More than one person is logged into harmonIQ on the test account at the same time.
- **Test Data**:
    - Singular Spotify account with multiple users.
- **Steps to Execute**:
    1. One person signs into harmonIQ under the test account.
    2. Another user signs into harmonIQ under the test account before the previous person has signed out.
    3. Both users try to use harmonIQ functionality at the same time.
- **Expected Results**:
    - An error message should display that multiple people are attempting to use the account at the same time and log all users out of the test account.
***