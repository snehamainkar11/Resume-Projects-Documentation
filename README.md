# Healthcare Analytics & CMS Submission Platform

## Overview
It is an enterprise healthcare analytics platform designed to process clinical data, evaluate Medicare quality measures, and generate CMS-compliant submissions to the US Government.

The system handles large-scale patient data processing, enabling healthcare providers to monitor performance, generate reports, and submit quality data to CMS (Centers for Medicare & Medicaid Services).

---

## Key Features
- Processing and evaluation of CMS (Medicare) quality measures
- Generation of QRDA (Category I & III) XML files for submission
- Scalable data processing using asynchronous workflows
- RESTful APIs for integration with external systems
- Secure authentication using OAuth2 / OpenID Connect
- High-performance data handling using SQL Server and MongoDB
- Distributed caching and session management using Redis
- Event-driven architecture using Azure services

---

## Architecture

Frontend (ASP.NET MVC / Angular)  
→ Backend (ASP.NET MVC + .NET CORE Web API)  
→ Data Layer (SQL Server + MongoDB)  
→ Async Processing (Workflows / Queues / Workers)  
→ Azure Services (Event Grid, Blob Storage, Containers)

### Key Architectural Highlights
- **Hybrid architecture** (monolith + event-driven processing)
- **ETL pipeline** for data ingestion (SQL → MongoDB)
- **Workflow orchestration** for long-running tasks (QRDA generation)
- **Staging-to-live data promotion** for consistency and zero downtime

---

## Data Flow (High-Level)
1. Data is extracted from SQL Server
2. Loaded into MongoDB staging collections
3. Transformed into patient records
4. Validated and stored in temporary collections
5. Promoted to live collections
6. Calculation engine processes measures
7. Results stored and used for reporting & submission

---

## My Contributions
- Developed backend modules using ASP.NET MVC and C#
- Built and maintained APIs for submission workflows and data processing
- Worked on QRDA file generation logic for CMS submissions
- Implemented Redis caching and session management for performance optimization
- Integrated asynchronous workflows for handling long-running processes
- Worked with MongoDB for patient data storage and retrieval
- Used SQL Server for data extraction and relational operations
- Worked with Entity Framework (EF Core) in ingestion/relational modules for querying structured data
- Debugged and resolved issues in distributed workflows and background processing
- Improved system performance by optimizing queries and caching strategies
- Collaborated in Agile environment with cross-functional teams

---

## Tech Stack
- C#, .NET Framework / .NET Core
- ASP.NET MVC, Web API
- SQL Server
- MongoDB
- Redis (Caching & Session Store)
- Azure (Event Grid, Blob Storage, Container Instances)
- Entity Framework Core (limited usage in relational modules)
- LINQ

---

## Design Patterns & Principles
- Strategy Pattern (submission processing variations)
- Repository / Query Pattern (data access abstraction)
- Dependency Injection (loose coupling)
- Event-driven architecture (asynchronous workflows)
- SOLID principles for maintainable code design

---

## Challenges & Solutions

### 1. Handling Large Healthcare Data
**Challenge:** Processing large volumes of patient data efficiently  
**Solution:** Used MongoDB for document-based storage and optimized data access patterns  

---

### 2. Long-Running Workflows
**Challenge:** Submission generation involved heavy processing  
**Solution:** Implemented asynchronous workflows and background processing  

---

### 3. Cache Consistency
**Challenge:** Avoiding stale data with Redis caching  
**Solution:** Implemented cache invalidation strategies and TTL-based expiration  

---

### 4. Distributed Session Management
**Challenge:** Supporting multiple application instances  
**Solution:** Used Redis as a centralized session store  

---

### 5. Data Consistency During Processing
**Challenge:** Avoid partial data visibility  
**Solution:** Used staging-to-live promotion pattern in MongoDB  

---

## Security
- Authentication handled via OAuth2 / OpenID Connect
- Session data stored securely in Redis
- Role-based authorization using claims and filters

---

## Note
Due to company confidentiality policies, the source code cannot be shared. This repository provides a high-level overview of system architecture, workflows, and contributions.

---

## Author
Sneha Mainkar
