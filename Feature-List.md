## ```Feature List```

1. Users
* Users can sign up, log in, and log out.
* Users can demo a log in to try out the site.
* Logged in users are directed to the home page.
* Logged out users are directed to a log in page.

2. Friends
* Logged in users can add friends. (CREATE)
* Logged in users can view their friends list and incoming friend requests. (READ)
* Logged in users can either accept or delete incoming friend requests. (CREATE/DELETE)

3. Challenges (Full CRUD)
* Logged in users can create new challenges for their friends. (CREATE)
* Logged in users can view the challenges they have sent to friends. (READ)
* Logged in users can delete the word challenges they have sent to friends. (DELETE)
* Logged in users can update the word challenges they send to friends. (UPDATE)

4. Lists (Full CRUD)
* Logged in users can create and save word lists for users to access. (CREATE)
* Logged in users can view and access all word lists. (READ)
* Logged in users can edit word lists that they have created. (UPDATE)
* Logged in users can delete word lists that they have created. (DELETE)

5. Game
* Users can play a game of Wordcipher, which pulls a random five letter word from the wordsAPI. Players must input guesses, which reveal whether or not the letters in the word provided by the user are in the word, and are in the correct position in the word. Each incorrect guess brings them closer to the answer. They have 5 guesses to get the word correct.

6. User Profiles
* Logged in users can view their personal profile, which includes information on their wins, losses, and overall performance at Wordcipher. (READ)
* Logged in users can update the bio on their profile page. (UPDATE)
