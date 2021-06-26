## Table of Contents

- [Introduction](#1-introduction)
    - [Purpose](#11-purpose)
    - [Scope](#12-scope)
    - [Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    - [References](#14-references)
    - [Overview](#15-overview)
- [Overall Description](#2-overall-description)
    - [Vision](#21-vision)
    - [Use-Case-Diagram](#22-use-case-diagram)
- [Specific Requirements](#3-specific-requirements)
    - [Functionality](#31-functionality)
    - [Usability](#32-usability)
    - [Reliability](#33-reliability)
    - [Performance](#34-performance)
    - [Supportability](#35-supportability)
    - [Design Constraints](#36-design-constraints)
    - [Online User Documentation and Help System Requirements](#37-on-line-user-documentation-and-help-system-requirements)
    - [Purchased Components](#purchased-components)
    - [Interfaces](#39-interfaces)
    - [Licensing Requirements](#310-licensing-requirements)
    - [Legal, Copyright And Other Notices](#311-legal-copyright-and-other-notices)
    - [Applicable Standards](#312-applicable-standards)
- [Supporting Information](#4-supporting-information)    

# Software Requirements Specification

## 1. Introduction

### 1.1 Purpose
This document should be a detailed description of our software project "Out-Of-Memory" with all essential features, requirements and specifications.
It contains all design decisions, functionalities and non-functional requirements that were defined and discussed in advance. In addition, the document also mainly describes the behavior and use cases of our software artifact. 

### 1.2 Scope
Our goal is to develop a vocabulary application that is available to pupils and students at no cost and paves the way to better grades. This application should implement all basic functionalities of a standard flashcard system. These will be discussed in detail later. In addition, it should offer innovative new learning methods and make the process of learning enjoyable and diversified.

### 1.3 Definitions, Acronyms and Abbreviations
OOM : Out-Of-Memory

### 1.4 References
| References | Date |
| ---------- | ---- |
| [OOM-Blog](https://blog.oom.butane.dev/index.php/category/dev-blog/) | 09.10.2020 |
| [Angular](https://angular.io) | 26.06.2021 |
| [Spring Boot](https://spring.io/blog/2018/12/12/how-fast-is-spring) | 12.12.2018 |
| [Website Principles](https://www.crazyegg.com/blog/principles-website-usability/) | 24.06.2021 |
| [Googles TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html) | 26.06.2021 |

### 1.5 Overview
In the following the use cases are shown in a specific use case diagram. Furthermore, all requirements and design decisions are now broken down and highlighted in detail.

## 2. Overall Description

### 2.1 Vision
Out Of Memory is designed to support every student in his or her daily learning routine, in order to prevent exmatriculation.

Who is not familiar with this situation? Once again you are faced with a boring marketing exam and forced to memorize 400+ slides with definitions.
We want to counteract this playfully. We implement this by offering the students & pupils a pleasant and simple play and learning experience with our application.

Create your own learning cards for your most hated subject. Let your friends or fellow students revise or rate them.

Test your knowledge in the new Battle-Royal mode or in a brutal one-on-one à la QuizDuel.

Generally speaking Out Of Memory aims to provide the following features:

Create your own flashcards.
Form groups with your friends for your classes.
Share your cards with other users.
Unlock great achievements.
Compete with others.
Comprehensive flashcard editor.

### 2.2 Use-Case-Diagram
![](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/use-case-diagram.jpg)

## 3. Specific Requirements

### 3.1 Functionality

#### 3.1.1 Information / Landing Page 
When first entering the site, the user should be introduced to the general concept of our product. At this point he will also be given the opportunity to either register for the service or sign in with an existing account.

Moreover, the site contains additional information about the project, such as team members and the further development roadmap.

#### 3.1.2 User Management
The registration process allows the user to create a new account, which after logging in will give him access to the functionality of the service.

Subsequently, the user should also have the possibility to change the data of his own account.
In order to comply with data protection regulations, it is of course also possible to delete your own account.

[UC: Manage Users](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/documentation/UC/manageUsers/uc_manageUsers.md)

#### 3.1.3 Dashboard
A general overview page for the registered user summarizing the essential functionalities and providing navigation to the respective sub-pages.

#### 3.1.4 Flashcard Editor
An extensive editor which allows the user to create and edit his own flashcards.

This includes setting the name and the actual content of the flashcards. The content is composed of a front and back, which may contain formatted text as well as graphics.

#### 3.1.5 Flashcard Management
Flashcards are assigned to decks.
A deck serves as a higher-level structuring unit, to which further metadata can be assigned. This allows a precise handling of all flashcards, as well as sorting, filtering  and searching.

[UC: Manage Decks](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/documentation/UC/manageDecks/uc_managedecks.md)
[UC: Manage Flashcards](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/documentation/UC/manageFlashcards/uc_manageflashcards.md)

#### 3.1.6 Community
With the option of making the flashcards also online available, users are part of a globally connected community. 
Users have the possibility to 
share their own portfolio with others and access a huge collection of learning materials themselves.

By providing the decks, users can rate and categorize them. The rating enables the user to evaluate the quality of the accessible content. Thus, a large amount of flawless learning material is available for all future generations.

#### 3.1.7 Groups
Besides being a part of the public community, the group functionality also offers users the possibility of collaboration in closed groups, such as classes or study groups.

Groups are also able to create decks, which are associated to the group and not to a single user. Thus each group member has the ability to make changes, create or delete cards.

[UC: Manage Groups](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/documentation/UC/manageGroups/uc_manageGroups.md)

#### 3.1.8 Basic Learning Functionality
Of course an flashcard system also provides the possibility to learn with the created flashcards. For this purpose we use the standard learning methodology.

[UC: Learn Flashcards](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/documentation/UC/learnFlashcards/uc_learnflashcards.md)

#### 3.1.9 Gamification
In addition to the standard learning methods, a playful approach is also offered to memorize the flashcards.

For this purpose, well-known games are combined with contents being learned. In order to further increase motivation, we also offer activities in which the level of knowledge can be assessed in competitive multiplayer games with other users.

[UC: Gamification](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/documentation/UC/gamification/uc_gamification.md)

#### 3.1.10 Administration
Concealed from the user, a unified management of all data by the staff team is of course also necessary. For this purpose, there is a separate administration area in which user data as well as flashcard and deck data can be maintained in its entirety.

[UC: Manage Users](https://github.com/Out-Of-Memory-Team/out-of-memory/blob/master/documentation/UC/manageUsers/uc_manageUsers.md)

### 3.2 Usability
Our system is unsurpassed in simplicity. As soon as a user has registered, he can find his way around the web application as simply as he likes. Everything is presented trivially, according to the well-known 5 principles of good website usability.

### 3.3 Reliability
The application is 99% fail-safe. The remaining 1% relates to hardware failure on the server machine. Should a user host our web application on their end, there are usually no problems, bugs or crashes.

### 3.4 Performance
Since our backend architecture is based on the Spring Boot framework, we are bound by the limits of this framework in terms of performance.

In the frontend we use Angular, which is very scalable due to its model and currently also one of the best frameworks when it comes to speed and performance.

### 3.5 Supportability
To make life easier for new developers, we have agreed on the following coding conventions:
- Standard Java Conventions (Camel-Case, etc.)
- Backend: Spring Boot MVC architecture (any functionality of the backend should be based on it)
- Frontend: TypeScript code should be based on Google's TypeScript Style Guide.

### 3.6 Design Constraints
Since we are bound to frameworks like Spring Boot MVC and Angular, as mentioned earlier, we can only move architecturally and design-wise within the frameworks. For the persistence of the data we use a PostgreSQL database.
Of course, for additional functions such as authorization or authentication, it is possible to choose certain other design approaches, but experience shows that it is better and faster to make full use of the frameworks used.
Furthermore, we use GitHub Actions as CI/CD pipeline. For this, different steps are introduced that are executed before the final product is deployed. With Maven we build the backend, for the frontend we use npm. Both parts are then merged to a Dockerfile and uploaded as images to our Artifactory JFrog. 

### 3.7 On-line User Documentation and Help System Requirements
At this point we refer to our blogpost (1.4 References). There you can find all kinds of information about installing and using our system. Or click through our GitHub.
### 3.8 Purchased Components
Overall, we only use open source solutions. (Spring Boot MVC, Angular, GitHub Actions, JFrog, Docker, etc.).
### 3.9 Interfaces
[n/a]
#### 3.9.1 User Interfaces
[n/a]
#### 3.9.2 Hardware Interfaces
[n/a]
#### 3.9.3 Software Interfaces
[n/a]
#### 3.9.4 Communications Interfaces
[n/a]
### 3.10 Licensing Requirements
Apache License 2.0
### 3.11 Legal, Copyright, and Other Notices
The code may not be distributed without the consent of at least one developer. 
### 3.12 Applicable Standards
[n/a]
## 4. Supporting Information
See Table of Contents and References.