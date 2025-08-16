# Difme: Freelance marketplace

## Project Overview

In this project, you are challenged to build a robust backend for a modern freelance marketplace, similar to platforms like Upwork or Fiverr. You will build the application to facilitate connections between Employers who post projects requiring specific skills and Freelancers who offer those skills. A core component you will implement is a matching system to connect projects with suitable freelancers.

You will approach this project in a multi-step manner. Each step will introduce new features, allowing you to iteratively build upon your initial design. This structure will highlight for you the importance of adhering to sound software engineering principles from the outset, demonstrating how clean code, object-oriented design, and a focus on scalability and extensibility directly impact the ease and success of adding future functionalities.

## Overall Project Goal

Your overall goal is to develop a scalable, secure, and extensible backend for a freelance marketplace that effectively connects employers with freelancers and maintains user reputation.

## Step 2: Enhanced Features & Interaction

This step focuses on enriching the user experience and introducing more complex business logic, building directly on the well-structured MVP.

1.  Notifications System:
    

-   You will implement an asynchronous notification system using RabbitMQ for event-driven notifications.
    
-   Application Status Change Notification: Freelancers should receive notifications when the status of their application changes (e.g., ACCEPTED, REJECTED).
    
-   New Application Notification: Employers should receive notifications when a new freelancer applies to their project.
    

2.  Microservices Decomposition:
    

-   You will identify logical boundaries within the application and decompose the monolithic backend into at least User Service, Project Service, Notification Service.
    
-   You will implement inter-service communication using HTTP Clients (e.g., Spring WebClient) or gRPC for synchronous calls and RabbitMQ for asynchronous event-driven communication.
    

3.  Enterprise Grade Performance (Optional):
    

-   You will need to optimize the performance of the system in order to lower its response time under high load (e.g. 50 request per second)
    

-   You may need to integrate Redis for caching frequently accessed data (e.g., popular project listings, user profiles) to improve performance and reduce database load.
    
-   You may implement different caching mechanisms like cache-aside, read-through, etc.