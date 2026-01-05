# EMS Portal - Project Overview & Roadmap

## 1. Project Snapshot
**Application:** Employee Management System (EMS)
**Goal:** A "Zero Trust", strictly role-based portal for managing HR operations.
**Current Version:** 1.0 (MVP)

### Tech Stack
-   **Frontend:** React 18 (Vite) + TypeScript
-   **Styling:** Tailwind CSS + Shadcn/UI (Radix primitives)
-   **Backend:** Firebase (Firestore for DB, Firebase Auth for users)
-   **Routing:** React Router v6
-   **Icons:** Lucide React

## 2. Core Architecture
The system relies on a **Strict RBAC (Role-Based Access Control)** model.
-   **Authentication:** Managed via `AuthContext`. It syncs Firebase Auth User with a Firestore `profiles` document.
-   **Authorization:**
    -   **Routes:** Protected by `<ProtectedRoute>` which checks arrays of `allowedRoles`.
    -   **UI Elements:** Components conditionally render based on `role === 'admin' | 'hr' | 'employee'`.
    -   **Data:** (Future: Security Rules) currently filtered strictly on the client side.

### Key Modules Implemented
| Module | Admin | HR | Employee |
| :--- | :--- | :--- | :--- |
| **Dashboard** | System Stats | Leave Queues | Personal Stats |
| **Employees** | Manage (Add/Edit) | View/Edit | Read Only (Self) |
| **Leave** | *No Access* | Approve/Reject | Request/View Own |
| **Payroll** | *No Access* | Generate/View | View/Download Own |
| **Settings** | Full Access | *No Access* | *No Access* |

## 3. Future Feature Ideas (Roadmap)

Here are high-impact features you can add next:

### Phase 2: Operational Depth
-   [ ] **Attendance System:**
    -   Add "Clock In / Clock Out" button to Employee Dashboard.
    -   Geo-fencing (using browser geolocation) to ensure they are at the office/site.
    -   Timesheet logs for HR.
-   [ ] **Document Vault (Firebase Storage):**
    -   Allow Employees to upload ID proofs/Certificates.
    -   Allow HR to upload Employment Contracts/Policy PDFs.
    -   *Tech Needed:* Firebase Storage.

### Phase 3: Lifecycle Management
-   [ ] **Recruitment (ATS - Light):**
    -   Public "Careers" page listing open roles.
    -   "Job Applications" collection for HR to review.
-   [ ] **Performance Reviews:**
    -   Quarterly goals setting.
    -   Self-review and Manager-review forms.

### Phase 4: Engagement & Communication
-   [ ] **Announcements/News Feed:**
    -   Admin posts company-wide updates.
    -   Displayed on everyone's dashboard.
-   [ ] **Company Calendar:**
    -   Visual calendar showing Holidays and "Who's on Leave" (for HR/Admin).

### Phase 5: Technical Hardening
-   [ ] **Firestore Security Rules:** Write `.rules` file to enforcing the RBAC at database level (critical for production).
-   [ ] **Cloud Functions:** Send email notifications on Leave Request (e.g., SendGrid or Firebase Mail Extension).
