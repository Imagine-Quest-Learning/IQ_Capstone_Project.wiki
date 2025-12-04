# IQ Learning Project Overview!

_Please use the Sidebar Menu to navigate to our other Wiki Pages (Meeting Notes, Documentation, etc)_

## Team & Client Info

**Project Name:** Imagine Quest Learning (IQ-Learning)

**Team members:**\
Olivia Jia, 300215786, ojia091@uottawa.ca ; (Developer) \
Jaiden Clee, 300174453, jclee058@uottawa.ca (Project Manager/Developer); \
Ethan Tang, 300231965, etang072@uottawa.ca ; (Developer) \
Jiayi Ma, 300263220, jma144@uottawa.ca (Developer);

**Customer:**
Johanne A. Séguin, Mathematics teacher at Collège catholique Samuel-Genest, seguijoh@gmail.com 

## Play Our Game!
The link to our game can be found [here](https://imagine-quest-learning.github.io/IQ_Capstone_Project/)!

## Project Scope
Imagine Quest Learning is going to be an educational gaming platform for students in elementary school studying Math. Currently, the game content will focus on Grade 7 Math (students of our client). The purpose of the platform is to integrate curriculum content with games that students can play to enhance their learning. These games will be integrated into an online platform, which we are not responsible for developing. We are solely focused on game development. 

We will be continuing the work from a previous Capstone group and the game development will be done with Unity. 

### Winter 2025 Development (1st Semester)
During the first semester, our focus was to develop 4 distinct games. Each team member was responsible for creating one game that related to one math operator (+,-,*,/). Each game was developed in its own repo to keep build integration simple.

The **old repos** can be found here:
 * [Addition Game](https://github.com/Imagine-Quest-Learning/Addition-Game---Castle-Connon-Siege)
 * [Subtraction Game](https://github.com/Imagine-Quest-Learning/subtract-and-sail)
 * [Division Game](https://github.com/Imagine-Quest-Learning/division-scylla)
 * [Multiplication Game](https://github.com/Imagine-Quest-Learning/asteroid_destroyer)

### Fall 2025 Development (2nd Semester)
At the beginning of this semester, the client requested a scope change. Instead of keeping all four games separate, she requested we integrate them into one game and keep the existing 4 games as levels. 

To accommodate this scope change we focused on the following tasks:
 * Developing a single game story-line
 * Picking an asset theme that all elements of the game could use (for consistency)
 * Updating each game to use the chosen asset theme
 * Integrating all four games into one big game

Overall this semester we were able to complete all our objectives. The finished game takes place in a dungeon and the player starts in a "Main Hall" where they have the option to enter 3 rooms. Each room contains an existing game reworked to match the new asset theme. Once a player completes the room, it is closed off. Once all 3 rooms are complete, the player can move to the Boss Battle by moving to the far right end of the Main Hall. Here they complete the 4th challenge in an attempt to win the game. 

### Client Demo & Feedback
On November 25th we were invited to our client's classroom to demo our finished game to her students! We received very positive feedback from both the client and her students. They also gave us a few minor details to fix which we were able to implement before our code freeze on December 2nd. 

Overall we believe we successfully fulfilled the client's requirements and delivered a working product! The client has requested that we share our repository with her so that she can pass it off to another team next semester. 

### Project Architecture
The code for this project can be found in this repository:
 * The **main branch** contains production code
   * We use this branch to push our Unity build code and publish it to Github pages for players to play
 * The **dev branch** contains our development code
   * This was our main working branch throughout the semester. 
   * Commits to this branch also trigger our CI/CD testing pipeline which can be found under Actions in this repo.

### Legal Notes
The client is okay with the main repository being owned by us, and shared with the prof/TAs, as long as it is shared with her. 
The client does not require anyone to sign any legal documents.

## Work Contribution Summaries

### Winter 2025 (1st Semester) Contributions

| Member        | Contributions                           | Hours Contributed Per Week |
| ------------- |:---------------------------------------:|:--------------------------:|
| Jaiden        | Responsible for Asteroid Destroyer Game | ~10 hours                  |
| Ethan         | Responsible for Subtract & Sail Game    | ~10 hours                  |
| Olivia        | Responsible for Cannon Siege Game       | ~10 hours                  |
| Jemma         | Responsible for Division Scylla Game    | ~10 hours                  |

### Fall 2025 (2nd Semester) Contributions

| Member        | Contributions                                           | Hours Contributed Per Week |
| ------------- |:-------------------------------------------------------:|:--------------------------:|
| Jaiden        | Subtraction Room (Flying Bats) & CI/CD Pipeline         | ~12 hours                  |
| Ethan         | Multiplication Room (Ghost Invasion) & Game Publication | ~12 hours                  |
| Olivia        | Division Boss Battle & Test Cases                       | ~12 hours                  |
| Jemma         | Addition Room (Magic Cauldron) & Starting Screen        | ~12 hours                  |


