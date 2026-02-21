# 🎓 Alumni Management System
> Built on **Zoho Creator** | Version 1.0 | Generated: 21-Feb-2026

---

## 📌 Overview

The **Alumni Management System** is a Zoho Creator application designed to manage alumni records, events, merchandise, job postings, and orders — all from a single, unified platform. It features AI-powered invoice scanning, automated order workflows, email notifications, and rich dashboards.

---

## 🧩 Modules

### 1. 👤 Alumni
Track and manage alumni profiles including contact details, academic background, and career information.

**Fields:**
- Alumni ID, Name (First/Last), Email, Phone Number
- Degree (Engineering, Psychology, Computer Science, Biology, Business Administration, Other)
- Graduation Year, Address (with GPS coordinates), Location
- Job Title (Researcher, Data Scientist, Software Engineer, Consultant)
- Current Employer

---

### 2. 📅 Events
Create and manage alumni events with location tracking and attendee counts.

**Fields:**
- Event Name, Event Date, Location (full address with map support), Description, Attendees

---

### 3. 🛍️ Merchandise
Manage alumni merchandise catalog with images, pricing, and inventory.

**Fields:**
- Item Name *(required)*, Item Image *(required)*, Size *(required)*
- Stock Quantity *(required)*, Price per Unit *(required)*, Description *(required)*

---

### 4. 📦 Order Form
Place and track merchandise orders linked to alumni profiles.

**Fields:**
- Alumni ID (linked), Name, Delivery Address, Email, Phone
- Order No, Order Date, Order Items (grid: Item Name, Quantity, Price per Unit, Total Price)
- Total Payable, Order Status (Order placed → Processing → Shipped → Fulfillment / Cancelled)

---

### 5. 💼 Post Job
Allow alumni to post job openings for the community.

**Fields:**
- Company Name *(required)*, Company Logo, Job Title *(required)*
- Employment Type (Full-time / Part-time / Internship) *(required)*
- Work Mode (Remote / Hybrid / Office) *(required)*, Work Location
- Brief Description *(required)*, Job Posted Date, Application Deadline
- Status (Review Pending / Active / Inactive)
- Apply via LinkedIn/Website or Email
- Posted by: Alumni ID (linked), Alumni Email, Alumni Name

---

### 6. 🤖 Invoices AI Models
Upload invoice images and auto-extract data using OCR AI models.

**Fields:**
- Image (upload), Balance Due, Company Name, Invoice Date, Project Name
- All fields auto-populated via `Invoices_AI_Model` OCR

---

## 📊 Reports & Views

| Report | Type | Description |
|--------|------|-------------|
| All Alumni | List | Full alumni directory with conditional color formatting by job title |
| Degrees | Kanban | Alumni grouped by degree |
| Addresses | Map | Alumni plotted on map (10,000 mile radius) |
| All Events | List | Full events list |
| Events Calendar | Calendar | Monthly calendar view of events |
| Event Location | Map | Events plotted on map (100 mile radius) |
| All Post Jobs | List | All job postings |
| All Merchandises | List | Merchandise catalog |
| All Orders | List | Orders with "Push to Processing" and "Push to Shipped" action buttons |
| Order by Processing Status | Kanban | Orders grouped by status with color coding |
| All Invoices-AI Models | List | AI-scanned invoices |

### 🎨 Conditional Formatting (Alumni Report)
| Job Title | Color |
|-----------|-------|
| Consultant | White text on Purple `#765f89` |
| Data Scientist | Black text on Green `#1bbc9b` |
| Researcher | White text on Red `#e84c3d` |
| Software Engineer | White text on Blue `#3598db` |

---

## ⚙️ Workflows & Automations

### Form Workflows (Order Form)
| Workflow | Trigger | Action |
|----------|---------|--------|
| Auto populate and disable fields | On load | Sets today's date, hides/disables status & price fields |
| Auto populate alumni details | On Alumni ID input | Fills Name, Email, Phone from Alumni record |
| Fetch price | On Item Name selection in grid | Fetches unit price from Merchandise |
| Calculate total payable | On Quantity input | Calculates row total and overall total |
| Subtract on row delete | On grid row delete | Deducts deleted row's total from Total Payable |
| Successful submission | On success | Sends confirmation email with PDF attachment |

### Form Workflows (Post Job)
| Workflow | Trigger | Action |
|----------|---------|--------|
| Auto populate and disable field | On load | Sets today as Job Posted Date, disables it |
| Auto populate alumni details | On Alumni ID input | Fills Alumni Name and Email, disables those fields |

### Scheduled Workflow
| Schedule | Timing | Action |
|----------|--------|--------|
| Job nearing deadline | 2 days before Application Deadline | Sends reminder email to posting alumni |

### Functions (Order Report)
| Function | Action |
|----------|--------|
| Button for processing | Updates Order Status → "Processing" |
| Push to shipped | Updates Order Status → "Shipped" |

---

## 📧 Email Notifications

### Order Confirmation (on submit)
- **To:** `sandhyadayanithi@gmail.com`
- **Subject:** Successful submission
- **Content:** Personalized with Alumni Name, Order ID, Total Amount, Order Date
- **Attachment:** Order as PDF

### Job Deadline Reminder (scheduled)
- **To:** Alumni Email (job poster)
- **Subject:** Review now | The job you posted is nearing deadline
- **Content:** Job Title, Company Name, Posted Date reminder

---

## 📱 Dashboards

### Dashboard (DashBoard)
- Search alumni by name
- Stat panels: Total Researchers, Data Scientists, Software Engineers, Consultants
- Bar chart: Distribution by Degree
- Embedded Alumni Report table

### Dashboard1
- Alumni count banner
- Search by Job Title (popup results)
- Donut chart: Graduate Degree distribution
- Board: Events by Country (top 3)
- Board: Order Status distribution
- Quick "Open Event" button

---

## 🔐 Roles & Permissions

| Profile | Type | Permissions |
|---------|------|-------------|
| Read | User | Chat, Predefined, API, PII, ePHI |
| Write | User | Chat, Predefined, API, PII, ePHI |
| Administrator | User | Full access |
| Customer | Customer Portal | Add & View only |
| Developer | Developer | API + data access (no Chat) |

**Role:** `CEO` — access to all users' data

---

## 🛠️ Technical Notes

- **Date Format:** `dd-MMM-yyyy`
- **Time Zone:** `Asia/Calcutta` (IST)
- **Time Format:** 24-hour
- **Currency:** INR (Indian format with comma separators)
- **Theme:** Theme 2, Lato font, Color option 13
- **AI Model Used:** `Invoices_AI_Model` (OCR for invoice extraction)
- **Personal Data Fields:** Address, Name, Email, Phone (Order Form, Post Job)
- **Map Radius:** Alumni — 10,000 Miles | Events — 100 Miles

---

## 👩‍💻 Author

**sandhya2410792_ssn** | Generated on 21-Feb-2026
