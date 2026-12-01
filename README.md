
# SunDevilConnect — College Club & Event Management System

SunDevilConnect is a full-stack web application I independently designed and developed as an Arizona State University CSE 460 Software Analysis and Design project from August through December 2025.

The application was designed to help students discover and engage with campus clubs and events while giving club officers and administrators role-specific tools for managing organizations, events, memberships, notifications, and requests.

I completed the full software development lifecycle, from requirements analysis and system modeling through architecture, frontend and backend development, database integration, testing, and final presentation.

**Project Type:** Individual academic software engineering project

**Technology Stack:** Java, Spring Boot, React, JavaScript, HTML, CSS, REST APIs, JDBC/JdbcTemplate, MySQL, SQL

**Repository Type:** Technical portfolio case study. Original academic source code is not included.

## Project Overview

SunDevilConnect was built around three primary user roles:

- **Students** — browse clubs and events, register for events, request club membership, receive notifications, submit new-club requests, and flag content.
- **Club Officers** — manage club information, events, membership requests, officers, announcements, re-registration, and dissolution requests.
- **Administrators** — review club registration and dissolution requests, manage flagged content, oversee organizations, and send system-wide notifications.

The original project specification emphasized centralized event discovery, club membership, role-based dashboards, event registration, and administrative oversight.

## Technologies

### Frontend
- React
- JavaScript
- HTML
- CSS

### Backend
- Java
- Spring Boot
- REST APIs
- JDBC / JdbcTemplate

### Database
- MySQL
- SQL

### Development & Design
- Git / GitHub
- Eclipse
- Visual Studio Code
- Object-Oriented Design
- UML
- MVC
- Client-Server Architecture

## Architecture and Design

I selected a three-tier web architecture consisting of:

1. A React single-page frontend
2. A Java Spring Boot backend
3. A MySQL relational database

The frontend communicates with the backend through RESTful API calls, while the backend separates request handling, business logic, and data-access concerns.

The following diagram illustrates the application's high-level architecture:

```mermaid
flowchart TD
    U["Students / Club Officers / Administrators"]
    U --> F["React Frontend"]
    F <-->|REST API requests and responses| C

    subgraph B["Java Spring Boot Backend"]
        C["Controllers"]
        S["Management / Service Layer"]
        D["Repositories / DAOs"]
        C <--> S
        S <--> D
    end

    D <-->|JDBC / JdbcTemplate| DB[("MySQL Database")]
```

The project also applied object-oriented design principles and software design patterns, including Factory, Observer, and Strategy.

## Key Features

### Student Experience

Students can:

- browse clubs and events
- register and unregister for events
- request club membership
- leave clubs
- receive notifications
- submit new club registration requests
- flag inappropriate content
- view personalized club and event information from a role-specific dashboard

### Officer Experience

Club officers can:

- create and manage events
- review membership requests
- manage club information and officers
- send club announcements
- submit club re-registration requests
- submit dissolution requests
- monitor relevant club activity

### Administrator Experience

Administrators can:

- approve or deny club registration and re-registration requests
- process dissolution requests
- review and manage flagged content
- oversee clubs and events
- send targeted or system-wide notifications

## Application Screenshots

### Login and Role-Based Access

Users authenticate through a shared login interface and are routed to role-specific dashboards based on their account type.

![SunDevilConnect login](assets/Login.png)

### Club Discovery

Users can browse available clubs and review their category, description, location, and membership status.

![SunDevilConnect club browser](assets/AllClubs.png)

### Event Discovery

The shared event browser allows users to review upcoming events and sort them by criteria such as date.

![SunDevilConnect event browser](assets/AllEvents.png)

### Student Experience

Students can manage their club memberships from a personalized dashboard.

![SunDevilConnect student club dashboard](assets/Student-MyClubs.png)

### Officer Experience

Club officers can create, edit, and cancel events associated with their organization.

![SunDevilConnect officer event management](assets/Officer-MyEvents.png)

Officers can also review incoming club membership requests and approve or deny them.

![SunDevilConnect officer membership requests](assets/Officer-MemberRequests.png)

### Administrator Experience

Administrators have broader system oversight, including review and management of content reported by users.

![SunDevilConnect flagged content administration](assets/Admin-FlaggedContent.png)

## Software Design

The backend was organized into modular subsystems for areas such as users, events, clubs, notifications, flagged content, and administrative requests.

The project used design patterns to keep those systems modular and extensible:

- **Factory Method** for creating role-specific user objects
- **Strategy Pattern** for interchangeable event sorting behavior
- **Observer Pattern** for notification-related updates

For example, event sorting was designed so that behaviors such as sorting by category, date, location, paid/free status, or popularity could be changed without embedding every variation directly into the UI or controller logic.

## Database Design

The MySQL database supported persistent storage for users, roles, clubs, events, notifications, flagged content, registration requests, dissolution requests, club memberships, event registrations, and notification recipients.

Relational tables and foreign-key relationships were used to connect users, clubs, events, and role-specific data.

## Project Scope

The completed application included:

- a React single-page frontend
- a Spring Boot REST backend
- a MySQL relational database
- role-based dashboards
- club and event management
- event registration
- notifications
- administrative request workflows
- flagged-content management
- reusable object-oriented design patterns

The final implementation included **seven controllers, eight backend subsystems, and more than 70 backend classes.**

## Development Decisions

I chose to complete SunDevilConnect independently, taking responsibility for requirements analysis, architecture, software design, implementation, and testing across all three application layers.

This was my first project using Java Spring Boot. I learned the framework while developing the application and worked through the integration of frontend requests, backend business logic, and relational database operations.

Because the project was completed alongside the first semester of my Computer Science capstone, I prioritized functional completeness, implementation of the required workflows, and maintainable software organization over more extensive visual refinement.

This required balancing interface improvements, architectural decisions, implementation time, and the scope of the required functionality.

## What I Learned

SunDevilConnect gave me experience taking a software system through the full development lifecycle rather than focusing on only one layer of implementation.

The project strengthened my understanding of:

- translating application requirements into technical designs and functional software
- using UML class and use-case diagrams to guide implementation
- applying object-oriented design principles and software design patterns
- developing and integrating frontend, backend, REST API, and relational database functionality
- implementing role-specific interfaces and application workflows
- testing and debugging behavior across interconnected application layers
- managing project scope and development priorities independently
- communicating technical designs and completed functionality through technical documentation and technical and non-technical presentations

The experience reinforced how design decisions made early in development affect implementation, integration, and maintainability throughout the software development lifecycle.

## Source Code

The original source code remains private because this project was completed as university coursework.

This public repository is a technical portfolio case study documenting the application's architecture, design decisions, implemented functionality, and my individual development experience without publishing the original course solution.
