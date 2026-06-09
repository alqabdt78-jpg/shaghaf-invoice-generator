# Shaghaf Alkhidmah Insurance Invoice Generator System

A professional web-based system that automatically generates insurance invoices and policy documents. Users enter employee information, insurance details, dates, and pricing—the system instantly generates a professionally designed PDF ready for download, printing, or sharing.

## 🎯 Project Overview

**Company Name:** Shaghaf Alkhidmah  
**System Name:** Insurance Invoice & PDF Generation System

### Key Features

✅ **Automatic PDF Invoice Generation** - Professional, branded documents  
✅ **Multi-Insurance Company Support** - Manage 8+ insurance providers  
✅ **Employee & Policy Management** - Track comprehensive employee/policy data  
✅ **Invoice Search & Retrieval** - Multiple search filters available  
✅ **Bulk Invoice Processing** - Excel upload for batch generation  
✅ **Modern Admin Dashboard** - Analytics, reports, and system management  
✅ **QR Code Integration** - Unique code per invoice  
✅ **Multi-language Support** - Arabic & English  
✅ **Role-Based Access Control** - Super Admin, Manager, Employee roles  
✅ **Advanced Reporting** - Revenue, VAT tracking, filterable reports  

## 🛠️ Technology Stack

### Frontend
- **React.js** - UI Framework
- **Tailwind CSS** - Styling
- **TypeScript** - Type Safety

### Backend
- **Laravel 12** - API Server
- **MySQL** - Database
- **DomPDF** - PDF Generation

### Infrastructure
- **AWS S3** or Local Storage - File Management

## 📁 Project Structure

```
shaghaf-invoice-generator/
├── frontend/                 # React.js application
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API services
│   │   ├── utils/           # Utility functions
│   │   └── assets/          # Images, logos, fonts
│   └── package.json
│
├── backend/                  # Laravel API
│   ├── app/
│   │   ├── Models/          # Database models
│   │   ├── Controllers/      # API controllers
│   │   └── Services/        # Business logic
│   ├── routes/
│   ├── database/
│   │   └── migrations/      # Database migrations
│   └── composer.json
│
├── docs/                     # Documentation
│   ├── API.md              # API specification
│   ├── SETUP.md            # Setup guide
│   └── FEATURES.md         # Feature documentation
│
├── docker-compose.yml       # Development environment
├── .env.example             # Environment template
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- PHP 8.2+
- MySQL 8.0+
- Docker (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/alqabdt78-jpg/shaghaf-invoice-generator.git
   cd shaghaf-invoice-generator
   ```

2. **Setup Frontend**
   ```bash
   cd frontend
   npm install
   cp .env.example .env.local
   npm start
   ```

3. **Setup Backend**
   ```bash
   cd backend
   composer install
   cp .env.example .env
   php artisan migrate
   php artisan serve
   ```

## 📋 Main Modules

### 1. Invoice Creation
- Policy holder information input
- Employee details management
- Insurance information configuration
- Automatic invoice numbering (SHG-YYYY-XXXXXX)

### 2. Insurance Company Management
- Add/Edit/Delete companies
- Logo upload and management
- Activate/Deactivate status
- Supports 8+ insurance providers

### 3. PDF Generation
- Professional formatted invoices
- Company logo integration
- QR code generation
- Digital stamps
- Footer with timestamps

### 4. Invoice Management
- Search by: Invoice #, Policy #, Iqama #, Employee Name, Company
- Actions: View, Edit, Download, Print, Email, WhatsApp
- Bulk operations support

### 5. Admin Dashboard
- Analytics & metrics
- User management (Super Admin, Manager, Employee)
- Reports generation
- System settings

## 📊 Database Models

- **Users** - System users with roles
- **InsuranceCompanies** - Insurance providers
- **Invoices** - Generated invoices
- **Policies** - Policy information
- **Employees** - Employee records
- **Reports** - System reports

## 🔐 Security Features

- Secure login with username & password
- Role-based access control
- Activity logging
- Data encryption
- CSRF protection

## 📱 Responsive Design

- Desktop optimized
- Tablet compatible
- Mobile-friendly interface

## 📄 License

This project is proprietary to Shaghaf Alkhidmah.

## 👥 Author

Created for Shaghaf Alkhidmah Insurance Services

---

**Repository:** [alqabdt78-jpg/shaghaf-invoice-generator](https://github.com/alqabdt78-jpg/shaghaf-invoice-generator)
