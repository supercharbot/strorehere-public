# StoreHere - Self Storage Management System

## Overview

StoreHere is a comprehensive self-storage facility management system that provides both customer-facing and administrative functionality for managing storage containers, payments, and customer relationships. The application is built as a React-based web application with AWS Lambda backend services.

## Architecture

### Frontend (React Application)
- **Framework**: React 19.1.0 with React Router for routing
- **Styling**: Tailwind CSS for responsive design
- **Authentication**: AWS Amplify with Amazon Cognito
- **State Management**: React hooks and context
- **Build System**: Create React App

### Backend (AWS Lambda)
- **Runtime**: Node.js with ES modules
- **API Gateway**: RESTful endpoints for payment processing and file management
- **Payment Processing**: Stripe integration for subscriptions and one-time payments
- **Email**: AWS SES for automated notifications
- **File Storage**: AWS S3 for agreements, invoices, and site maps
- **Database**: Amazon DynamoDB for container and customer data

## Core Components

### Customer Portal (`/client`)
- **Dashboard**: Container information, payment status, site maps
- **Billing Management**: Invoice history, payment tracking
- **Document Access**: Download signed agreements and invoices
- **Profile Management**: User account information

### Admin Portal (`/admin`)
- **Container Management**: Track container availability, assignments, and status
- **Client Management**: Customer information and communication
- **Email Templates**: Configurable email notifications
- **System Settings**: Site management and configuration

### Public Pages
- **Landing Page**: Container availability, pricing, waiting list signup
- **Authentication**: Sign in/sign up with email verification
- **Payment Flow**: Stripe checkout integration with subscription setup

## Key Features

### Payment System
- **Initial Payment**: $640 upfront (4 weeks rent + $300 security bond)
- **Recurring Billing**: Weekly, fortnightly, or monthly subscriptions
- **Trial Period**: 28-day trial before recurring charges begin
- **Payment Methods**: Credit cards via Stripe

### Container Management
- **Real-time Availability**: Dynamic container status tracking
- **Automated Assignment**: First-available container allocation
- **Status Tracking**: Available, rented-paid, rented-unpaid states
- **Site Maps**: Visual container location guides

### Communication
- **Automated Emails**: Welcome, payment confirmations, failure notifications
- **Template System**: Configurable email templates in DynamoDB
- **Admin Notifications**: Real-time alerts for new signups and issues

### File Management
- **Agreement Storage**: Signed contracts in S3 with customer metadata
- **Invoice Archival**: Automated PDF storage and retrieval
- **Site Maps**: Location-based container layout images

## Technology Stack

### Dependencies
- **Frontend**: React, React Router, AWS Amplify, Tailwind CSS, Lucide React
- **Backend**: AWS SDK (S3, DynamoDB, SES), Stripe API
- **Development**: Create React App, Jest, Web Vitals
- **Build Tools**: npm scripts for development and production builds

### AWS Services
- **Cognito**: User authentication and authorization
- **Lambda**: Serverless API backend
- **API Gateway**: HTTP API endpoints
- **DynamoDB**: NoSQL database for application data
- **S3**: Object storage for files and documents
- **SES**: Email delivery service

### External Services
- **Stripe**: Payment processing and subscription management
- **Domain**: Custom domain with SSL certificate

## Data Models

### Container Records
- Container number, size, location
- Status (available, rented-paid, rented-unpaid)
- Customer assignment and payment history
- Subscription and bond tracking

### Customer Records
- Cognito user attributes and groups
- Stripe customer and subscription IDs
- Container assignments and billing history
- Communication preferences

### Email Templates
- Configurable subject and body templates
- Variable substitution for personalization
- Template types: welcome, payment_confirmation, payment_failure

## Security

### Authentication & Authorization
- AWS Cognito user pools with MFA support
- Role-based access control (admin vs customer)
- Session management with token validation

### Data Protection
- HTTPS enforcement for all communications
- S3 bucket security with signed URLs
- Environment variable protection for secrets
- Input validation and sanitization

### Payment Security
- PCI-compliant payment processing via Stripe
- No card data storage on application servers
- Webhook signature verification
- Secure API key management

## Deployment

### Environment Configuration
- AWS region and service configurations
- Stripe API keys (test/production)
- Database table names and S3 bucket names
- Email sender addresses and templates

### Build Process
- React application builds to static files
- Lambda function deployment with dependencies
- Environment-specific configuration management
- CI/CD pipeline integration ready

## Business Logic

### Container Lifecycle
1. **Initial Setup**: Container marked as available
2. **Customer Signup**: User registration and verification
3. **Payment Processing**: Stripe checkout and subscription creation
4. **Container Assignment**: Automated allocation to customer
5. **Access Provision**: Gate codes and location information
6. **Ongoing Management**: Payment tracking and status updates

### Payment Flow
1. **Signup**: User creates account and verifies email
2. **Selection**: Available container automatically assigned
3. **Checkout**: Stripe payment for initial fees
4. **Trial Period**: 28 days before recurring billing begins
5. **Recurring Billing**: Automated subscription charges
6. **Status Management**: Payment success/failure handling

### Communication Workflow
1. **Welcome Email**: Sent after successful payment
2. **Payment Confirmations**: Monthly billing notifications
3. **Failure Notifications**: Overdue payment alerts
4. **Administrative Alerts**: New customer notifications
5. **Template Management**: Configurable message content

## File Structure

```
├── Lambda Function/           # AWS Lambda backend code
│   └── index.mjs             # Main Lambda handler
├── public/                   # Static assets and documents
├── src/                      # React application source
│   ├── App.js               # Main application component
│   ├── ClientManagement.js  # Customer portal
│   ├── MainLayout.js        # Admin portal layout
│   ├── Payment.js           # Payment processing
│   ├── HomePage.js          # Public landing page
│   └── [other components]   # Authentication, settings, etc.
├── package.json             # Dependencies and scripts
└── tailwind.config.js       # Styling configuration
```

This application serves as a complete business solution for self-storage operations, handling everything from customer acquisition through ongoing billing and support.
