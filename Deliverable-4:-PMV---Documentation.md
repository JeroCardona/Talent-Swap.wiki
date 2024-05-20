# 1. Project requirements 
***

[List all functional requirements from Deliverable 1 and indicate which were developed and which were not. If new requirements were defined in the project's development, add them to this table as well. The requirements must be written in the correct format.]

| Requirement identifier | Requirement | Developed (Yes / No) 
| --------------|-------------| -------------|
| RF1  | The web application SHALL SUPPORT user authentication including sign-up functionality. | Yes |
| RF2  | WHILE user is registering the web application SHALL PROVIDE the user WITH THE ABILITY TO record their academic AND employment information especially their work interests. | Yes |
| RF3  | The company user SHALL BE ABLE TO UPLOAD the vacancies that their company has available for an exchange. | Yes |
| RF4  | AFTER entering the web application, it will SHALL DISPLAY all the available exchange vacancies including the details of each one. | Yes |
| RF5  | The employee user SHALL BE ABLE TO APPLY to the vacancies, ONLY IF it's available. | Yes |
| RF6  | The web app SHALL MATCH employees with companies based ON qualifications, skills, AND company needs. | Yes |
| RF7  | The web app SHALL PROVIDE the users app WITH THE ABILITY TO COMMUNICATE BETWEEN them, PROVIDING a chat for ongoing interaction and negotiation throughout the exchange process. | No |
| RF8  | The web app SHALL PROVIDE users WITH THE ABILITY TO UPLOAD contracts OR agreements for other parties to evaluate. | Yes |
| RF9  | IF users agree to the provision of the service and the provisions of the contract, THEN the web app SHOULD SEND a confirmation. | Yes |
| RF10 | WHILE the user is registering, the web app SHALL ALLOW employee users to add multimedia elements to their profiles, such as images, videos or links to relevant projects. | - |
| RF11 | DURING the consolidation time of a service, the system SHOULD DISPLAY on the screen the status of the request, alternating between reviewing, accepted or denied. | Yes |
| RF12 | The web app SHALL PROVIDE employed users WITH THE ABILITY TO REVIEW vacancies based on their experiences after the exchange. | Yes |
| RF13 | The platform SHALL FEATURE a user-friendly interface that allows for easy navigation AND access to relevant information. | - |
| RF14 | The platform SHALL PROVIDE real-time notifications AND updates TO users regarding the status of their applications, matches, AND any relevant communications from participating companies. | No |
| RF15 | A feedback mechanism SHALL BE integrated INTO the platform, allowing users TO PROVIDE reviews AND ratings based on their experiences during the exchange. | Yes |
| RF16 | IF users agree to the provision of the service and the provisions of the contract, THEN the platform SHOULD provide a confirmation by means of a terms and conditions button selection. | - |
| RF17 | AFTER the user logs on to the platform, THEN platform SHALL ALLOW users and/or candidates TO SEARCH AND APPLY TO job openings and/or talent exchange available on the platform. | Yes |
| RF18 | DURING the time of consolidation of a service, the platform SHALL ALLOW for an evaluation system in which companies will determine the knowledge of the candidates through tests, interviews and/or projects. | - |
| RF - | IF the user makes changes to their information THEN the platform SHALL UPDATE the user's profile in the database | - |
| RF - | The web app SHALL SHOW the user's profile with their submitted information | - |
| RF - | Users SHALL BE ABLE TO SEARCH for companies OR employees using advanced search AND filtering. | Yes |
| RF - | The web app SHALL PROVIDE the company user with information about the work experience of all registered employee users. | Yes |
| RF - | The platform SHALL FEATURE a user-friendly interface that allows for easy navigation AND access to relevant information. | - |









# 2. Infographic

Make an Infographic of the Product/Service, which should contain the following parts:
1. 	Product Name
2.	Authors + University
3.	Problem it solves
4.	Product description
5.	Innovation, Differentiators, Product Benefits



***


# 3. System design

## 3.1. Deployment Diagram

![Captura de pantalla 2024-04-21 203822](https://github.com/JeroCardona/Talent-Swap/assets/111713044/65fb3ac5-3808-41b6-acde-3a02265a00e1)

The deployment diagram shows the software elements to be implemented in our web app.
The first node, in the upper left corner, presents the Operating System. Windows, in this case, through various web browsers such as Google Chrome, Firefox, and Opera. On the right side, another node shows the server in which we plan to deploy the app. Google Cloud in this case. Inside, we can see the different languages, frameworks, libraries, functions of our app and database operation

## 3.2. Component Diagram 

![Captura de pantalla 2024-04-21 202108](https://github.com/JeroCardona/Talent-Swap/assets/111713044/733b6755-2e66-457d-b517-bfcd84bf41ac)

The component diagram is conformed by 5 modules, with possible functions inside each one. 
Authentication, vacancies, communication, rating, and user/company are our web app modules. Each one of these serves a specific function described through relations the adjacent circles connected to each module and to each other according to their dependency, represented by the arrows in the diagram

## 3.3. Data Model

![image](https://github.com/JeroCardona/Talent-Swap/assets/115591890/4118ec00-5fa2-4091-9e62-81420af05d7b)
Our system utilizes a data model that efficiently organizes information to provide a seamless experience for our users. In this model, each user has a profile that includes their personal information, interests, and role in the system. Vacancies represent available opportunities, with details such as title, description, and duration. When a user expresses interest in a vacancy, our system finds matches between the user's interests and the vacancy description. This is recorded as a 'match', making it easier for users to find relevant opportunities. Additionally, users can interact through conversations about vacancies, which may lead to the creation of contracts to formalize agreements. In summary, our data model is designed to connect users with the right opportunities efficiently and transparently.

***

# 4. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) 
| --------------|-------------| -------------|
| "Dificil de manejar, muy desorganizada."  | This was before frontend development was implemented on it's entirety. An stylized page is a lot easier to navigate. | Yes |
| "Depronto una manera de que la página haga todos los trámites necesarios entre uno como empleado y la empresa."  | An actual real-time chat system between employee and company. This solution still wouldn't cover the observation completely. Any functionality regarding potentially classified information may touch into legal terrain, which is out of the project's scope. | No |
| "¿Y uno después de aplicar cómo sabe si lo aceptan o no?" | An "applied vacancies" tab exclusive to each user. Or a functionality that sends an email directly to the user's mail whenever an offer is either accepted or rejected. | Yes |


***

# 5. Future work

Real-time chat, emailing system, SMS system, Vacancy matching based on AI instead of word-matching, company statistics about applicant comments, feelings and ratings, also making use of AI; evolution to a micro-service architectrue, expanding the scope of the project, not only to connect companies to each other, but also to work as some kind of "hub", or even a learning centre where companies directly educate both independent workers and other companies employees on the needs and skills they're seeking.

# 6. Repository


[In GitHub or AzureDevOps should be the repository with the commits of each of the members. In addition, each commit must have descriptive and clear comments (indicating which requirement is being developed). 

In the README file indicate: 
- The libraries that must be installed before running the program. The commands (with their respective parameters, if required) to install the libraries. 
- The commands (with their respective parameters, if required) to run the program.] 

***

# 7.  Video

Add the link to the video, ensuring access (YouTube, Vimeo). 
All members must appear at some point in the video. 
Length of the video: Between 00:04:00 and 00:05:00 minutes.

Video structure: 
1.	Pitch, presented by ONE of the members [00:01:00 minutes]. 
* •	Team members 
* •	Project name 
* •	Problem 
* •	Solution 
3.	Evidence of the application's operation, highlighting the most important functionalities [00:03:00 minutes]. 
4.	Evidence of the Product Owner's and/or potential users' perceptions [00:01:00 minutes]. 

***

# 8.  Project Management

## 8.1. Backlog

[Requirements in the requested structure and with acceptance criteria, updated status, tasks and responsible individuals.] 

## 8.2. Weekly Meetings

[Record weekly meetings (each student should answer: What did you do last week? What are you going to do this week? Are there any obstacles in the way?). Meetings with the Product Owner must be recorded. Follow-up activities with project managers should be participated in and recorded].

## 8.3. Retrospective

What should we continue to do (best practices)?


What should we start doing (process improvements)?


What should we stop doing (process problems and bottlenecks)?



***


