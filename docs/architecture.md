# EduShare Microservices Architecture

## Overview

This document describes the microservices architecture for EduShare, a distributed education sharing platform.

## Architecture Diagram

```mermaid
graph TB
    Client["👥 Client Applications"]
    Web["🌐 Web Browser"]
    Mobile["📱 Mobile App"]
    
    APIGateway["🚪 API Gateway<br/>Load Balancer & Routing"]
    
    AuthService["🔐 Auth Service<br/>Authentication & Authorization"]
    UserService["👤 User Service<br/>User Management"]
    CourseService["📚 Course Service<br/>Course Management"]
    LessonService["📖 Lesson Service<br/>Lesson Content"]
    EnrollmentService["✅ Enrollment Service<br/>User Enrollments"]
    PaymentService["💳 Payment Service<br/>Transactions"]
    NotificationService["📧 Notification Service<br/>Emails & Alerts"]
    
    AuthDB["🗄️ Auth DB"]
    UserDB["🗄️ User DB"]
    CourseDB["🗄️ Course DB"]
    LessonDB["🗄️ Lesson DB"]
    EnrollmentDB["🗄️ Enrollment DB"]
    PaymentDB["🗄️ Payment DB"]
    
    MessageQueue["📬 Message Queue<br/>RabbitMQ/Kafka"]
    Cache["⚡ Cache Layer<br/>Redis"]
    FileStorage["📦 File Storage<br/>S3/Cloud Storage"]
    
    LoggingMonitoring["📊 Logging & Monitoring<br/>ELK Stack/Prometheus"]
    ServiceRegistry["📍 Service Registry<br/>Consul/Eureka"]
    ConfigServer["⚙️ Config Server<br/>Centralized Config"]
    
    Client --> Web
    Client --> Mobile
    
    Web --> APIGateway
    Mobile --> APIGateway
    
    APIGateway --> AuthService
    APIGateway --> UserService
    APIGateway --> CourseService
    APIGateway --> LessonService
    APIGateway --> EnrollmentService
    APIGateway --> PaymentService
    
    AuthService --> AuthDB
    AuthService --> Cache
    UserService --> UserDB
    UserService --> Cache
    CourseService --> CourseDB
    CourseService --> FileStorage
    LessonService --> LessonDB
    LessonService --> FileStorage
    EnrollmentService --> EnrollmentDB
    PaymentService --> PaymentDB
    
    AuthService --> MessageQueue
    EnrollmentService --> MessageQueue
    PaymentService --> MessageQueue
    NotificationService --> MessageQueue
    
    NotificationService -.->|Email Delivery| Client
    
    AuthService --> ServiceRegistry
    UserService --> ServiceRegistry
    CourseService --> ServiceRegistry
    LessonService --> ServiceRegistry
    EnrollmentService --> ServiceRegistry
    PaymentService --> ServiceRegistry
    NotificationService --> ServiceRegistry
    
    AuthService --> LoggingMonitoring
    UserService --> LoggingMonitoring
    CourseService --> LoggingMonitoring
    LessonService --> LoggingMonitoring
    EnrollmentService --> LoggingMonitoring
    PaymentService --> LoggingMonitoring
    NotificationService --> LoggingMonitoring
    
    ConfigServer -.->|Configuration| AuthService
    ConfigServer -.->|Configuration| UserService
    ConfigServer -.->|Configuration| CourseService
    ConfigServer -.->|Configuration| LessonService
    ConfigServer -.->|Configuration| EnrollmentService
    ConfigServer -.->|Configuration| PaymentService
    ConfigServer -.->|Configuration| NotificationService
```

## Service Descriptions

| Service | Purpose | Key Responsibilities |
|---------|---------|----------------------|
| **API Gateway** | Single entry point for all client requests | Request routing, load balancing, rate limiting |
| **Auth Service** | Authentication & Authorization | User login/logout, JWT token management, permission checks |
| **User Service** | User profile management | User registration, profile updates, user data |
| **Course Service** | Course catalog & management | Create/update courses, course metadata, instructor management |
| **Lesson Service** | Lesson content delivery | Lesson content storage, video/document management |
| **Enrollment Service** | User course enrollments | Track user enrollments, manage access rights |
| **Payment Service** | Payment processing | Handle transactions, billing, subscription management |
| **Notification Service** | User notifications | Send emails, SMS, in-app notifications |

## Data Flow

1. **User Registration**: Client → API Gateway → Auth Service → User Service → Databases
2. **Course Enrollment**: Client → API Gateway → Enrollment Service → Message Queue → Notification Service
3. **Payment Processing**: Client → API Gateway → Payment Service → Message Queue → Notification Service
4. **Content Delivery**: Client → API Gateway → Lesson Service → File Storage

## Infrastructure Components

- **API Gateway**: Handles all incoming requests and routes them to appropriate microservices
- **Service Registry**: Enables service discovery and dynamic routing
- **Message Queue**: Asynchronous communication between services
- **Cache Layer**: Improves performance and reduces database load
- **File Storage**: Centralized storage for videos, documents, and media files
- **Databases**: Each service has its own database (database per service pattern)
- **Config Server**: Centralized configuration management for all services
- **Logging & Monitoring**: Centralized logging and performance monitoring

## Key Features

✅ **Scalability**: Each microservice can be scaled independently  
✅ **Resilience**: Service failures are isolated and don't cascade  
✅ **Flexibility**: Different services can use different technologies  
✅ **Maintainability**: Small, focused services are easier to maintain  
✅ **Deployment**: Services can be deployed independently  

## Technology Stack (Recommended)

- **Backend Framework**: Spring Boot, Node.js, or Go
- **API Gateway**: Kong, AWS API Gateway, or Nginx
- **Message Queue**: RabbitMQ, Apache Kafka, or AWS SQS
- **Database**: PostgreSQL, MongoDB, MySQL (polyglot persistence)
- **Cache**: Redis
- **Service Registry**: Consul, Eureka, or Kubernetes Service Discovery
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **Monitoring**: Prometheus, Grafana, ELK Stack
