Entities: 
> * User
> * Vacancy
> * Conversation
> * Contract
Attributes:
> * User: (ID, User Name, E-mail, User Type) 
> * Vacancy: (ID, Description, Duration, Status)
> * Conversation: (Date and Time, User[employee], User[Company], Content)
> * Contract: (ID, User[employee], User[Company], Terms and Conditions)
Relationships:
> * User-Vacancy: A user can post or apply to several vacancies, but each vacancy only admits one user.
> * Vacancy-Conversation: A vacancy can have several conversations, and a conversation can be established in multiple vacancies.
> * Conversation-Contract: A conversation can have several contracts associated with it if, for example, different offers are accepted for the same vacancy, but a contract can only be associated with a single conversation.
Business Rules:
> * An employee type user can participate in multiple vacancies as long as it is not at the same time.
> * A company type user can have multiple applicants but can only have conversations with one at a time.
> * Vacancies can only support one employee type user per period.
> * The Vacancy Status can be Open or Closed.
> * Start Date and Duration must be specified on vacancies.
> * Contracts must be confirmed by both users (employee and company).

![Domain Model](https://github.com/JeroCardona/Talent-Swap/assets/115591890/43ca724d-ade6-4c8d-b2fc-1bb1a1cf1552)

