# Overview

## Problem Statement

Studious Life is a web application aimed to make working students life easier.  Many working students tend to have a hard time managing their time at school, at home, and at work. This system aims to lessen those time by breaking down in detail what needs to be done, what has been done, and what is yet to be finished.

## Objectives

By implementing class and schedule management, tasks handling, calendar management, budget tracking, and an eLibrary, it aims to make studying in a university more manageable.

## Scope

The system will only include the provided features. Recommended features  are to be recognized but not implemented. For  the first release,  tasks handling and budget management will be implemented. Other functional requirements are implemented in future updates. In addition,  the system's global scope shall only be integrated in the Philippines  standards.  The currency must be in peso/s. However, automated translation from dollar money to pesos may be integrated.

The system does not include  the following:

* Main currency as dollars -- Users cannot have their currency as dollars. However, for international eCash accounts, converting dollar to peso is integrated in the program
* Foreign calendar -- The system's calendar feature must follow the Gregorian calendar and date and time must only stick in the Philippines Standard Time. Holidays or other events must follow the Philippine Standard Calendar.
* eWallet -- The system may only provide summaries of budgets, transactions, and savings, but not integrate a eWallet transactions such as cashless payments and digital money transfers.

## Constraints

| ID | Category | Contraint | Difficulty | Soft/Hard | Reason/Source | Impact on the project |
| :---: | --- | --- | :---: | :---: | --- | :--- |
|  C-01 | People | This project is being built and maintained by a single developer | Hard | Hard | Solo major project |  <ul><li>The  system  may take a lot of time before it gets developed</li><li>The project may not be as polished as one with a complete team</li></ul> |
|  C-02 | Time | The alpha release is estimated to be within the span of six months | Medium | Soft | Better competition while setting a realistic goal. The alpha release may change depending on the developer's free time. | Public release may provide recommendations, issues, or pull requests to the project |
|  C-03 | Time | For school days, time given for this project must be 2-4 hours. For non-school days, time given must be 8 hours. | Medium | Hard | The developer is a student which limits the time for the project. | Based on the user's time in development, the project may be release earlier or later than the specified span range of six months (from C-02) | 
| C-04 | Skills | The developer has knowledge in HTML, CSS, JS Basics, NodeJS and npm basic, and basic relational databases | Medium | Hard | The developer is still not a full-time full-stack  engineer but an aspiring one. | The project may only be implemented in a way that the developer knows, like databases being mostly relational, etc. |
| C-05 | Skills | The developer is willing to learn more about NodeJS, ExpressJS, React, and MongoDB | Hard | Soft | NodeJS is essential for hosting. ExpressJs and MongoDB helps in handling with metadatas in tasks, calendars, and eLibraries. There may be other frameworks or concepts that the developer can learn while creating the system. | The project may become more complete and functional. |
| C-06 | Technology | The system is being built as a website | Hard | Soft | For the time being, the project must integrate a website. An application can be integrated later on after all major features are included. | The project may only be accessed online through the internet. |
| C-07 | Technology | The project must be able to function in Chrome mainly, however, the project must contain elements that specific browsers support. | Hard | Soft |  | The system can be accessed, no matter what browser the user uses, with design changes to ensure that other browsers cannot create errors --- minor or major. |
| C-08 | Legal | Sensitive data such as authorized accounts, passwords, etc. | Medium | Hard | NodeJS is essential for hosting. ExpressJs and MongoDB helps in handling with metadatas in tasks, calendars, and eLibraries. There may be other frameworks or concepts that the developer can learn while creating the system. | The project may become more complete and functional. |
