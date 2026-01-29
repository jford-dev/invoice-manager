# Invoice Manager

A modern **Invoice Management System** built with **.NET 6+** that enables businesses to create, manage, and track invoices efficiently. The project follows clean architecture principles and is designed to be scalable, maintainable, and production-ready.

---

## 🚀 Features

- Create, update, and delete invoices  
- Manage customers and billing details  
- Line-item based invoice calculation (tax, discounts, totals)  
- Invoice status tracking (Draft, Sent, Paid, Overdue)  
- Secure authentication and role-based authorization  
- RESTful APIs for integration with external systems  
- Pagination, filtering, and sorting for invoice records  
- Audit-friendly data model suitable for financial workflows  

---

## 🏗️ Architecture

The application follows **Clean Architecture** and **Domain-Driven Design (DDD)** concepts:

```
src/
 ├── InvoiceManager.API
 ├── InvoiceManager.Application
 ├── InvoiceManager.Domain
 ├── InvoiceManager.Infrastructure
 └── InvoiceManager.Tests
```

---

## 🧰 Tech Stack

- .NET 6+ / ASP.NET Core
- C#
- Entity Framework Core
- SQL Server / PostgreSQL
- JWT Authentication
- FluentValidation
- Swagger / OpenAPI
- xUnit

---

## ⚙️ Getting Started

### Prerequisites

- .NET SDK 6.0 or later
- SQL Server or PostgreSQL
- Visual Studio / VS Code

### Setup

```bash
git clone https://github.com/jford-dev/invoice-manager.git
cd invoice-manager
dotnet ef database update
dotnet run --project src/InvoiceManager.API
```

---

## 🧪 Testing

```bash
dotnet test
```

---

## 📄 License

MIT License
