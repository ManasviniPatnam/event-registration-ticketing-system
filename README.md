# event-registration-ticketing-system
A web-based event management and ticketing platform with user authentication, event registration, QR code-based ticket generation, and attendee management.
# Event Registration and Ticketing System

## Project Overview
The Event Registration and Ticketing System is a web-based application designed to simplify event creation, attendee registration, and ticket management. It allows event organizers to create and manage events, while attendees can browse available events, register, and receive digital tickets.

The system aims to reduce manual registration efforts, improve event management efficiency, and provide a seamless ticket booking experience.

## Key Features
- **User Authentication:** Secure login and registration using Amazon Cognito.
- **Role-Based Access:** Separate access for event organizers and attendees.
- **Event Management:** Create, update, view, and manage events.
- **Online Registration:** Allows users to register for available events.
- **Digital Ticket Generation:** Generates unique tickets with QR codes.
- **Ticket Verification:** Enables QR code-based attendee verification.
- **Cloud Storage:** Stores event-related information and ticket documents.
- **Responsive Interface:** User-friendly interface across different devices.

## Technologies Used

**Frontend:**
- HTML5
- CSS3
- JavaScript

**Backend & Cloud Services:**
- AWS Lambda
- Amazon Cognito
- Amazon DynamoDB
- Amazon S3
- Amazon CloudFront

**Additional Concepts:**
- REST APIs
- CRUD Operations
- Serverless Architecture
- Role-Based Access Control (RBAC)
- QR Code Generation
- Cloud Computing

## System Architecture

1. Users access the application through the web interface.
2. Amazon Cognito handles user authentication.
3. AWS Lambda processes application requests.
4. Amazon DynamoDB stores user, event, and registration details.
5. Amazon S3 stores ticket documents and related files.
6. Amazon CloudFront delivers frontend content efficiently.
7. QR codes are generated for digital ticket verification.

## Project Structure

```text
event-registration-ticketing-system/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── events.html
│   ├── dashboard.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
├── backend/
│   ├── auth/
│   ├── events/
│   ├── registration/
│   └── tickets/
│
├── assets/
│
