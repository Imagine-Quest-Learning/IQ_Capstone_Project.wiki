# IQ Learning Project Overview!

_Please use the Sidebar Menu to navigate to our other Wiki Pages (Meeting Notes, Documentation, etc)_

**Project Name:** Imagine Quest Learning (IQ-Learning)

**Team members:**\
Olivia Jia, 300215786, ojia091@uottawa.ca ; (Developer) \
Jaiden Clee, 300174453, jclee058@uottawa.ca (Project Manager/Developer); \
Ethan Tang, 300231965, etang072@uottawa.ca ; (Developer) \
Jiayi Ma, 300263220, jma144@uottawa.ca (Developer);

**Customer:**
Johanne A. Séguin, Mathematics teacher at Collège catholique Samuel-Genest, seguijoh@gmail.com 

**Project Scope:**\
Imagine Quest Learning is going to be an educational gaming platform for students in elementary school studying Math. Currently, the game content will focus on Grade 7 Math (students of our client). The purpose of the platform is to integrate curriculum content with games that students can play to enhance their learning. These games will be integrated into an online platform, which we are not responsible for developing. We are solely focused on game development. 

We will be continuing the work from a previous Capstone group and the game development will be done with Unity. The games should be distinct and do not relate with each other. More specifically, each game will cover one concept.

For the first semester, our focus will be to develop storylines with associated games. As mentioned, the existing games do not connect with each other. We will use the existing games as a template to help us create new games with storylines. 

During the second semester, we anticipate our focus to be adding more features to the games. Our client mentioned having XP points and hearts ("lives") which will be connected to the student's account when they log into the platform. We will focus on retrieving the account information and integrating this into our games. Additionally, we will most likely continue developing new games/storylines. 

Overall, our goal over the two semesters will be to develop games with storylines, based on curriculum content provided by our client. 

**Key Objectives**
1. To develop games for students that require the knowledge of Grade 7 Math Concepts
2. To develop games that are "pre-made" and easy for teachers to use during class time.
3. To develop games within concepts that connect to each other. In other words, creating storylines for each Math concept.

**Anticipated Architecture** \
So far, we expect each game to be a part of its own repository under this main project repo. 

Each game will be hosted on Github pages to allow the client and her students to play (until the online platform is done). 

More details will be added to this section as we move forward and collect more information from the existing work done on this project.

**Legal Notes** \
The client is okay with the main repository being owned by us, and shared with the prof/TAs, as long as it is shared with her. 
The client does not require anyone to sign any legal documents.

**Initial First Release Plans**
1. To gain knowledge on Unity through the existing work.
2. To each develop a simple game, nothing fancy yet.\
    2.1 We aim to have this done by our second sprint (ending on February 9th).

# Summary: Semester 1

**Team Member Contributions**

| Member        | Contributions                           | Hours Contributed Per Week |
| ------------- |:---------------------------------------:|:--------------------------:|
| Jaiden        | Responsible for Asteroid Destroyer Game | ~10 hours                  |
| Ethan         | Responsible for Subtract & Sail Game    | ~10 hours                  |
| Olivia        | Responsible for Cannon Siege Game       | ~10 hours                  |
| Jemma         | Responsible for Division Scylla Game    | ~10 hours                  |

**Did We Accomplish Our Goal This Semester** \
We successfully accomplished what we set out to do this semester with each team member creating a Unity game with full functionality. We were able to create games for Addition, Subtraction, Multiplication, and Division with great client feedback for all of the games. We did have a slight change in system architecture about half way through the semester. Originally we had all the games in one repository, each on a separate branch. However, after meeting with TA Omar, he suggested moving them to separate repos to ensure we did not encounter errors when trying to host them on Github Pages. Considering none of our team members were familiar with Unity before starting this project, we're very proud of the work we were able to accomplish! Additionally, our client was very happy with the games we were able to produce and is excited to see what next semester brings.

**Goals for Next Semester**
1. Implement levels for the current games - requested by the client.
2. Increase unit test code coverage for each of the games 
   * Create a CI/CD pipeline for each game repository to run the directly tests from Github.
3. Create new games for our client
   * We anticipate that game development will be quicker next semester
   * We hope to produce more than one game each over our second semester.
4. Host the games on Github Pages
   * With each game in its own repository, we want to host them on Github Pages so the client (and her students) can play them while the Online Platform is being developed.

