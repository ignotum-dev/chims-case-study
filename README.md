# CHIMS (Citizens Health Information Management System) - Backend Architecture Case Study

> **⚠️ Disclaimer:** This repository serves as a portfolio case study. The actual source code remains private and proprietary to Minalin Dialysis Center - Minalin Pampanga. This document outlines the architectural decisions, technologies used, and problems solved without disclosing sensitive intellectual property or patient data.

---

## 📖 Project Overview
**Client:** Minalin Dialysis Center - Minalin Pampanga  
**Role:** Senior Backend Developer  
**Status:** In Production  
**Focus:** Healthcare Management API, Multi-Role Access Control, Complex Data Relationships

A comprehensive healthcare management system backend designed for Minalin Dialysis Center -  Minalin Pampanga to handle citizen registration, medical consultations, diagnostic services, and multi-hospital coordination across wellness centers. The system manages thousands of patient records with strict compliance to the Philippine Data Privacy Act of 2012, role-based access control for government healthcare workers, and complex medical data relationships.

---

## 🛠️ Tech Stack & Tools

| Category | Technologies Used |
| :--- | :--- |
| **Languages & Frameworks** | PHP 8.x, Laravel 10.x |
| **Database** | MySQL 8.0 |
| **Authentication** | Laravel Sanctum (Token-based Authentication) |
| **API Standards** | RESTful API, JSON responses |
| **Development Tools** | Composer, Git, Postman |
| **Design Patterns** | Repository Pattern, Policy-based Authorization |

---

## 🏗️ System Architecture (High Level)

*Below is a simplified representation of the healthcare management system architecture.*

```mermaid
graph TD
    %% Client Layer
    Client([Web / Mobile Client])
    
    %% Middleware Layer
    subgraph Middleware [HTTP Layer]
        Auth[Sanctum Auth]
        Role[RoleMiddleware]
        Log[LogRequests]
    end

    %% Controller Layer
    subgraph Controllers [Controllers]
        CitizenCtrl[CitizenController]
        ConsultCtrl[ConsultationController]
        DialysisCtrl[DialysisController]
        AuthCtrl[UserController / Login]
    end

    %% Validation Layer
    subgraph Requests [Form Requests]
        CitReq[CitizenRequest]
        ConReq[StoreConsultationFormRequest]
        DialReq[StoreDialysisSessionRequest]
    end

    %% Service Layer
    subgraph Services [Service Layer]
        UserService[UserService]
        AccessService[LoginAccessControlService]
        GenTraits[Traits: Generator/ResponseAPI]
    end

    %% Repository Layer
    subgraph Repositories [Repository Pattern]
        BaseRepo[BaseRepository]
        CitRepo[CitizenRepository]
        UserRepo[UserRepository]
    end

    %% Model Layer
    subgraph Models [Eloquent Models]
        User[User]
        Citizen[Citizen]
        Consult[Consultation]
        Dialysis[DialysisSession]
    end

    %% Database & External
    DB[(MySQL Database)]
    Redis[(Redis Cache)]
    Pusher[Pusher / Events]

    %% Connections
    Client -->|API Request| Auth
    Auth --> Role
    Role -->|Route Dispatch| Controllers
    
    CitizenCtrl -->|Validate| CitReq
    ConsultCtrl -->|Validate| ConReq
    
    CitizenCtrl -->|Business Logic| CitRepo
    AuthCtrl -->|Logic| UserService
    UserService --> AccessService
    
    CitRepo -->|Extends| BaseRepo
    UserRepo -->|Extends| BaseRepo
    
    BaseRepo -->|Query| Models
    Models <--> DB
    Models -.->|Cache| Redis
    
    %% Event Broadcasting found in composer.json
    Controllers -.->|Events| Pusher
```

---

## 🚀 Key Contributions

### 1. Government Healthcare API Development

* Designed and implemented **50+ RESTful endpoints** across multiple modules (Citizens, Consultations, Diagnostics, Users) for Minalin Dialysis Center - Minalin Pampanga.
* Built comprehensive **filtering, searching, and pagination** system supporting complex queries:
  - Filter by wellness center/hospital, scheduled date, sex, status, specialty
  - Multi-field search across citizen names, barangay, medical records, and service types
  - Location-based filtering (Barangay, City, Province level)
  - Sortable by multiple columns with configurable page sizes
* Implemented strict **request validation** using Laravel Form Requests with custom rules compliant with Philippine data privacy standards.

**Example Endpoint:**
```
GET /admin/consultations?hospital=WELLNESS_CENTER&specialty=OB&status=COMPLETED&search=John&per_page=10&sort_by=scheduled_date
```

### 2. Advanced Role-Based Access Control (RBAC)

* Architected a **hierarchical role system** supporting 9+ roles: ROOT, ADMIN, DOCTOR, DIALYSIS_ENCODER, DIAGNOSTIC_ENCODER, LABORATORY_ENCODER, GENERAL_SERVICE_ENCODER, VIP_ENCODER, ENCODER
* Implemented **Laravel Policies** for fine-grained authorization on 20+ controller actions.
* Built role hierarchy table allowing dynamic permission inheritance.
* Secured sensitive operations (password changes, account activation/deactivation) with multi-level authorization checks.

**Role Hierarchy:**
```
ROOT (Full System Access)
  └─ ADMIN (User Management, All Medical Records)
      └─ DOCTOR (Medical Services, Consultations)
          └─ DIALYSIS_ENCODER (Dialysis)
            └─ DIAGNOSTIC_ENCODER (Diagnostics)
                └─ LABORATORY_ENCODER (Laboratories)
                    └─ GENERAL_SERVICE_ENCODER, VIP_ENCODER, ENCODER ( Specific Services)
```

### 3. Repository Pattern Implementation

* Abstracted database logic into **Repository classes** for better testability and separation of concerns.
* Created reusable repositories for complex operations. Here are some of the repositories:
  - `LoginRepository`, `RegisterRepository`, `LogoutRepository`
  - `IndexUserRepository`, `IndexCitizenRepository`
* Centralized query logic enabling easier maintenance and consistent API responses.

### 4. Complex Medical Data Modeling

* Designed normalized database schema handling:
  - **Citizen management** with 30+ fields (demographics, Philippine address system - Barangay/City/Province, medical history, contact info)
  - **Consultation system** linking citizens, doctors, specialties, and wellness center services
  - **Doctor-Specialty relationships** with PRC (Professional Regulation Commission) license validation
  - **Hospital/Wellness center service tracking** with status workflows (PENDING → COMPLETED)
  - **Philippine identification systems** (PhilHealth, National ID, SSS, GSIS, TIN, Passport, PDD Number)
* Implemented **data uniqueness validation** across multiple Philippine government IDs (PhilHealth, TIN, Passport, SSS/GSIS, PDD numbers).

### 5. Security & Data Protection (DPA 2012 Compliant)

* Implemented **Laravel Sanctum** token-based authentication with automatic token revocation on password changes.
* Built **account lockout mechanism** after failed login attempts with admin-only unlock capability.
* Secured sensitive PII (Personally Identifiable Information) with validation and sanitization in compliance with **Philippine Data Privacy Act of 2012 (RA 10173)**.
* Implemented **activity logging** and audit trails on critical operations for government transparency and accountability.
* Used **database transactions** to ensure data consistency across multi-table operations.
* Protected sensitive citizen data including biometrics, e-signatures, and vaccination certificates stored securely.

---

## 🧠 Challenges & Solutions

### Challenge 1: Complex Multi-Role Authorization for Government Healthcare Workers
**Problem:** Different government healthcare worker roles (Doctor, Nurse, Encoder, Admin) at Minalin Dialysis Center - Minalin Pampanga needed granular access to different parts of citizen records and wellness center services.

**Solution:** Implemented a combination of Laravel Policies and custom middleware. Created a `role_hierarchies` table allowing dynamic role management aligned with LGU organizational structure. Built authorization checks in controllers using `$this->authorize()` pattern, ensuring each action validates user permissions before execution.

**Result:** Secure, maintainable authorization system supporting 6 government roles (ROOT, ADMIN, DOCTOR, NURSE, DIALYSIS_ENCODER, ENCODER) with minimal code duplication.

---

### Challenge 2: Advanced Search & Filter Performance at Minalin Dialysis Center
**Problem:** Healthcare workers needed to quickly find citizens from thousands of records using multiple search criteria simultaneously (name, vaccination status, consultation history).

**Solution:** 
- Built dynamic query builder in Repository layer using Laravel's Eloquent
- Implemented indexed database columns on frequently searched fields (citizen names, barangay, PhilHealth IDs)
- Created flexible API supporting multiple filters including Philippine address hierarchy (Barangay → City → Province → Region)
- Optimized eager loading to reduce N+1 queries on related models (citizens, specialties, wellness centers, barangays)

**Result:** Sub-second response times for complex queries across 10,000+ citizen records with 8+ simultaneous filters including location-based searches.

---

### Challenge 3: Data Integrity Across User Registration
**Problem:** Doctor registration required creating records in both `users` and `doctors` tables with specialty relationships, risking partial data creation on failures.

**Solution:** Wrapped entire registration process in database transactions using `DB::transaction()`. If any step fails (user creation, role assignment, doctor record creation), entire operation rolls back automatically.

**Code Pattern:**
```php
return DB::transaction(function () use ($request) {
    $user = User::create([...]);
    if ($role === 'DOCTOR') {
        Doctor::create(['user_id' => $user->id, ...]);
    }
    return $user;
});
```

**Result:** Zero orphaned records, guaranteed data consistency.

---

### Challenge 4: Unique Field Validation Across Philippine Government IDs
**Problem:** When updating citizen records, system needed to validate uniqueness of multiple Philippine government IDs (PhilHealth, TIN, SSS, Passport, PDD Number, National ID), contact numbers, etc., but exclude the current record from uniqueness check.

**Solution:** Created dedicated API endpoints (`/citizens/{id}/check-unique`) that accept the citizen ID and check uniqueness across all Philippine government identification fields while excluding the current citizen. Returns a JSON object indicating which fields are available for use.

**Result:** Real-time frontend validation preventing duplicate Philippine government ID entry with accurate feedback, ensuring data integrity across Minalin Dialysis Center's citizen database.

---

## 📊 System Capabilities

### Supported Operations
- ✅ Citizen registration with 30+ validated fields (including Philippine address hierarchy and government IDs)
- ✅ Multi-wellness center consultation scheduling and tracking
- ✅ Doctor-specialty assignment with PRC license verification
- ✅ Diagnostic and laboratory service management
- ✅ Government user account management with strict password policies
- ✅ Barangay-level filtering, searching, and reporting capabilities
- ✅ Vaccination tracking and certificate management (MDC CARES Card)
- ✅ Account activation/deactivation with audit trails for government accountability
- ✅ Token-based authentication with automatic expiration for LGU staff

### Performance Metrics
- Handles **10,000+ citizen records** with optimized queries
- API response time: **< 200ms** for simple queries, **< 500ms** for complex filtered searches
- Supports **50+ concurrent LGU healthcare workers** with token-based auth
- Zero data loss through transaction-based operations
- Serves multiple wellness centers and diagnostic facilities

---

## 🔐 Security Features (DPA 2012 Compliant)

1. **Authentication:** Laravel Sanctum with token expiration
2. **Authorization:** Policy-based with government role hierarchy (ROOT → ADMIN → DOCTOR → NURSE → ENCODER)
3. **Input Validation:** Custom Form Requests with 50+ validation rules
4. **SQL Injection Protection:** Eloquent ORM with parameterized queries
5. **Password Security:** Bcrypt hashing with confirmation requirements
6. **Account Security:** Failed login tracking and lockout mechanism
7. **Audit Logging:** Activity logs for sensitive operations (government transparency)
8. **Data Privacy Compliance:** Adherence to Philippine Data Privacy Act of 2012 (RA 10173)
9. **Secure Storage:** Protected storage for citizen biometrics, e-signatures, and vaccination certificates

---

## 📬 Contact

If you would like to discuss the architectural decisions, design patterns, or engineering challenges solved in this project, feel free to reach out.

* **GitHub:** [@ignotum-dev](https://github.com/ignotum-dev)

---

## 📝 Additional Notes

This case study represents actual production code architecture developed for Minalin Dialysis Center - Minalin Pampanga. All citizen data examples shown in API documentation are synthetic/seeded data for demonstration purposes only. No real citizen information is included in this repository.

**Geographic Coverage:**  
- **City:** Minalin Pampanga  
- **Province:** Pampanga  
- **Region:** Region III (Central Luzon)  
- **Barangays Served:** N/A  
- **Healthcare Facilities:** Multiple wellness centers and diagnostic facilities

**Regulatory Compliance:**  
- Philippine Data Privacy Act of 2012 (RA 10173)  
- Professional Regulation Commission (PRC) standards for healthcare professionals  
- PhilHealth integration and ID validation