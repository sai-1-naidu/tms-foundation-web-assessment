# tms-foundation-web-assessment
Web Development Technical Assessment – TMS Foundation

---

## WEB DEVELOPMENT TECHNICAL ASSESSMENT

**Candidate:** Tungala Lakshmi Venkata Sai  
**Organization:** TMS Foundation  

---

## TASK 1: STRATEGIC ANALYSIS & AUDIT

### a) & c) Benefits of Decoupled Architecture (React + Django)

A decoupled architecture separates the presentation layer (frontend) from the business logic and data layer (backend). In this setup, React is used for building the user interface, while Django REST Framework handles data processing, authentication, and database operations.

For TMS Foundation, this approach is more effective than a traditional monolithic setup for the following reasons:

**Scalability for Social Impact:**  
The backend acts as a centralized API layer. This allows the same data to be reused across multiple platforms such as the website, future mobile applications, or internal dashboards without rewriting backend logic.

**Improved Performance:**  
React updates only the required components on the page using its Virtual DOM. This results in faster interactions and smoother navigation, especially for users on mobile or low-bandwidth connections.

**Clear Separation of Responsibilities:**  
Frontend developers can focus on UI/UX improvements, while backend developers handle security, database integrity, and API performance independently.

---

### b) UI/UX Audit – 3 Major Frontend Flaws

Based on an audit of the current development site (**dev.bharatyuva.org**), the following issues were identified:

**1. Mobile Navigation Overlap**  
On smaller mobile screens, navigation menu items overlap or become hidden, making it difficult to access important pages.

**2. Low Visual Hierarchy for Call-to-Action Buttons**  
Important buttons like “Donate” or “Register” do not stand out clearly due to low contrast and limited visual emphasis.

**3. Lack of Feedback During Loading States**  
There are no visible loading indicators during data fetching, which can make the site feel unresponsive.

---

## TASK 2: TECHNICAL PROFICIENCY

### a) API Integration – Handling CORS Issues

In a React and Django setup, the frontend and backend run on different ports or domains. Due to the browser’s Same-Origin Policy, such requests are blocked by default.

CORS is configured in Django to allow only trusted frontend origins:

```python
# settings.py

INSTALLED_APPS = [
    ...
    'corsheaders',
    ...
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
    ...
]

CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
]
```

### c) Database Management – Handling Migration Conflicts

Migration conflicts usually occur in a collaborative environment when multiple developers make changes to database models at the same time and create separate migration files.

When Django detects conflicting migrations, it raises an error indicating that there are multiple migration branches.

**Resolution Process:**
1. Django identifies the conflicting migrations during the migration process.
2. A merge migration is created using the following command:
   ```bash
   python manage.py makemigrations --merge
   python manage.py migrate ```

This process ensures database consistency and supports smooth collaboration in a team environment.
   
