# Ordering & Inventory Management Tool Implementation Plan

This document outlines the proposed architecture and step-by-step implementation plan for the new Ordering and Inventory Management tool based on the provided requirements.

## 1. System Overview & Tech Stack
- **Frontend:** React (for dynamic, stateful UI components like the order sheet, common items view, and inventory management).
- **Backend:** Node.js with Express.js to handle APIs.
- **Database:** PostgreSQL or SQLite to manage relational data (Orders, Inventory, Departments, Vendors).
- **PDF Generation:** `pdfkit` (Node.js) or a similar library to generate Requisition PDFs.
- **Web Scraping:** `puppeteer` or `cheerio` (Node.js) to scrape product info and prices from vendor links.

---

## 2. Database Schema Design

### `Departments` Table
Tracks departments and their General Ledger (GL) mappings for accounting purposes.
- `id` (PK)
- `name` (String)
- `gl_number` (String)

### `Vendors` Table
Stores vendor information to group requisition PDFs.
- `id` (PK)
- `name` (String)
- `base_url` (String)

### `OrderItems` Table
The primary table for the Order Sheet.
- `id` (PK)
- `item_name` (String)
- `quantity` (Integer)
- `department_id` (FK to Departments)
- `required_for_ticket` (Boolean)
- `incident_number` (String, e.g., `#INC-59418`)
- `product_link` (String, URL)
- `notes` (Text)
- `status` (String - Enum: 'pending', 'requisition generated', 'ordered')
- `price` (Decimal)
- `vendor_id` (FK to Vendors)

### `CommonItems` Table
Template items for easy filling/adding to orders.
- `id` (PK)
- `name` (String)
- `default_quantity` (Integer)
- `product_links` (JSON array of links to check different vendors for the best price)

### `Inventory` Table
Tracks stock levels for high-value items (e.g., Monitors).
- `id` (PK)
- `item_name` (String)
- `quantity_in_stock` (Integer)
- `category` (String)

---

## 3. Backend Implementation (APIs & Services)

### 3.1 Order Sheet APIs
- **`GET /api/orders`**: Fetch all active/pending order items.
- **`POST /api/orders`**: Add a new item to the order sheet.
- **`PUT /api/orders/bulk-status`**: Update the status of multiple items at once (e.g., from 'pending' to 'ordered').

### 3.2 Integrations & Services
- **Freshservice Integration Endpoint (`GET /api/freshservice/ticket/:id`)**:
  - Validates if a ticket (e.g., `#INC-59418`) exists using the Freshservice API.
  - Returns ticket metadata to link to the order.
- **Web Scraping Service (`POST /api/scrape`)**:
  - Accepts a `product_link`.
  - Uses Puppeteer to load the page, identify the vendor, and scrape the price and item details.
  - Returns the estimated price.
- **PDF Requisition Generator (`POST /api/requisitions/generate`)**:
  - Accepts a list of `order_item_ids` and a `vendor_id`.
  - Queries the DB for the items and joins the `Departments` table to map the appropriate `gl_number`.
  - Generates a PDF grouping the items.
  - Updates the status of the processed items to `'requisition generated'`.

### 3.3 Maintenance APIs
- **`GET /api/departments` & `POST /api/departments`**: Manage Departments and their GL number mappings.
- **`GET /api/inventory` & `POST /api/inventory/allocate`**: Fetch stock levels and allocate items (decrementing stock) to specific departments or incidents.

---

## 4. Frontend Implementation (React Components)

### 4.1 Order Sheet Table (`OrderSheet.jsx`)
- A data grid displaying current order requests.
- Form inputs for: Item Name, Qty, Department (Dropdown mapped to GL), Required for Ticket (Checkbox), Incident Number (Text input), Product Link, Notes.
- Logic: If "Required for Ticket" is checked, validate the Incident Number against the Freshservice API.

### 4.2 Common Items Module (`CommonItems.jsx`)
- A sidebar or modal displaying frequently ordered items.
- Logic: Given a common item, fetch prices from its associated vendor links using the Scraper API to find the best price, then populate the Order Sheet form with one click.

### 4.3 Requisition & Bulk Actions (`RequisitionGenerator.jsx`)
- A view to filter pending order items by Vendor.
- Select checkboxes next to items and click "Generate Requisition".
- This triggers the backend PDF service and updates the UI status of those items to "Requisition Generated".
- Provides a "Mark as Ordered" button for bulk updating items once the purchase is made.

### 4.4 Inventory Management Dashboard (`Inventory.jsx`)
- Dedicated view for high-value items (e.g., Monitors).
- Allows users to log when an item is taken from storage.
- Requires linking the allocation to a specific Incident Number or Department, which automatically deducts from `quantity_in_stock` and creates a log entry.

### 4.5 Table Maintenance (`TableMaintenance.jsx`)
- Admin view to add, update, or delete mappings between Departments and GL numbers to ensure accurate accounting on Requisition PDFs.

---

## 5. Execution Steps

1. **Setup & Configuration**: Initialize Node.js and React repositories. Configure the database connection.
2. **Database Migration**: Write and execute SQL scripts to create the tables defined in Section 2.
3. **Develop Core APIs**: Implement CRUD endpoints for Orders, Departments, and Inventory.
4. **Develop Integrations**: Implement the Freshservice ticket lookup and Puppeteer web scraper.
5. **Develop PDF Service**: Build the PDF generation logic mapping items to GL numbers.
6. **Frontend UI**: Build the React components (Order Sheet, Common Items, Inventory, Maintenance) and wire them to the APIs.
7. **Testing & QA**: Write unit tests for the endpoints and verify the UI workflows (status changes, PDF generation, stock allocation).
8. **Deployment**: Deploy backend, frontend, and database schema to the staging environment for review.
