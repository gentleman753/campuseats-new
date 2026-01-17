# Detailed Project Workflow: CampusEats

This document provides a detailed breakdown of the complete user flow for every feature in the CampusEats application, categorized by user role.

## 1. Shared User Flow

This flow is common to all users and serves as the entry point to the application.

### 1.1. User Registration (`/register`)

1.  **User Action:** A new user navigates to the registration page and fills out a form with their name, email, password, and role (student, manager, or admin).
2.  **Frontend Logic:**
    *   The React `Register` component captures the form data.
    *   On submission, a request is sent to the backend API (`/api/auth/register`).
3.  **API Communication:** `POST /api/auth/register` with user details in the request body.
4.  **Backend Processing:**
    *   The `authController` receives the request.
    *   It hashes the user's password using `bcryptjs`.
    *   A new `User` is created in the MongoDB database.
    *   A JSON Web Token (JWT) is generated and sent back to the client for immediate login.

### 1.2. User Login (`/login`)

1.  **User Action:** An existing user enters their email and password.
2.  **Frontend Logic:**
    *   The `Login` component sends the credentials to the backend (`/api/auth/login`).
3.  **API Communication:** `POST /api/auth/login` with email and password.
4.  **Backend Processing:**
    *   The backend authenticates the user by comparing the provided password with the hashed password in the database.
    *   If successful, a new JWT is generated and sent to the client.
    *   The user is then redirected to their respective dashboard based on their role.

## 2. Student User Flow

This is the primary flow for students using the platform to order food.

### 2.1. Viewing Canteens (`/`)

1.  **User Action:** After logging in, the student is directed to the home page.
2.  **Frontend Logic:** The `Home` component fetches a list of all available canteens from the backend.
3.  **API Communication:** `GET /api/student/canteens`.
4.  **Backend Processing:** The `studentController` retrieves all canteens from the database and sends them to the client.

### 2.2. Browsing a Canteen's Menu (`/canteen/:id`)

1.  **User Action:** The student clicks on a canteen to view its menu.
2.  **Frontend Logic:**
    *   The `CanteenMenu` component fetches the menu for the selected canteen.
    *   Menu items are displayed in a user-friendly list or grid.
3.  **API Communication:** `GET /api/student/canteens/:id/menu`.
4.  **Backend Processing:** The backend retrieves all `MenuItems` associated with the specified canteen ID.

### 2.2.1. Searching & Filtering the Menu

1. **User Action:** On a canteen's menu page, the user types a search query or applies filters (dietary type, price range, availability, or sort order).
2. **Frontend Logic:**
    - The `CanteenMenu` component exposes a search input, filter controls (Veg/Non-Veg/Egg), a price range selector, availability toggle, and sort options (price, popularity, newest).
    - On change, the component debounces input and requests filtered results from the backend using query parameters.
3. **API Communication:** `GET /api/student/canteens/:id/menu?search=<q>&type=<veg|non-veg|egg>&minPrice=<n>&maxPrice=<n>&available=<true|false>&sort=<price|newest|popularity>&page=<n>&limit=<n>`
4. **Backend Processing:**
    - The `studentController` parses query parameters and builds a MongoDB query:
      - `search` uses a case-insensitive regex against the `name` and optionally `description` fields.
      - `type` filters the `type` field (enum: `veg`, `non-veg`, `egg`).
      - `minPrice` / `maxPrice` apply numeric bounds to `price`.
      - `available` filters `isAvailable` when provided.
      - `sort` maps to appropriate sort options.
    - The controller supports pagination (`page`, `limit`) and returns the filtered, sorted menu items along with paging metadata.
5. **Frontend Display:** The UI displays the returned items and indicates active filters; clearing filters resets to the full menu.

This enables responsive searching and filtering for students to quickly find items that match dietary preferences, budget, and availability.

### 2.3. Managing the Cart (`/cart`)

1.  **User Action:** The student adds or removes items from their cart.
2.  **Frontend Logic:**
    *   The `cartSlice` in Redux manages the state of the shopping cart.
    *   Actions like `addToCart` and `removeFromCart` update the state.
    *   The `Cart` component displays the items in the cart and the total price.

### 2.4. Placing an Order

1.  **User Action:** The student selects a payment method (**Razorpay** or **Cash**) and clicks "Place Order".
2.  **Frontend Logic:**
    *   **If Cash:** The frontend sends order details directly to the backend.
    *   **If Razorpay:**
        1.  Frontend calls `/api/payment/create-order` to initialize a transaction.
        2.  Razorpay Checkout Modal opens for the user to pay.
        3.  On success, frontend calls `/api/payment/verify-payment` with the signature.
        4.  If verified, frontend calls `/api/student/orders` to finalize the order.
3.  **API Communication:**
    *   `POST /api/payment/create-order` (Razorpay Init)
    *   `POST /api/payment/verify-payment` (Razorpay Verify)
    *   `POST /api/student/orders` (Final Order Creation)
4.  **Backend Processing:**
    *   **Payment Controller:** Handles interaction with Razorpay API and signature verification.
    *   **Student Controller:** Creates the `Order` in MongoDB.
        *   If paid via Razorpay, `paymentStatus` is set to `completed`.
        *   If Cash, `paymentStatus` is `pending` (until paid at counter) or `completed` (depending on canteen policy).

### 2.5. Viewing Order History and Status (`/orders`, `/orders/:id`)

1.  **User Action:** The student navigates to their order history page or views a specific order's status.
2.  **Frontend Logic:**
    *   The `OrderHistory` component fetches all of the user's past orders.
    *   The `OrderStatus` component fetches the real-time status of a specific order.
3.  **API Communication:** `GET /api/student/orders` and `GET /api/student/orders/:id`.
4.  **Backend Processing:** The backend retrieves the relevant order(s) for the authenticated user.

## 3. Manager User Flow

This flow is for canteen managers to manage their operations.

### 3.1. Viewing the Dashboard (`/manager/dashboard`)

1.  **User Action:** The manager logs in and is taken to their dashboard.
2.  **Frontend Logic:** The `Dashboard` component fetches an overview of incoming orders.
3.  **API Communication:** `GET /api/manager/orders`.
4.  **Backend Processing:** The `managerController` retrieves all orders for the manager's canteen.

### 3.2. Managing the Menu (`/manager/menu`)

1.  **User Action:** The manager adds, updates, or deletes menu items.
2.  **Frontend Logic:** The `MenuManagement` component provides a form to manage menu items.
3.  **API Communication:**
    *   `POST /api/manager/menu` (to add an item)
    *   `PUT /api/manager/menu/:id` (to update an item)
    *   `DELETE /api/manager/menu/:id` (to delete an item)
4.  **Backend Processing:** The backend performs the corresponding CRUD operations on the `MenuItems` collection.

### 3.3. Updating Canteen Settings (`/manager/settings`)

1.  **User Action:** The manager updates their canteen's information (e.g., name, opening hours).
2.  **Frontend Logic:** The `CanteenSettings` component provides a form for updating canteen details.
3.  **API Communication:** `PUT /api/manager/canteen`.
4.  **Backend Processing:** The `managerController` updates the `Canteen` document in the database.

## 4. Admin User Flow

This flow is for administrators to oversee the entire platform.

### 4.1. Admin Panel (`/admin`)

1.  **User Action:** The admin logs in and accesses the admin panel.
2.  **Frontend Logic:** The `AdminPanel` component provides an interface for managing canteens and users.
3.  **API Communication:**
    *   `GET /api/admin/users`, `DELETE /api/admin/users/:id`
    *   `GET /api/admin/canteens`, `POST /api/admin/canteens`, `DELETE /api/admin/canteens/:id`
4.  **Backend Processing:** The `adminController` handles the logic for managing users and canteens, performing the necessary CRUD operations.
