![Adineh Hospitality Management Platform](cover.png)

Adineh Hospitality Management Platform

Integrated Hospitality, POS & Business Automation System

Production-Deployed | AI-Assisted Development | Digital Transformation

---

Project Overview

The Adineh Hospitality Management Platform is an integrated digital solution developed for Adineh Hotel Apartment and Ciel Rooftop Café in Langarud, Iran.

The platform centralizes hotel operations, restaurant services, financial workflows, staff administration, and digital customer services within a responsive web-based management system.

Designed around real-world business requirements, the platform supports daily hospitality operations and simplifies communication between management, reception, waitstaff, kitchen personnel, and cashiers.

Core Features

Hotel Management

- Room and accommodation management
- Reservation registration and tracking
- Room availability monitoring
- Housekeeping status management
- Guest registration
- Online reservation requests
- WhatsApp-based reservation communication

Café & Restaurant Management

- Point of Sale (POS) system
- Table-based order management
- Quick menu search for waitstaff
- Kitchen order management
- Menu category and product administration
- Product image management
- Availability and pricing controls
- Customer-facing digital QR menu

Financial Management

- Digital cashbox
- Payment registration and settlement
- Unpaid order tracking
- Invoice generation and printing
- Purchase and supplier records
- Revenue monitoring
- Management reports

Website & Customer Experience

- Official hotel website
- Responsive mobile-first interface
- Online reservation request form
- Hotel and café information
- Digital menu integration
- Persian language and RTL interface

User Administration & Security

- Role-based access control
- Staff account management
- Account and password management
- CAPTCHA-protected authentication
- HTTPS encryption
- Automated SSL certificate renewal
- Firewall configuration
- Login rate limiting

---

Technology Stack

Component| Technologies
Frontend| React, TypeScript, Tailwind CSS
Backend| Node.js, Express.js
API| RESTful API
Database| PostgreSQL
ORM| Prisma
Public Website| PHP, HTML, CSS, JavaScript
Containerization| Docker
Web Server| Nginx
Operating System| Ubuntu Linux
Hosting| Virtual Private Server
Security| TLS, HTTPS, CAPTCHA, Firewall
Certificate Management| Let's Encrypt, Certbot
Development Approach| AI-Assisted Software Development

---

System Architecture

The platform consists of several interconnected application layers:

- Presentation Layer: Responsive web interfaces for customers, employees, and management.
- Application Layer: Centralized business logic and REST API services.
- Data Layer: PostgreSQL database managed through Prisma ORM.
- Infrastructure Layer: Docker-based deployment on a Linux VPS.
- Security Layer: HTTPS, authentication, access controls, and network protection.

This architecture supports ongoing development, independent component maintenance, and centralized business data management.

DevOps & Infrastructure Management

The project includes practical experience in:

- Linux server administration
- Docker container deployment
- Nginx reverse proxy configuration
- DNS and multi-domain management
- SSL certificate installation and automated renewal
- Firewall and network configuration
- Production troubleshooting
- Database administration
- Application maintenance and updates

Disaster Recovery

Following a hosting infrastructure failure that resulted in server data loss, the application environment was reconstructed and redeployed.

Recovery activities included:

- Rebuilding the Linux server environment
- Restoring application components from available backups
- Reconstructing the database environment
- Reconfiguring Docker services
- Restoring website and domain accessibility
- Re-establishing HTTPS and security controls
- Restoring operational business services

This experience strengthened the project's approach to infrastructure resilience, backup planning, and business continuity.

---

Application Showcase

The platform includes the following operational interfaces:

Module| Interface
Website| Official Hotel Homepage
Customer Services| Online Reservation Request
Authentication| Secure Login with CAPTCHA
Administration| Management Dashboard
Restaurant| Order Entry & Quick Menu Search
Customer Menu| Digital QR Menu
Product Management| Menu Administration
Procurement| Purchasing & Supply Tracking
Accommodation| Room Status Management
Reception| Reservation Management
Finance| Cashbox & Payment Tracking
Staff| Role-Based User Management
Security| Account & Password Management

Project Leadership

Arash Pourzakaria

Project Lead · Hospitality Management · Digital Transformation · AI-Assisted Development

Responsibilities

- Business requirements analysis
- Product planning and system design
- AI-assisted software development
- Business workflow digitalization
- Production deployment
- Server and infrastructure administration
- System security management
- Operational troubleshooting
- Continuous feature development

The project demonstrates the practical application of artificial intelligence, software engineering tools, and infrastructure management to real-world hospitality operations.

---

Project Status

Operational — Production Deployed

The platform is actively used within a hospitality business and continues to undergo maintenance, development, and functional improvements.

Future Development

- Automated operational notifications
- Enhanced reporting and analytics
- Advanced backup and recovery automation
- Further workflow optimization
- Expanded management capabilities

Official Website

Adineh Hotel Apartment

https://adineh-hotel.ir

Ciel Rooftop Café

https://cafeciel.ir

Privacy & Security

This project contains proprietary business software. Public portfolio materials are intended for professional demonstration purposes.

Production credentials, customer records, financial transactions, confidential configurations, and other sensitive operational information must not be included in public materials.

---

Keywords

Hospitality Technology · Digital Transformation · Business Automation · Hotel Management System · Restaurant POS · Full-Stack Development · DevOps · Linux Administration · Docker · PostgreSQL · AI-Assisted Development · Disaster Recovery

---

© 2026 Adineh Hospitality Management Platform — Arash Pourzakaria

All rights reserved.

---

## Application Screenshots

### Website & Customer Experience

| Official Website | Online Reservation | Digital QR Menu |
|---|---|---|
| ![](01-hotel-website.png) | ![](02-reservation-request.png) | ![](07-digital-menu.png) |

### Administration & Dashboard

| Secure Login | Management Dashboard | Navigation |
|---|---|---|
| ![](03-secure-login.png) | ![](04-dashboard.png) | ![](05-navigation.png) |

### Café & Restaurant Operations

| Order Management | Menu Management | Purchasing |
|---|---|---|
| ![](06-order-entry.png) | ![](08-menu-management.png) | ![](09-purchasing.png) |

### Hotel & Financial Management

| Room Management | Reservations | Cashbox & POS |
|---|---|---|
| ![](10-room-management.png) | ![](11-reservation-management.png) | ![](12-cashbox.png) |

### User Administration & Security

| User Management | Account Management | Password Security |
|---|---|---|
| ![](13-user-management.png) | ![](14-account-management.png) | ![](15-password-management.png) |

*Sensitive operational information has been redacted for portfolio presentation.*


---

## System Architecture Diagram

```mermaid
flowchart TD
    A[Hotel Guests] --> B[Public Website]
    C[Hotel and Cafe Staff] --> D[Management Panel]
    A --> E[Digital QR Menu]

    B --> F[Nginx / HTTPS]
    D --> F
    E --> F

    F --> G[PHP Website]
    F --> H[React and TypeScript]
    H --> I[Node.js REST API]
    I --> J[Prisma ORM]
    J --> K[(PostgreSQL Database)]

    L[Linux VPS and Docker] --> H
    L --> I
    L --> K
    M[Certbot SSL Automation] --> F
```
