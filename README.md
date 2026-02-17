# ManageIQ Portal (Dashboard-First UI)

A lightweight front-end portal built with **HTML, TailwindCSS, and vanilla JavaScript** that connects directly to a ManageIQ appliance via its REST API.  
This portal provides a dashboard-first experience with sections for **Dashboard, Request Status, Your Services, Marketplace, and Inventory**.

---

## 🚀 Features
- **Login Page**: Authenticate against ManageIQ (`/api/auth`) with username & password.
- **Dashboard**: Shows counts of active, expiring, and retired services.
- **Request Status**: Lists service requests with ID, order ID, status, and approval state.
- **Your Services**: Displays services owned by the logged-in user.
- **Marketplace**: Fetches service catalogs and templates from ManageIQ.  
  - Clicking **Request** fetches the attached service dialog and renders it dynamically.  
  - User fills in dialog inputs and submits the request back to ManageIQ.
- **Inventory**: Lists VM instances (`/api/vms`) with name and power state.

---

## 🔗 Frontend ↔ Backend Mapping

| Portal Section   | ManageIQ API Endpoint |
|------------------|------------------------|
| Login            | `POST /api/auth` |
| Dashboard        | `GET /api/services` |
| Request Status   | `GET /api/service_requests` |
| Your Services    | `GET /api/services` |
| Marketplace      | `GET /api/service_catalogs` → `GET /api/service_templates` |
| Dialog Form      | `GET /api/service_templates/<id>?attributes=dialog` |
| Submit Request   | `POST /api/service_requests` |
| Inventory        | `GET /api/vms` |

---

## ⚙️ Configuration

- **Server URL**: Currently set to `http://10.10.75.20`.  
  Update this in `index.html` if your ManageIQ server runs elsewhere.

- **Authentication**:  
  - Login form posts to `/api/auth`.  
  - Returned `auth_token` is stored in `localStorage`.  
  - All subsequent API calls include `X-Auth-Token` in headers.

---

## 🛠 Setup

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/manageiq-portal.git
   cd manageiq-portal