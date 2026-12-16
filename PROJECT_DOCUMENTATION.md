# GoFood - Online Food Ordering Web Application

**Project Documentation**

**Academic Year:** 2025-26  
**Technology Stack:** MERN - MongoDB, Express.js, React.js, and Node.js

---

## Certificate

This is to certify that the project titled **“GoFood - Online Food Ordering Web Application”** is a bona fide project work completed by the following student/students under my guidance and supervision.

| Details | Information |
|---|---|
| Submitted by | [Student Name] |
| University Seat Number | [Seat Number] |
| Guide Name | [Guide Name] |
| Designation | [Designation] |
| Department | [Department] |
| Institution Name | [Institution Name] |
| Institution Address | [Institution Address] |

Guide Signature: ____________________

Date: ____________________

---

## Declaration

We declare that this project report, including all analysis, implementation details, and supporting content, is our original work and has not been submitted to any other institution for an academic award. Any external ideas or references are acknowledged in the References section.

Student Signature: ____________________

Name: [Student Name]

University Seat Number: [Seat Number]

Date: ____________________

---

## Acknowledgement

We express our sincere gratitude to [Guide Name], [Designation], for guidance and support throughout the development of this project. We also thank [Institution Name], the Department of [Department], faculty members, laboratory staff, and classmates for providing the resources and encouragement required to complete this application.

We acknowledge the open-source communities behind React, Node.js, Express.js, MongoDB, Mongoose, Bootstrap, Material UI, and other technologies used in this project.

---

## Abstract

GoFood is a full-stack online food ordering web application developed using the MERN stack. It allows users to register, sign in, browse Indian dishes, search and filter menu items, maintain a list of favorite dishes, select quantities and portions, manage a shopping cart, enter a delivery address, choose a payment method, place an order, view order history, cancel eligible orders, and reorder previous purchases.

The React.js frontend provides a responsive and component-based interface. React Router manages application navigation, while React Context API and `useReducer` manage cart state. Browser localStorage retains the cart, authentication token, favorites, and delivery address between page reloads. Bootstrap and Material UI provide responsive layouts and interface controls.

The Express.js and Node.js backend exposes REST APIs for authentication, catalog retrieval, address lookup, order placement, order history, and cancellation. MongoDB stores user, catalog, category, and order records. Mongoose provides data modeling and database operations. bcryptjs hashes passwords, and JSON Web Tokens protect authenticated endpoints.

The checkout module demonstrates COD, UPI, and card payment flows. These payment methods are simulated within the application and are not processed through a real payment gateway. The system estimates delivery at 35-45 minutes, does not implement live delivery tracking, and is suitable as an academic full-stack project or a foundation for a production application.

---

## Table of Contents

1. Introduction
2. Problem Statement
3. Existing System and Proposed System
4. Objectives
5. Scope
6. Functional and Non-Functional Requirements
7. Software and Hardware Requirements
8. System Architecture
9. Application Modules
10. Database Design
11. REST API Documentation
12. Authentication and Security
13. User Interface and Workflow
14. Testing
15. Deployment
16. Limitations
17. Future Enhancements
18. Conclusion
19. References

---

## 1. Introduction

Traditional food ordering can involve disconnected telephone calls, manual menus, limited payment choices, and no centralized order history. Customers may find it difficult to determine availability, compare dish portions and prices, retain a cart, or track the status of an order.

GoFood centralizes these activities in a web application. The application separates the presentation layer, application logic, and database. The frontend sends HTTP requests to the backend, while the backend validates input, authenticates users, performs MongoDB operations, and returns JSON responses.

The project demonstrates practical MERN development concepts including reusable React components, routing, state management, REST API design, middleware, password hashing, JWT authentication, document modeling, CRUD operations, browser storage, validation, and responsive interfaces.

---

## 2. Problem Statement

Users need a convenient and consistent platform that supports:

- Account creation and secure sign-in.
- Browsing menu items and categories.
- Searching for dishes.
- Filtering vegetarian and favorite items.
- Selecting quantity and portion size.
- Maintaining cart state across page reloads.
- Entering or retrieving a delivery address.
- Choosing and validating a payment method.
- Placing and confirming orders.
- Reviewing order history.
- Reordering previous purchases.
- Cancelling confirmed orders.

The proposed system addresses these requirements by providing a centralized MERN application that separates client, server, and database responsibilities.

---

## 3. Existing System and Proposed System

### 3.1 Existing System

Traditional or semi-digital food ordering systems may use telephone calls, printed menus, static webpages, or isolated restaurant applications. Common disadvantages include:

- Limited real-time menu presentation.
- Manual order recording.
- Inconsistent payment processes.
- No centralized order history.
- Difficulty updating cart items.
- Limited address management.
- Restricted search and filtering.
- Lack of JWT-based API authorization.

### 3.2 Proposed System

GoFood provides a responsive browser interface and REST APIs backed by MongoDB. It offers persistent cart state, authentication, address lookup, dynamic catalog data, checkout validation, order storage, order history, reorder, and cancellation features.

---

## 4. Objectives

The objectives of the project are:

1. Develop a responsive MERN-stack food ordering application.
2. Implement registration and login using password hashing and JWT.
3. Retrieve catalog items and categories from MongoDB.
4. Provide search, vegetarian filtering, and favorites filtering.
5. Support quantity and portion selection with dynamic pricing.
6. Implement persistent cart management using Context API and localStorage.
7. Support manual and automatic delivery-address entry.
8. Provide COD, UPI, and card checkout interfaces.
9. Validate payment and address information.
10. Persist orders under the authenticated user's email address.
11. Display order status and estimated delivery time.
12. Support reorder and cancellation workflows.
13. Protect order APIs with authentication middleware.
14. Test major user workflows and API behavior.

---

## 5. Scope

### 5.1 In-Scope Features

- User registration and login.
- Profile address storage.
- Browser geolocation and reverse geocoding.
- Manual address entry.
- Six catalog categories.
- Twenty-six menu items.
- Search and vegetarian filters.
- Favorites management.
- Quantity and portion selection.
- Add, update, remove, and clear cart operations.
- Persistent cart state.
- COD, UPI, and card checkout demonstrations.
- Complete delivery-address validation.
- Order confirmation and 35-45 minute delivery estimate.
- Protected order-history retrieval.
- Reordering cart items.
- Order cancellation.
- Responsive desktop and mobile layouts.

### 5.2 Out-of-Scope Features

- Real money transfer or payment-gateway verification.
- Live GPS delivery tracking.
- Delivery-partner assignment.
- Restaurant administrator panel.
- Customer reviews or ratings.
- Coupons and discounts.
- Push or SMS notifications.
- Automated production monitoring.

---

## 6. Functional and Non-Functional Requirements

### 6.1 Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall allow a user to register with name, email, password, and address. |
| FR-02 | The system shall validate email format and minimum password length. |
| FR-03 | The system shall hash passwords before storing them. |
| FR-04 | The system shall authenticate registered users and issue a JWT. |
| FR-05 | The system shall display catalog items grouped by category. |
| FR-06 | The system shall search menu items by name or category. |
| FR-07 | The system shall allow vegetarian filtering and favorites filtering. |
| FR-08 | The system shall allow quantity and portion selection. |
| FR-09 | The system shall update cart totals and item counts. |
| FR-10 | The system shall retain cart items after page reload. |
| FR-11 | The system shall support manual and coordinate-based address retrieval. |
| FR-12 | The system shall validate checkout address and payment details. |
| FR-13 | The system shall persist orders in MongoDB. |
| FR-14 | The system shall allow authenticated users to retrieve only their own order history. |
| FR-15 | The system shall allow users to reorder cart items from a previous order. |
| FR-16 | The system shall allow a confirmed order to be cancelled. |

### 6.2 Non-Functional Requirements

- **Usability:** The interface must be understandable and usable on desktop and mobile screens.
- **Performance:** Catalog and order requests should return without unnecessary delays.
- **Security:** Passwords must be hashed and protected APIs must require valid JWT values.
- **Reliability:** Invalid input must produce controlled validation responses.
- **Maintainability:** Frontend components and backend routes should be modular.
- **Portability:** The application should run on systems with Node.js and MongoDB access.
- **Availability:** The frontend and backend should remain available during normal development operation.

---

## 7. Software and Hardware Requirements

### 7.1 Frontend Technologies

| Technology | Purpose |
|---|---|
| React 18 | Component-based UI development |
| React Router 6 | Client-side navigation |
| Bootstrap 5 | Responsive layout and controls |
| bootstrap-dark-5 | Dark Bootstrap theme |
| Material UI 4 | UI components and badges |
| Material UI Icons | Delete, cart, and navigation icons |
| JavaScript ES6 | Application logic |
| Browser localStorage | Persistent cart, favorites, token, and address data |

### 7.2 Backend Technologies

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | REST API framework and routing |
| MongoDB | NoSQL document database |
| Mongoose | MongoDB schemas and operations |
| bcryptjs | Password hashing |
| JSON Web Token | Authenticated sessions |
| express-validator | Request validation |
| dotenv | Environment configuration |
| Axios | HTTP requests for geocoding services |
| CORS | Controlled frontend-backend communication |

### 7.3 Development and Testing Tools

| Tool | Purpose |
|---|---|
| Visual Studio Code | Source-code editing |
| npm | Dependency management |
| Git | Source control |
| GitHub | Repository hosting |
| MongoDB Atlas | Cloud database |
| Chrome or Chromium | Manual and browser testing |
| Postman or curl | API testing |
| React Scripts | Frontend development server and build |

### 7.4 Minimum Hardware

- 8 GB RAM or more.
- Dual-core processor or better.
- 1 GB free disk space for dependencies and build output.
- Internet connection for packages and MongoDB Atlas.
- Modern browser with JavaScript enabled.

---

## 8. System Architecture

GoFood follows a three-tier architecture.

### 8.1 Presentation Tier

- React components.
- Browser routes.
- Cart Context and reducer.
- localStorage.
- Responsive forms and notifications.

### 8.2 Application Tier

- Express routing.
- Authentication middleware.
- Password validation and hashing.
- JWT verification.
- Reverse-geocoding integration.
- Order processing.

### 8.3 Database Tier

- MongoDB collections.
- Mongoose schemas.
- User, category, catalog, and order documents.

### 8.4 Request Flow

```text
Browser
  -> React component
  -> HTTP/JSON request
  -> Express route
  -> Validation or JWT middleware
  -> Mongoose operation
  -> MongoDB
  -> JSON response
  -> React state update
```

For protected requests, the frontend sends:

```text
auth-token: <JWT>
```

The backend verifies the token and extracts the authenticated user ID.

---

## 9. Application Modules

### 9.1 Authentication Module

The authentication module supports account creation and login.

- **Registration:** Accepts name, email, address, and password.
- **Validation:** Verifies email format and minimum name/password lengths.
- **Password Security:** Uses bcryptjs with generated salts.
- **Login:** Compares the supplied password with the stored hash.
- **Authorization:** Generates a JWT containing the user ID.
- **Logout:** Removes the token and user email from browser storage.

### 9.2 Address Module

The address module supports both automatic and manual address entry.

- Browser geolocation retrieves latitude and longitude.
- The frontend sends coordinates to the backend.
- OpenStreetMap Nominatim performs primary reverse geocoding.
- Axios and BigDataCloud provide fallback lookup options.
- Coordinates are returned if no text address is available.
- Users can enter or edit addresses manually.
- The complete address is validated before checkout.

### 9.3 Catalog Module

The catalog module retrieves menu data from the backend.

- Six categories organize the catalog.
- Twenty-six dishes are available.
- Each dish includes a name, image, category, and portion options.
- Different portions may have different prices.
- Search filters items by user-entered text.
- Vegetarian and favorites filters reduce the visible catalog.

### 9.4 Favorites Module

Favorites are stored in browser localStorage.

- A heart control adds or removes a favorite dish.
- The favorites filter shows only saved dishes.
- Toast notifications confirm add/remove operations.
- Favorites remain available after refresh.

### 9.5 Cart Module

Cart operations are implemented with React Context API and `useReducer`.

- **ADD:** Adds a dish to the cart.
- **UPDATE:** Updates quantity for an existing item.
- **REMOVE:** Removes an item by index.
- **DROP:** Clears all cart items.
- The cart state is serialized to localStorage.
- The navbar displays the current item count.

### 9.6 Checkout Module

The checkout module collects address and payment information.

- COD requires address confirmation.
- UPI requires a valid UPI ID format.
- Card checkout validates card number, name, expiry, and CVV.
- The order-placement action displays a loading state.
- Successful placement opens order confirmation.
- Confirmation includes payment method and estimated delivery.

### 9.7 Order Module

Each order stores the authenticated user's email, delivery details, payment method, cart items, order date, delivery estimate, and status.

- Order history retrieves all batches for the logged-in user.
- Reorder adds historical items to the current cart.
- Cancellation changes the order metadata status to Cancelled.
- Cancelled orders are shown with a cancelled status.

---

## 10. Database Design

### 10.1 User Collection

Model name: `User`  
MongoDB collection: `user`

| Field | Type | Required | Description |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Unique user identifier |
| `name` | String | Yes | User name |
| `email` | String | Yes | Unique email address |
| `password` | String | Yes | bcrypt password hash |
| `location` | String | Yes | Registered delivery address |
| `date` | Date | No | Account creation date |

### 10.2 Order Collection

Model name: `Order`  
MongoDB collection: `order`

| Field | Type | Required | Description |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Unique order identifier |
| `email` | String | Yes | Associated user email |
| `order_data` | Array | Yes | Nested order batches |

An order batch contains metadata and cart items:

| Entry | Description |
|---|---|
| `Order_date` | Unique ISO order timestamp |
| `Payment_method` | COD, UPI, or card |
| `Estimated_delivery` | Expected delivery range |
| `Delivery_address` | Selected delivery address |
| `Order_status` | Confirmed or Cancelled |
| `id` | Catalog item identifier |
| `name` | Dish name |
| `qty` | Quantity |
| `size` | Portion or package |
| `price` | Item total |
| `img` | Item image |

### 10.3 Food Item Collection

Collection: `food_items`

| Field | Description |
|---|---|
| `_id` | Unique item identifier |
| `name` | Dish name |
| `CategoryName` | Associated category |
| `img` | Image URL |
| `options` | Available sizes and prices |

### 10.4 Category Collection

Collection: `Categories`

| Field | Description |
|---|---|
| `_id` | Category identifier |
| `CategoryName` | Category name |

### 10.5 Entity Relationships

- One user can have multiple orders.
- One category can contain multiple food items.
- One order batch can contain multiple food items.
- Food items are embedded in order batches instead of stored in a separate order-item collection.
- Orders are associated with users through the user's email address.

---

## 11. REST API Documentation

All endpoints use the `/api/auth` router.

| Method | Endpoint | Authentication | Purpose |
|---|---|---:|---|
| POST | `/api/auth/createuser` | No | Register a user |
| POST | `/api/auth/login` | No | Authenticate a user |
| POST | `/api/auth/getuser` | Yes | Retrieve authenticated user details |
| POST | `/api/auth/getlocation` | No | Reverse-geocode coordinates |
| POST | `/api/auth/foodData` | No | Retrieve catalog and categories |
| POST | `/api/auth/orderData` | Yes | Place an order |
| POST | `/api/auth/myOrderData` | Yes | Retrieve order history |
| POST | `/api/auth/cancelOrder` | Yes | Cancel an order |

### Protected Request Header

```text
auth-token: <JWT>
Content-Type: application/json
```

### 11.1 Registration Request

```json
{
  "name": "Tarun Test",
  "email": "tarun@example.com",
  "password": "SecurePass123!",
  "location": "MG Road, Bengaluru, Karnataka 560001"
}
```

### 11.2 Login Request

```json
{
  "email": "tarun@example.com",
  "password": "SecurePass123!"
}
```

### 11.3 Order Request

```json
{
  "order_date": "2026-12-15T16:13:36.051Z",
  "payment_method": "COD",
  "estimated_delivery": "35-45 minutes",
  "delivery_address": "18 Residency Road, Bengaluru, Karnataka 560025",
  "order_data": [
    {
      "id": "food-item-id",
      "name": "Hyderabadi Chicken Biryani",
      "qty": 2,
      "size": "Full",
      "price": 760,
      "img": "image-url"
    }
  ]
}
```

---

## 12. Authentication and Security

### Password Security

- The bcryptjs package generates a 10-round salt.
- Passwords are hashed before database storage.
- Plain-text passwords are not stored.
- Login uses bcrypt comparison.

### JWT Security

- A token is generated after registration or login.
- The token contains the MongoDB user ID.
- Protected routes use `fetchdetails` middleware.
- Missing or invalid tokens result in HTTP 401 responses.

### Input Validation

- Express-validator validates email, name, and password fields during registration.
- Login validates email format and password presence.
- Order placement rejects empty carts.
- Cancellation validates the order date.
- Address and payment fields are validated in the frontend.

### Security Limitations

- The default JWT secret is for development only and must be replaced in production.
- The current payment methods are demonstrations and do not collect or verify real transactions.
- HTTPS, rate limiting, refresh tokens, and security headers should be added before public deployment.

---

## 13. User Interface and Workflow

### 13.1 Main User Flow

1. The user opens the home page.
2. The catalog is retrieved from MongoDB.
3. The user searches or filters the menu.
4. The user selects quantity and portion.
5. The item is added to the cart.
6. The cart state and badge update.
7. The user opens the checkout interface.
8. The address and payment method are confirmed.
9. The order is sent to the protected backend endpoint.
10. The order is stored in MongoDB.
11. Confirmation is displayed.
12. The user can view, reorder, or cancel orders.

### 13.2 Screens to Capture

1. Home page and catalog.
2. Login page.
3. Registration page.
4. Automatic address lookup.
5. Manual address entry.
6. Search results.
7. Vegetarian filter.
8. Favorites filter.
9. Food card and portion controls.
10. Add-to-cart notification.
11. Shopping cart.
12. COD checkout.
13. UPI validation.
14. Card checkout form.
15. Order confirmation.
16. Order history.
17. Cancelled order status.
18. Reordered cart.
19. Responsive mobile view.
20. Unauthorized API response.

Each figure should include a figure number, descriptive caption, and page reference.

---

## 14. Testing

### 14.1 Test Cases

| Test Case | Input | Expected Result | Status |
|---|---|---|---|
| User registration | Valid name, email, address, password | Account created and JWT issued | Passed |
| Duplicate email | Existing email | Registration rejected | Passed |
| Invalid email | `invalid-email` | Validation error | Passed |
| Short password | Fewer than five characters | Registration rejected | Passed |
| Valid login | Registered credentials | Redirect to home | Passed |
| Invalid login | Incorrect password | Error message displayed | Passed |
| Manual address | Complete address | Address saved | Passed |
| Automatic address | Browser coordinates | Address resolved or coordinates returned | Passed |
| Load catalog | Open home page | 26 dishes and categories displayed | Passed |
| Search | `biryani` | Matching dishes displayed | Passed |
| Vegetarian filter | Select Vegetarian | Vegetarian dishes shown | Passed |
| Favorites | Select a heart | Item saved as favorite | Passed |
| Add cart item | Add Masala Dosa | Badge and toast updated | Passed |
| Update cart item | Change quantity or size | Total recalculated | Passed |
| Remove cart item | Remove item | Item deleted and notification shown | Passed |
| Cart reload | Refresh browser | Cart restored | Passed |
| COD checkout | Complete address | Order placed | Passed |
| UPI invalid | Invalid UPI ID | Validation error | Passed |
| UPI valid | `customer@upi` | Order placed | Passed |
| Card invalid | Short card number | Validation error | Passed |
| Card valid | Complete card fields | Order placed | Passed |
| Order history | Open My Orders | User orders retrieved | Passed |
| Reorder | Choose Reorder | Historical items added | Passed |
| Cancel order | Choose Cancel order | Status becomes Cancelled | Passed |
| Unauthorized order | No JWT | HTTP 401 response | Passed |

### 14.2 Sample Outputs

**Signup Output:** Account created, JWT returned, and login state available.

**Cart Output:** Quantity and portion updates recalculate item and cart totals.

**Checkout Output:** Order confirmed, address and payment method saved, and estimated delivery shown as 35-45 minutes.

**Order History Output:** Previous order batches are displayed in chronological interface data.

**Cancellation Output:** The matching order metadata changes from Confirmed to Cancelled.

---

## 15. Deployment

### 15.1 Local Deployment

1. Install Node.js and npm.
2. Clone the repository.
3. Install frontend dependencies with `npm install`.
4. Install backend dependencies from the `backend` directory.
5. Create `backend/.env` with `MONGO_URI` and `JWT_SECRET`.
6. Seed MongoDB with `npm run seed`.
7. Start the backend with `npm start`.
8. Start the frontend with `npm start`.
9. Open `http://localhost:3000`.

### 15.2 Production Deployment

- Deploy the backend as a Node.js web service.
- Set backend environment variables in the hosting platform.
- Configure `CLIENT_URL` for CORS.
- Set `REACT_APP_API_URL` to the deployed backend URL.
- Deploy the frontend on a static React hosting platform.
- Configure route rewrites for React Router.
- Replace the development JWT secret with a strong random value.
- Use MongoDB Atlas network and credential controls.

---

## 16. Limitations

- COD, UPI, and card payments are simulated.
- No real payment gateway or server-side payment verification is implemented.
- Live delivery-agent location is not available.
- Order status is limited to Confirmed and Cancelled.
- There is no restaurant or administrator dashboard.
- The application does not implement ratings or reviews.
- Coupons and promotional campaigns are unavailable.
- Email and SMS notifications are not implemented.
- Automated unit and end-to-end test suites are not fully committed.
- Public deployment requires additional security and monitoring work.

---

## 17. Future Enhancements

- Integrate Razorpay, Stripe, or another production payment gateway.
- Perform server-side payment verification and refund operations.
- Add an admin dashboard for catalog and order management.
- Add restaurant registration and menu approval.
- Implement live order status using WebSockets.
- Assign delivery personnel and calculate routes.
- Add real-time GPS tracking.
- Send push, SMS, and email updates.
- Introduce coupons and loyalty rewards.
- Add dish ratings and customer reviews.
- Use recommendation algorithms for personalized suggestions.
- Generate downloadable invoices and receipts.
- Add password reset and email verification.
- Add automated unit, integration, and browser tests.
- Improve accessibility and localization.
- Deploy with HTTPS, monitoring, logging, and backup policies.

---

## 18. Conclusion

GoFood demonstrates the integration of React.js, Express.js, Node.js, and MongoDB in a complete food ordering application. It covers account authentication, catalog browsing, search and filtering, favorites, persistent cart management, address lookup, checkout validation, order persistence, order history, reorder, and cancellation.

The project applies REST communication, JWT authorization, password hashing, Mongoose schemas, React routing, Context API state management, browser localStorage, responsive UI development, and browser/API testing. It provides a strong academic foundation and can be extended into a production platform through real payment integration, administrator tools, live order tracking, notifications, and automated testing.

---

## 19. References

1. React Documentation - https://react.dev/
2. React Router Documentation - https://reactrouter.com/
3. Node.js Documentation - https://nodejs.org/
4. Express.js Documentation - https://expressjs.com/
5. MongoDB Documentation - https://www.mongodb.com/docs/
6. Mongoose Documentation - https://mongoosejs.com/docs/
7. JSON Web Token Introduction - https://jwt.io/introduction
8. Bootstrap Documentation - https://getbootstrap.com/docs/
9. Material UI Documentation - https://mui.com/
10. bcryptjs - https://www.npmjs.com/package/bcryptjs
11. express-validator - https://express-validator.github.io/
12. OpenStreetMap - https://www.openstreetmap.org/
13. Nominatim API - https://nominatim.org/

Institution-specific citation formatting should be applied before final submission.
