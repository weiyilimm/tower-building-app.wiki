#### Attendance
Joe (Meeting Chair), Vedant (Product Owner), Wei (Lead Demonstrator), Reuben (Checker), Cameron (Note Taker), Mark (Customer), Ed (Customer), Adam (Customer)

#### Progress Update
 - Shared notes from the slides
 - Materials and models are finished
 - Customisation menus have been finished including the main building
 - Joe demo of the customisation and the leaderboard
 - Showing off the customisation for the subject buildings
 - Issue found with the main building where it is not reading the xp correctly
 - Vedant demo of the backend
 - Friends list is loaded from database but currently still tied to localhost
 - Still a couple of features to add but they are small compared to the last sprint
 - Main last feature for the backend is the User Authentication
 - Backend limitations
 - The Heroku site is limited due to being free, so it is perfect currently for testing purposes and proof of concept, but for official release the database will need to change
 - Documentation
 - Our wiki currently contains developer level writing on the production of the app
We are planning on creating User documentation that is for explaining how to use the app
We can produce a separate developer or user pdf if it is required

#### Questions
 - Q1. Is the height tied to the xp system & how do you earn xp
-- The height and models of the main building are free from the start so the user can have a degree of customisation system. The models and materials are unlocked with xp.
 - Q2. Cost to upgrade server to be continuous 
-- Don’t have the figures at hand, but we can get back to them (joe estimated 20 quid a month)
 - Q3. I think he wanted to know if the timer is the only way to get xp as well.
-- Yes, we also hope to add a code sharing feature to get xp
 - Q4. How responsive / expansive is the UI
-- We have tested the UI on a variety of device aspect ratios and the UI is scaled and responsive to each of them.
 - Q5. Could we implement a way of anonymising Users so they can choose if they are visible in the leaderboard (he said it’s a nice to have, so if we don’t have time we don’t have to implement, but we should try to)
-- It is not something we had thought of and it is something that could be done, but it is more of a could have (we have thought of adding a settings page, so this could be perfect to add there if we end up doing it)
 - Q6. How well does the connections on Heroku work?
-- We haven’t stress tested it yet and we aren’t 100% sure on how Heroku decides but from past experience with the site it seems to work well and is responsive
 - Q7. Does it definitely work on ios
-- We haven’t tested in a while due to lack of hardware, however it should work for both android and ios as we haven’t used any platform specific features.
 - Q8. Is there a limit on tower height
-- Yes

#### Extra Gathered Requirements
N/A

#### Next Meeting - Date and goals
The Final Sprint
 - Goal 1 - Ensure code is refactored and clear to understand
 - Goal 2 - User and Developer documents
 - Goal 3 - User authentication system
 - Goal 4 - Finalise the API systems (adding and removing friends)
