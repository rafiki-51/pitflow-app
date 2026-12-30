# PitFlow

**Automotive Workshop Management Platform**

Independent Software Engineering Project | Costa Rica

## Project Overview

PitFlow is a web-based management platform designed to support
the daily operations of automotive repair workshops.

The project focuses on centralized customer management, vehicle
records, work order tracking, and secure administrative workflows.

Its architecture combines a modern web application with a relational
database and integrated authentication and authorization mechanisms.

## Implemented Features

- Public landing page.
- User authentication.
- Protected administrative dashboard.
- Customer listing and registration.
- Server-side customer management operations.
- Role-based data access policies.
- Reusable dashboard and navigation components.

## Planned Functional Modules

The database foundation includes support for:

- Vehicle management.
- Workshop work orders.
- Work order comments.
- Work order photographic records.

These modules are part of the database design and require further
application-level implementation.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js App Router, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Next.js Server Actions |
| Database | PostgreSQL, Supabase |
| Authentication | Supabase Auth |
| Authorization | PostgreSQL Row Level Security |
| Version Control | Git, GitHub |
| Hosting Environment | Vercel |

## System Architecture

PitFlow uses the Next.js App Router architecture with public pages,
protected administrative routes, server-side authentication, and
database-backed business operations.

Supabase provides authentication and PostgreSQL database services.

The application separates authentication services, database clients,
business operations, and reusable user interface components.

## Database Engineering

The database foundation includes:

- 6 relational tables.
- 14 database indexes.
- 6 automated timestamp triggers.
- 18 Row Level Security policies.
- Primary and foreign key relationships.

Database schema and access policies are maintained in dedicated SQL files:

- [Database schema](database/schema.sql)
- [Row Level Security policies](database/rls.sql)

## Security & Access Management

The application architecture incorporates:

- Authenticated administrative routes.
- Server-side session management.
- Supabase authentication integration.
- Database-level access control.
- Row Level Security policies.
- Separation of browser and server database clients.

## Local Development

Install dependencies:

```bash
npm install
```

Configure the required Supabase environment variables.

Start the development server:

```bash
npm run dev
```

Open `http://localhost:3000`.

## Project Status

**In development - early-stage MVP.**

Customer management and the authenticated dashboard represent the
initial application foundation. Additional workshop management
modules remain under development.

## Author

**Rafael Estrada**

Software Engineer | IAM, Cloud Security, Web Development & Automation

[GitHub Profile](https://github.com/rafiki-51)
