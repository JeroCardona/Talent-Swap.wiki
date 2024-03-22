## 1) For delivery 1

#### Product Vision
![Vision Board](https://github.com/JeroCardona/Talent-Swap/assets/115591890/383b9629-5280-4975-9807-24d977b15177)

#### 20 requirements
* The platform SHALL SUPPORT user authentication incluiding sign-up funcionality
* WHILE user is registering the platform SHALL PROVIDE the user WITH THE ABILITY TO record their academic AND employment information especially their work interests
* AFTER the user finishes their registration the platform SHALL BE ABLE TO send TOWARDS TO the database the user's profile
* IF the user makes changes to their information THEN the platform SHALL UPDATE the user's profile in the database
* AFTER entering the web application the platform SHALL DISPLAY all the available exchange vacancies incluiding the details of each one
* Company profile SHALL INCLUDE fields FOR industry, size, location, AND areas of interest. 
* The platform SHALL  IMPLEMENT an algorithm TO match employees with companies based ON qualifications, skills, AND company needs. 
* Users SHALL BE ABLE TO SEARCH for companies OR employees using advanced search AND filtering options. 
* The company user SHALL BE ABLE TO UPLOAD the vacancies that their  company has available for an exchange.
* All user data SHALL BE securely stored AND comply with relevant data protection regulations.
* The platform SHALL FACILITATE seamless communication BETWEEN users and companies, PROVIDING a platform for ongoing interaction and negotiation throughout the exchange process.
* Users SHALL HAVE the option TO UPLOAD AND REVIEW contracts OR agreements tailored to the specific needs of both parties involved in the exchange.
* The platform SHALL FEATURE a user-friendly interface that allows for easy navigation AND access to relevant information.
* The platform SHALL PROVIDE real-time notifications AND updates TO users regarding the status of their applications, matches, AND any relevant communications from participating companies.
* A feedback mechanism SHALL BE integrated INTO the platform, allowing users TO PROVIDE reviews AND ratings based on their experiences during the exchange.
* IF users agree to the provision of the service and the provisions of the contract, THEN the platform SHOULD provide a confirmation by means of a terms and conditions button selection.
* AFTER the user logs on to the platform, THEN platform SHALL ALLOW users and/or candidates TO SEARCH AND APPLY TO job openings and/or talent exchange available on the platform.
* WHILE the user is registering, the platform SHALL allow users to add multimedia elements to their profiles, such as images, videos or links to relevant projects.
* DURING the time of consolidation of a service, the platform SHALL ALLOW for an evaluation system in which companies will determine the knowledge of the candidates through tests, interviews and/or projects.
* DURING the consolidation time of a service, the system SHOULD DISPLAY on the screen the status of the request, alternating between reviewing, accepted or denied.

#### 12 prioritized requirements (MoSCoW template)
* FR01. The web app SHALL SUPPORT user authentication incluiding sign-up funcionality 

* FR02. WHILE user is registering the platform SHALL PROVIDE the user WITH THE ABILITY TO record their academic AND employment information  especially their work interests 

* FR03. The company user SHALL BE ABLE TO UPLOAD the vacancies that their company has available for an exchange. 

* FR04. AFTER entering the web application the platform SHALL DISPLAY all the available exchange vacancies incluiding the details of each one 

* FR05. The employee user SHALL BE ABLE TO APPLY to the vacancies, ONLY IF it's available.

* FR06. The web app SHALL MATCH employees with companies based ON qualifications, skills, AND company needs. 

* FR07. The web app  SHALL PROVIDE the users app WITH THE ABILITY TO  COMMUNICATE BETWEEN them, PROVIDING a chat for ongoing interaction and negotiation throughout the exchange process. 

* FR08. The web app SHALL PROVIDE users WITH THE ABILITY TO UPLOAD contracts OR agreements for other parties to evaluate.

* FR09. IF users agree to the provision of the service and the provisions of the contract, THEN the web app SHOULD SEND a confirmation. 

* FR10. WHILE the user is registering, the web app SHALL ALLOW employee users to add multimedia elements to their profiles, such as images, videos or links to relevant projects. 

* FR11. DURING the consolidation time of a service, the system SHOULD DISPLAY on the screen the status of the request, alternating between reviewing, accepted or denied. 

* FR12. The web app SHALL PROVIDE  employed users WITH THE ABILITY TO REVIEW vacancies based on their experiences after the exchange.

#### Domain Model
> Entities: 
* User
* Vacancy
* Conversation
* Contract
> Attributes:
* User: (ID, User Name, E-mail, User Type) 
* Vacancy: (ID, Description, Duration, Status)
* Conversation: (Date and Time, User[employee], User[Company], Content)
* Contract: (ID, User[employee], User[Company], Terms and Conditions)
> Relationships:
* User-Vacancy: A user can post or apply to several vacancies, but each vacancy only admits one user.
* Vacancy-Conversation: A vacancy can have several conversations, and a conversation can be established in multiple vacancies.
* Conversation-Contract: A conversation can have several contracts associated with it if, for example, different offers are accepted for the same vacancy, but a contract can only be associated with a single conversation.
> Business Rules:
* An employee type user can participate in multiple vacancies as long as it is not at the same time.
* A company type user can have multiple applicants but can only have conversations with one at a time.
* Vacancies can only support one employee type user per period.
* The Vacancy Status can be Open or Closed.
* Start Date and Duration must be specified on vacancies.
* Contracts must be confirmed by both users (employee and company).

![Domain Model](https://github.com/JeroCardona/Talent-Swap/assets/115591890/43ca724d-ade6-4c8d-b2fc-1bb1a1cf1552)

#### High Level-Designed
![imagen](https://github.com/JeroCardona/Talent-Swap/assets/115591890/232b09d1-5191-4e7c-b073-17927b991d94)

#### Pitch
"Imagine a world where businesses can unlock exponential growth by sharing their most valuable asset: their talent. Introducing TalentSwap, the groundbreaking platform revolutionizing the way companies collaborate and learn from one another. With TalentSwap, both large and small businesses can seamlessly trade employees, fostering a dynamic exchange of development tactics, workplace values, and industry insights.

By facilitating this exchange, TalentSwap accelerates the growth of both parties involved, driving innovation and collective advancement for humanity as a whole. Join us in reshaping the future of work and unleashing the full potential of your team with TalentSwap. It's time to change how we work and make a meaningful impact on the world of work. Ready to join the revolution? Discover what TalentSwap can do for you in just a few clicks."

#### Retrospective 1
> What should we keep doing (best practices)?

* We should continue to maintain effective communication among all team members to promptly address doubts, provide mutual support, and facilitate group feedback that allows for more informed decision-making and continuous improvement of the final product. This includes keeping communication channels open and scheduling regular meetings to discuss project progress, identify obstacles, and collaborate on solutions.

> What should we start doing (process improvements)?

* It is essential to begin keeping the Product Owner (in this case, the course instructor) more updated on the project's progress and provide regular information to receive their feedback, perspectives, and suggestions. This will help better align customer expectations with the team's capabilities and ensure the project moves in the right direction. Additionally, we should implement agile project management practices, such as sprint planning and review meetings, to improve transparency and collaboration within the team.

> What should we stop doing (process problems and bottlenecks)?

* We need to stop adding documentation only a few days before the final project delivery. Instead, we should establish a continuous and proactive documentation process from the project's outset, including the regular creation and updating of technical documents, requirements, and specifications. This will help us avoid last-minute work accumulation and ensure complete, accurate, and high-quality documentation. Additionally, we should stop delaying important decisions and address issues promptly to avoid delays and blockages in project progress.

### 2) For delivery 2

#### Deployment Diagram
![image](https://github.com/JeroCardona/Talent-Swap/assets/111713044/15aafb19-215b-4eee-867e-ca9481ffa30c)

#### Component Diagram
![image](https://github.com/JeroCardona/Talent-Swap/assets/111713044/91011e8d-5caf-40cb-8473-2dbb02608adc)

#### Data Model
![Data Model](https://github.com/JeroCardona/Talent-Swap/assets/115591890/d803bfc6-1ea2-47c2-9e42-451ca1105227)

#### Mockups
![image](https://github.com/JeroCardona/Talent-Swap/assets/115591890/d0bb3081-8f40-40f9-888b-535531733283)
![image](https://github.com/JeroCardona/Talent-Swap/assets/115591890/78c0e7f5-4b03-4a6e-b9e6-653aa5396fb9)
![image](https://github.com/JeroCardona/Talent-Swap/assets/115591890/25e5df23-e14a-4308-94a2-7a5bfdac774e) 