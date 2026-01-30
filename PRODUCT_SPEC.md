# Product Specification: Time 'N' Lenses

## 1. MVP Features (Minimum Viable Product)
Focus on core eCommerce functionality for a luxury brand selling watches and sunglasses.

*   **Catalog Management**: Browse and search products by category (Watches, Sunglasses), brand, and price.
*   **Product Details**: High-quality images, detailed descriptions, specifications, price, and "Add to Cart".
*   **Shopping Cart**: Add, remove, update quantities, persistent cart (local storage or database for logged-in users).
*   **User Authentication**: Sign up, Login (Email/Password), Logout.
*   **Checkout Process**: Guest checkout and User checkout. Address input, Order summary.
*   **Order Management**:
    *   **User**: View order history, order status.
    *   **Admin**: View all orders, update status (Pending, Shipped, Delivered, Cancelled).
*   **Admin Dashboard**: Manage products (Create, Read, Update, Delete), Manage Orders.
*   **Responsive Design**: Mobile-first, luxury aesthetic (Minimal, Black/White/Gold).

## 2. Future Features (Phase 2)
*   **Wishlist**: Save items for later (persisted in DB).
*   **Reviews & Ratings**: User-generated content for social proof.
*   **Payment Gateway Integration**: Stripe or PayPal integration (MVP uses a placeholder/manual simulation).
*   **Email Notifications**: Transactional emails (Order Confirmation, Shipping Updates) via SendGrid or AWS SES.
*   **Advanced Analytics**: Dashboard for sales trends, popular products.
*   **Social Login**: Google/Apple authentication.
*   **Inventory Management**: Real-time stock tracking and low-stock alerts.

## 3. Page Map

### Public
*   `/` - **Home**: Hero banner, Featured products, Categories.
*   `/shop` - **Shop All**: Grid of all products with filters.
*   `/shop/watches` - **Watches Category**: Filtered list.
*   `/shop/sunglasses` - **Sunglasses Category**: Filtered list.
*   `/product/[slug]` - **Product Detail**: Detailed view.
*   `/cart` - **Cart**: Review items, proceed to checkout.
*   `/about` - **About Us**: Brand story.
*   `/contact` - **Contact**: Support form.

### User (Authenticated)
*   `/login` - **Login**: User authentication.
*   `/register` - **Register**: Create account.
*   `/account` - **Profile**: User details, Order history.
*   `/account/orders/[id]` - **Order Detail**: Specific order info.
*   `/checkout` - **Checkout**: Shipping, Payment (Protected or Guest with email).

### Admin (Protected, Role=Admin)
*   `/admin` - **Dashboard**: Overview.
*   `/admin/products` - **Product List**: Table of products.
*   `/admin/products/new` - **Add Product**: Form to create product.
*   `/admin/products/[id]` - **Edit Product**: Form to edit product.
*   `/admin/orders` - **Order List**: Table of all orders.
*   `/admin/orders/[id]` - **Order Detail**: Manage order status.

## 4. User Flows

### Guest User
1.  **Landing**: Arrives at Home page.
2.  **Browse**: Navigates to `/shop/watches`. filters by "Gold".
3.  **Select**: Clicks on a product, views `/product/rolex-submariner`.
4.  **Cart**: Clicks "Add to Cart". Badge updates.
5.  **Checkout**: Navigates to `/cart`, clicks "Checkout".
6.  **Auth Prompt**: Chooses "Continue as Guest".
7.  **Details**: Enters shipping address and email.
8.  **Payment**: Enters payment details (simulated).
9.  **Confirmation**: Sees Success page with Order ID.

### Logged-in User
1.  **Login**: Enters credentials at `/login`. Redirected to previous page.
2.  **Browse**: Views `/shop/sunglasses`.
3.  **Add**: Adds item to cart. Cart is synced with DB.
4.  **Checkout**: Proceed to checkout. Shipping address pre-filled from profile.
5.  **Payment**: Confirms saved payment method or enters new one.
6.  **History**: Redirected to `/account/orders` to see the new order.

## 5. Admin Flows

### Product Management
1.  **Login**: Admin logs in at `/login`.
2.  **Dashboard**: Redirected to `/admin`.
3.  **Add**: Clicks "Add Product".
4.  **Form**: Enters Name, Description, Price, Stock, Category, Uploads Images.
5.  **Save**: Submits form. Product is live on the site.

### Order Fulfillment
1.  **View**: Admin views `/admin/orders`. Sorts by "Pending".
2.  **Action**: Clicks on an order.
3.  **Update**: Changes status from "Pending" to "Shipped". Adds Tracking Number.
4.  **Save**: User receives notification (Phase 2).

## 6. API Endpoints

### Authentication
*   `POST /api/auth/register` - Register new user.
*   `POST /api/auth/login` - Authenticate user, return JWT/Session.
*   `POST /api/auth/logout` - Clear session.
*   `GET /api/auth/me` - Get current user info.

### Products
*   `GET /api/products` - List products (pagination, filtering).
*   `GET /api/products/[id]` - Get single product details.
*   `POST /api/products` - (Admin) Create product.
*   `PUT /api/products/[id]` - (Admin) Update product.
*   `DELETE /api/products/[id]` - (Admin) Delete product.

### Orders
*   `POST /api/orders` - Create new order.
*   `GET /api/orders` - (User) Get my orders. (Admin) Get all orders.
*   `GET /api/orders/[id]` - Get order details.
*   `PATCH /api/orders/[id]/status` - (Admin) Update order status.

### Users
*   `GET /api/users` - (Admin) List all users.
*   `GET /api/users/[id]` - (Admin) Get user details.

## 7. Database Schema Proposal
*See `schema.prisma` for the full Prisma schema definition.*
