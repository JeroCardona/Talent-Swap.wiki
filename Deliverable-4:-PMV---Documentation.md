# 1. Project requirements 
***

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
| RF13 | The platform SHALL FEATURE a user-friendly interface that allows for easy navigation AND access to relevant information. | Yes |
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
![Prototipo de Dispositivo Movil Inicio de Sesion Degradado Minimalista Amarillo y Verde (1)](https://github.com/JeroCardona/Talent-Swap/assets/111713044/072f3c59-540a-45a9-8935-eabb9598beee)

***


# 3. System design

## 3.1. Deployment Diagram

![image](https://github.com/JeroCardona/Talent-Swap/assets/111713044/c5b964c6-cdff-4d96-805f-3365474b7ada)

The deployment diagram shows the software elements to be implemented in our web app.
The first node, in the upper left corner, presents the Operating System. Windows, in this case, through various web browsers such as Google Chrome, Firefox, and Opera. On the right side, another node shows the server in which we plan to deploy the app. Google Cloud in this case. Inside, we can see the different languages, frameworks, libraries, functions of our app and database operation

## 3.2. Component Diagram 

![image](https://github.com/JeroCardona/Talent-Swap/assets/111713044/faeb8a0e-8d53-489d-97cc-1e6870dcb2c0)

The component diagram is conformed by 5 modules, with possible functions inside each one. 
Authentication, vacancies, communication, rating, and user/company are our web app modules. Each one of these serves a specific function described through relations the adjacent circles connected to each module and to each other according to their dependency, represented by the arrows in the diagram

## 3.3. Data Model

![image](https://github.com/JeroCardona/Talent-Swap/assets/115591890/4118ec00-5fa2-4091-9e62-81420af05d7b)
Our system utilizes a data model that efficiently organizes information to provide a seamless experience for our users. In this model, each user has a profile that includes their personal information, interests, and role in the system. Vacancies represent available opportunities, with details such as title, description, and duration. When a user expresses interest in a vacancy, our system finds matches between the user's interests and the vacancy description. This is recorded as a 'match', making it easier for users to find relevant opportunities. Additionally, users can interact through conversations about vacancies, which may lead to the creation of contracts to formalize agreements. In summary, our data model is designed to connect users with the right opportunities efficiently and transparently.

***

# 4. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) 
| --------------|-------------| -------------|
| "Difficult to manage, very disorganized."  | This was before frontend development was implemented on it's entirety. An stylized page is a lot easier to navigate. | Yes |
| "Depronto a way for the site to do all the necessary paperwork between you as an employee and the company."  | An actual real-time chat system between employee and company. This solution still wouldn't cover the observation completely. Any functionality regarding potentially classified information may touch into legal terrain, which is out of the project's scope. | No |
| "And one after applying how does one know if they accept it or not?" | An "applied vacancies" tab exclusive to each user. Or a functionality that sends an email directly to the user's mail whenever an offer is either accepted or rejected. | Yes |


***

# 5. Future work

Real-time chat, emailing system, SMS system, Vacancy matching based on AI instead of word-matching, company statistics about applicant comments, feelings and ratings, also making use of AI; evolution to a micro-service architectrue, expanding the scope of the project, not only to connect companies to each other, but also to work as some kind of "hub", or even a learning centre where companies directly educate both independent workers and other companies employees on the needs and skills they're seeking.

# 6. Repository
Installation 
1. Clone the repository on your computer, so that your local branch contains the contents of that branch.
2. Install the `dependencies and libraries` located in `requirements.txt` by running the file.
3. Verify that everything has been downloaded correctly with the `pip list` command.
4. Apply the corresponding `migrations` by executing the `python manage.py makemigrations` command.
5. Confirm the migrations with the `python manage.py migrate` command.
6. Now, run the `python manage.py runserver` command to get the web application up and running.
7. Access `localhost:8000` from the browser of your choice.

Translated with DeepL.com (free version)
# 7.  Video

Link: https://youtu.be/0pDanta4FoQ?si=4FA8CMtTj53sgNJW
Members:
Jerónimo Cardona Osorio
Juan Andrés Montoya Galeano
Verónica Zapata Vargas
Valentina Giraldo Noreña
***

# 8.  Project Management

## 8.1. Backlog

https://github.com/users/JeroCardona/projects/1

## 8.2. Weekly Meetings

https://github.com/JeroCardona/Talent-Swap/wiki/Weekly-Meetings

## 8.3. Retrospective

What should we continue to do (best practices)?
Continuing to work together and with two-way communication is an excellent way to achieve the expected results within the project. Likewise, the division of tasks is indispensable for the collaboration of each of the members within the project.

What should we start doing (process improvements)?
We have to start learning to express ourselves with what we want to achieve and can, in addition, to highlight those skills in which we feel more confident and therefore easier to develop, and also to get out of the comfort zone a little to accept and integrate new and diverse ideas given by all team members.

What should we stop doing (process problems and bottlenecks)?
Miscalculate the time to implement, since we do not make a correct review of how long it will take or what we could achieve in the time I have available. 


***


