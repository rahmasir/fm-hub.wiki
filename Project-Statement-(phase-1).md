# Difme: Freelance marketplace

## Project Overview

In this project, you are challenged to build a robust backend for a modern freelance marketplace, similar to platforms like Upwork or Fiverr. You will build the application to facilitate connections between Employers who post projects requiring specific skills and Freelancers who offer those skills. A core component you will implement is a matching system to connect projects with suitable freelancers.

You will approach this project in a multi-step manner. Each step will introduce new features, allowing you to iteratively build upon your initial design. This structure will highlight for you the importance of adhering to sound software engineering principles from the outset, demonstrating how clean code, object-oriented design, and a focus on scalability and extensibility directly impact the ease and success of adding future functionalities.

## Overall Project Goal

Your overall goal is to develop a scalable, secure, and extensible backend for a freelance marketplace that effectively connects employers with freelancers and maintains user reputation.

## Step 1: Minimum Viable Product (MVP) - The Foundation

The primary goal of this initial phase is to establish a solid, working foundation for the freelance marketplace. While focusing on core functionality, it is paramount that participants strictly adhere to fundamental software engineering principles. This includes:

-   Clean Code: Write readable, maintainable, and understandable code.
    
-   Object-Oriented Programming (OOP) Principles: Apply encapsulation, inheritance, polymorphism, and abstraction effectively.
    

-   SOLID Principles: Adhere to the Single Responsibility Principle, Open/Closed Principle, Liskov Substitution Principle, Interface Segregation Principle, and Dependency Inversion Principle.
    
-   Common Design Patterns: Utilize appropriate design patterns (e.g., Factory, Singleton, Strategy, Repository, Service) to solve recurring design problems and improve code structure.
    

-   Scalability & Extendability: Design the system with future growth and new features in mind, anticipating increased load and new requirements.
    
-   Robustness: Implement proper error handling and validation.
    
-   Testability: Ensure code is easily testable with unit and integration tests.
    

### MVP Core Requirements:

1.  User Management:
    

-   User Registration: You must allow new users to register as either an Employer or a Freelancer.
    
-   User Authentication: You will implement secure login functionality for registered users using Spring Security.
    
-   User Profiles:
    

-   Freelancer Profile: You need to include basic details (e.g., name, contact, bio).
    
-   Employer Profile: You need to include basic details (e.g., company name, contact).
    

-   Role-Based Authorization: You will differentiate access based on Employer and Freelancer roles (e.g., only employers can create projects, only freelancers can apply).
    

2.  Skill Management:
    

-   You must define a set of predefined Skills (e.g., "Java", "Spring Boot", "Database Design", "Frontend Development").
    
-   Freelancer Skill Association: Freelancers should be able to associate a list of their skills with their profile.
    

3.  Project Management:
    

-   Project Creation: Employers must be able to create new Projects, specifying:
    

-   Title, Description
    
-   Required Skills (a list of predefined skills)
    

-   Project Listing: All users (or at least authenticated users) should be able to view a list of available projects.
    
-   Project Details: Users should be able to view the full details of a specific project.
    

4.  Application Management:
    

-   Apply to Project: Freelancers must be able to apply to projects they are interested in. An application should include a cover letter/message.
    
-   View Applications: Employers must be able to view all applications for their posted projects.
    
-   Application Status: Applications should have a basic status (e.g., PENDING).
    

5.  Data Persistence:
    

-   You will use JPA and Hibernate to persist all application data to a PostgreSQL database.
    

6.  Testing(Optional):
    

-   You must implement JUnit and Mockito for unit and integration tests to ensure the correctness of core functionalities.
    

  

## Evaluation Criteria:

Projects will be evaluated based on:

-   Functionality: Completeness and correctness of implemented features for each step.
    
-   Code Quality: Adherence to clean code principles, readability, maintainability, and proper use of OOP.
    
-   Architectural Design: Scalability, extensibility, modularity, and appropriate use of design patterns.
    
-   Testing: Comprehensive unit and integration test coverage.
    
-   Error Handling & Robustness: Graceful handling of errors and edge cases.
    
-   Documentation: Clear README, API documentation (e.g., using Swagger/OpenAPI if time permits).
    
-   Git Usage: Proper use of Git for version control and collaboration.