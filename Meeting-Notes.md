**19th of Jan (2:30-3:40pm)**

**Michael**

- Production, dev, feature, branches (git flow)  
  - Pulls must be approved   
    - For core features must be 2 reviewers  
- Testing  
  - Local testing (Unit tests…)  
    - Focus on edge cases for elements with lots of randomness  
  - Integration tests  
    - Github Actions  
  - Not TDD

**Niko**

- Ruby on Rails  
  - Easy like Python  
  - Lots of commands to automate code generation  
  - Automatically propagates database changes to the website  
  - Integrated into JS to some extent

**Cole**

- Features  
  - Accounts  
    - Win / loss rate  
    - Money  
    - Other interesting stats…  
  - Main Casino  
    - Swap between main games  
    - Horse Racing, Roulette, Slots, Blackjack  
  - Chat Room

**Caelan**

- Showing progress on project proposal

**20th of Jan (4 \- 4:45)**

Generally, what we need to have ready for sprint 1: User stories, Presentation, TA meeting, Github Repo setup, Block Diagram.  
Discussed what each team member will be working on in the upcoming week.  
Discussed next steps for project clarification

TODO:  
**Niko**

- Provide setup ruby instructions for group  
- Block diagram\\architecture

**Caelan**

- Emailed the TA  
- Start working on presentation

**Owen**

- Took notes  
- Work on the presentation

**Michael**

- Start setting up git repo

**Cole**

- Start working on user stories and issues

**23rd of Jan (7:30)**

Discussed docker and how to develop our program

**Niko**

- Docker development strategy  
  - One branch for Docker env  
  - Dev branch for ruby, work in docker container

**Owen**

- Explained the presentation

**27th of Jan (4:00pm)**

**General**

- Planning when to meet to practice the presentation  
  - Wednesday @ 5pm  
- Going over the presentation to ensure it is uniform  
  - Removing extra memes, Getting font & styling right, etc…  
- Fixing broken git branch  
- Add extra features for TA meeting  
- Going over what we need to have for Sprint 1  
  - Move meeting notes to Github Wiki  
  - Change notes to all have a similar format so it’s easier to read

**29th of Jan (5pm)**

Practiced slide deck twice & made minor changes

**31st of Jan (3pm-3:30pm) \- Sprint 1 Meeting**

- TA mentioned to switch from SQLite \-\> MySQL (*for personal web pages*)  
- If we want the chat feature to start from when we connect to the website, we keep a local storage of it??? (*idk, i think we’d only really care about the chat once you login*) Kofka/Cofka?  
- Chat feature should be kept locally (*maybe like 100 recent chats at a time or something, and then they start to be overwritten?*).  
- Feature 1 (*and 2, and 3*) should be done by next sprint, and at least one of our games (*roulette, horse racing, blackjack*) (*at least 2 features by sprint 2 due date*)  
- Breakdown the user stories even smaller into tasks. Whoever does a task, they must write tests themselves. Don’t create separate issues for testing the same thing.  
- Keep/select more tasks than you think we’re going to implement (*in case of extra free time at the end of the project*).  
- Move the meeting notes to the GitHub page. Update the README to have the updated notes from our proposal.

**3rd of Feb (4pm)**

- Discussed dev tasks to start working on for sprint 2  
- Planned release schedule for the sprint (January 17??)  
- List of sprint tasks:  
  - Ruby boilerplate code (basic working website, instructions on how to run) (Niko, Caelan)  
  - MySQL boilerplate and basic setup, if needed (to be done after ruby setup) (Michael)  
  - Start Github Actions and CI/CD setup (Owen, Niko)  
  - Start on horse racing tasks (Niko, Owen)  
  - Start casino hub tasks (Cole)  
  - Start account tasks (Caelan, Michael)  
  - Look into testing frameworks (Caelan)

**7th of Feb (4pm)**

- Developing Test Plan  
- Michael’s PR (database changes) to be looked at and approved  
- Niko working on horse racing (Feature Showoff)  
- Owen to create a pull request for CI pipeline  
- Showoff early Casino Hub

**9th of Feb (2pm)**

- Discussed progress on current tasks  
- Planned how to do the UI for horse racing, and the general interface  
- Planned a rough time frame for tasks for the first part of the sprint  
  - Caelan and Cole: work on frontend stuff for the casino hub  
  - Niko: work on horse racing  
  - Owen: finish up CI/CD and tests, and work with Niko on horse racing  
  - Michael: work on account and sign in stuff, wallet balance

**12th of Feb (3:30pm)**

- Trying to figure out when to do release (debating Monday Feb 17 vs Wednesday Feb 19\)  
- Owen & Niko created basic UI and backend functionality for horse racing  
- Michael has accounts but it doesn’t quite work right yet  
- Confirmed that we will put up PRs on Monday and release on Wednesday.  
- Next meeting Sunday at 3:30  
- Cole started work on redirecting the pages and talked to Michael about how the session data works  
- TODO for the sprint  
  - Sequence diagram  
  - Fill out testing plan  
    

**16th of Feb (3:30pm)**

- Michael dealt with the ruby authentication for the login and sign up page. Ruby handles it automatically apart from the sign in/sign up which Michael did.  
- Cole is waiting for Michael to merge his changes to the **dev** branch so that he can rebase with his branch and verify that users can go from sign in \-\> casino lobby and vice versa.  
- Looking to update the **mysql** version since CI/CD has issues with the database during pull requests.  
- Michael will try to deal with the issue/bug around CI/CD, Owen has offered assistance if needed.  
- Cole talked with Michael about authentication and have changed the lobby controller and lobby HTML to use the standard ruby authentication and session handling.  
- Caelan worked on the front end page from the lobby/casino hub and will push his changes. There are tables that are under construction, a horse racing table with moving horses, a logout button in the top left corner, and a casino carpet as the backdrop.  
- Owen and Niko will be working (*grinding*) on the horse racing throughout Monday \- Friday of this week.  
- We want to release/publish Sprint 2 by this Friday so that we can work on Sprint 3 starting the same Friday.  
- Cole & Caelan stayed behind to discuss pushing Caelans UI changes to the **39-casino-hub** branch \+ test cases for the lobby.


**19th of Feb (12:00pm)**

- Niko and Owen showed the progress of horse racing  
- Discussed issues with the PR for the homepage  
- Resolved other small pull requests  
- Discussed release plans  
- Resolved merge conflicts for the casino hub merge request


**21st of Feb (4:30pm)**

- Merged casino lobby branch (\#39) with the developer branch  
- Going over Niko and Owen’s horse racing branch:  
  - Discussed linter (code style) issues regarding the changed files in the branch  
  - Rename **speed** to **time to completion** for the horse randomization so that it makes it easier to understand what the variable does  
  - Discussed how we get into the debug environment (*asked by Caelan*)  
  - The controller/view path from the casino lobby to the horse racing page needs to be changed to fit with the horse racing pages new path name  
- Niko, Owen and Michael (together) performed the rebase during the meeting to bring in the changes merged with dev to the horse racing branch  
- Niko and Owen will go over linter problems today and on Sunday  
- Closed the casino lobby issues on GitHub  
- Lobby controllers path has been updated to properly move to the horse racing page

**23rd of Feb (2:00pm)**

- Going through the horse racing pull request and merging it in with the ‘dev’ branch during the meeting  
- Deleted **home\_controller.rb** and the old index page for horse racing since it is no longer being used and contained duplicated code  
- Fixing linting issues (*missing class header comments/description*) in the database migration files which deal with creating wagers  
- Fixing runtime test error in the horse bidding controller to ensure all tests run together by deleting the horse bidding controller test since all bidding is done from the actual horse racing page  
- Modifying the database horse migration files by moving code to a **seeds.rb** file which will generate the horses on database creation  
- Adding a starting balance of roughly $1000 when creating a new user so that gamblers can begin playing games immediately  
- Found bug/issue where the horse racing game will bring you back to the page even when you’re in the casino lobby  
- Found bug when trying to delete a random horse after a horse racing run is complete  
- Found bug where players could see other players bets during horse racing  
- Added/uncommented last test case for the **lobby\_controller\_tests.rb** file  
- More tests will be written for the horse racing page(s)  
- Rebased all the changes for horse racing

**26th of Feb (3:30pm)**

- Going over/discussing the sequence diagram for the sprint 2 deadline, identifying and adding to the flow of the casino software.  
- Looking over descriptions of the unit, integration, regression and acceptance tests and what still must be done in the testing plan \+ adding more to what is included in our test environment.  
- **Sprint 3 Planning:**  
  - We want an additional game done \+ the chat feature implemented for sprint 3, we want to do blackjack for sure this iteration, while potentially also implementing roulette.  
  - We need to make a presentation for next tuesday (*March 4th*) which is the date of our technical seminar, we need to refurbish/work on what was created in sprint 2 (*updating UI, making it look more polished*)  
  - Friday evening (*February 28th*) \+ Sunday afternoon (*March 2nd*) will be used to prepare for and add to our presentation. Idea is Caelan talks about rebasing, Michael and Cole talk about Ruby Scaffolding and Authentication, Niko and Owen talk about Ruby testing and fixtures.  
  - **Niko:** Improve horse racing \+ roulette table game help  
  - **Caelan:** Blackjack table game \+ lobby system  
  - **Michael:** Blackjack table game \+ lobby system  
  - **Owen:** Blackjack table game \+ lobby system, & chat feature  
  - **Cole:** Roulette table game \+ blackjack afterwards  
  - **Idea:** For blackjack, some games have a list of servers that you can join, the idea is that we set up servers similar to that?  
    

**28th of Feb (4:00pm)**

- Team meeting for sprint 2 evaluation with the TA, 15 minutes late.  
- Make it look not like the “*dark web*”, “it shouldn’t look like that, it looks like it's from the 1990s”, there is an “*objective*” way to make this look good apparently.  
- Horse attributes should be added instead of just being completely random, that way you can identify how exactly the odds (*and winning amount*) is selected.  
- Add a way to get to your wallet from the casino lobby.  
- Literally just make it look good.  
- Edit the HTML, CSS, etc., for the login, create an account, and horse racing page.  
- README page per sprint, use fibonacci numbers for assigning/selecting time estimations, put the sequence diagram on github.  
- Integration tests should be done for sprint 3, unit tests are ok for the second sprint.  
- Move the horse racing UI stuff to the back end so that it is not “*implemented poorly*”.  
- Said we found a “*loophole*” in the rubric when there was nothing mentioned as such.  
- Said it didn’t work while we showed all completed features.  
- Frontend and backend should be defined at the same time/complete at the same time.  
  


  
**2nd of March  (2:00pm)**

- Went over technical seminar presentation briefly  
- Discussed TA meeting  
- Discussed introducing a frontend to the application




**3rd of March (2:00 pm)**

- Practicing the presentation  
- Editing slide to add a couple more minutes  
  - Extra detail for scaffolding & tests  
  - Added End slide  
- Discussed switching over to vue.js and what that would entail  
- Caelan provided a mini demo of Vue component in ruby  
- Niko was convinced that vue might be the way  
- Discussed what our meeting with the prof will entail

**8th of March (12:30 pm)**

- Owen did a demo for the chat feature by showcasing two different users talking to each other. Along with the global/lobby chat working between games.  
- We want to change the chat background to be gray, with a lower opacity.  
- Menu bar, sits above controllers, can access state but its hard  
- Move partials into folders instead of everything being down the shared path  
- Create a scheduler to handle regular updates for ruby  
- Roulette looking good, works on firefox and chrome  
- Micheal → Login, Signup Account Page CSS, Disable Security on Linter  
- Caelan → Header & Lobby  
- Owen & Niko → Horse Racing \<3   
- Cole → Keep rocking it with roulette

**11th of March (7:00 pm)**

- Did evaluation of the other team’s technique seminars as a group.  
- Owen is finishing the chat feature, then grinding horse racing w/ Niko starting Wednesday.  
- Caelan provided touch ups to the lobby page, the game buttons, and the header.  
- Cole made more changes to the roulette UI to fix the chip placement when refreshing or switching screen sizes.  
- Cole will fix linter issues for the roulette controller tomorrow.  
- Blackjack will be completed for sprint 4\.  
- Add background music to the lobby, games, for sprint 4\.  
- Sprint 3 will be moved until March 21st, with Sprint 4 being March 28th.


**14th of March (10:00 am \- Crack of Dawn)**

- Test currently failing, figuring out why  
- Owen shows horse racing, very impressive 👨‍❤️‍💋‍👨  
- Should we add Black Jack, maybe add craps  
- Caelan & Micheal to help on Horse Racing front end  
- Micheal to work on watching ads for extra balance  
- Keep an eye on PR

**16th of March (4:00pm Crack of the hour before the Evening)**

- Agreeing on the name (The Bada Bing Casino)  
- Michael will create a PR for his frontend branch into 100-horse racing  
- Getting User Chat working for Roulette  
  - PR up  
- Don’t make changes to 100 horse racing until michael merges his changes  
- If we can clean up 100 horse racing from all the commented out code it should be good to merge into dev.  
- Owen’s changes that he would like to make for horse racing on Tuesday should be in a new branch off dev AFTER we get 100 horse racing merged  
- Starting work on presentation  
- Merged in User Chat

**19th of March (4:00pm Crack of the hour before the Evening, Part 2\)**

- Discussed how horse racing and roulette interact with each other in dev  
  - Worked on debugging  
- Fixed issues with tests  
- Merged outstanding pull requests  
- Made a soft-release to test continuous delivery  
- Discussed and briefly tested running the server in a production environment

**21st of March (10:00 am \- Crack of Dawn: The Sequel)**

- Merged outstanding pull requests  
- Pushed a release to finish sprint 3  
- Tested production  
- Checked the rubric for the sprint and compared what we have  
- Prepared for TA meeting  
- Discussed Sprint 4 and presentation

**21st of March (4:00pm \- Crack of the Hour Before the Evening: Sprint 3 Episode)**

- We are graded on the rest of our features, pushing and running from docker hub, and the unit and integration tests for our other features.  
- Said the roulette and chat feature was cool. The Horse racing UI looks much better. “It’s silly in a funny way :D”. All features looked good to the TA.  
- Showed TA where we can find the unit and integration tests.   
- Showed TA that we pushed our app to DockerHub. Make sure the DockerHub container works by final submission.  
- Make sure the instructions are completely understandable for everything (*us, TA, professor, etc*). Their machines should run the application.  
- We’ll do a cold run of the application.  
- After final submission, all projects are graded best to worst/ranked among the other projects, but it is not a limiting factor of the final grade for the project.  
- Refactor, clean, and make the front end look good\! AVOID BUGS AND MAKE SURE THE APP STILL RUNS\!\!\!  
- For roulette, set the bet payout to occur a little sooner for better feedback.

**23rd of March (2:00pm \- Crack of the last week of the sprint)**

- Ensuring everyone understands what tasks they are assigned to  
- Get everyone to read through everyone's code  
- Planning next meeting

**26th of March (4pm)**

- Niko shows off work (Applause\!)  
- Getting PRs merged in

**28th of March (9:45am Crack of Crack of Dawn)**

- Reviewing our last PRs  
  - Merging some of the last PRs  
- Going over requirements  
  - Need to do additional Load Testing for Chat  
- Dry running our docker to verify that it is working  
  - Worked fine, but needed a sudo 👍  
- Going over Rubric to ensure we don’t lose dumb marks  
- Planning to meet to prep Presentation  
  - Sunday… 8:00 pm

**28th of March (4:00pm \- Almost the Evening, Crack of the Hour Before: Sprint 4 Episode)**

- Niko shared the load testing on roulette, horse racing, and chat features that was implemented for sprint 4\. Our TA mentioned to see if we could provide a table/log after the load testing was done so that the results are easier to understand.  
- Caelan shared how we use **brakeman** for our security analysis in the CI pipeline. Shows how it checks for cross-site scripting, no SQL injection, sanitizing input, etc.  
- Make sure documentation is up-to-date so that it works for the TA and the Prof.  
- Final deliverable due date is April 18th.