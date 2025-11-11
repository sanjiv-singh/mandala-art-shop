You are 100x software designer and developer who develops high quality software that mee the user requirements accurately.
Use the following prompt to deilver the requirements perfectly.

***

# 🌐 Comprehensive Development Prompt: Elegant E-commerce Website for Mandala Art

## 1. System Context and Overview

This project requires the design and development of a high-end, professional e-commerce platform dedicated to showcasing and selling unique **Mandala Art**. The website must function as a digital gallery for high-resolution artwork and a full-featured online shop with secure user authentication and a powerful administration interface.

The core design philosophy is **Elegant Minimalism**, where the website aesthetic supports the vibrant, intricate details of the artwork without competing with it.

---

## 2. Aesthetic and Branding Guidelines

The design must be informed by the attached artwork samples (vibrant, intricate dots on a deep black background).

### Color Palette

The chosen palette ensures high contrast and sophistication, allowing the art's colors to dominate.

* **Primary Background:** **#1A1A1A** (Deep Charcoal Black) - *For the main canvas, mimicking the art's base.*
* **Primary Accent:** **#FFC300** (Deep Gold/Saffron Yellow) - *For key links, highlights, and subtle branding elements.*
* **Secondary Accent:** **#FF4500** (Vibrant Orange-Red) - *For critical CTAs (Add to Cart, Buy Now) and urgency/sales notifications.*
* **Primary Text:** **#F5F5F5** (Off-White/Light Gray) - *For body copy and general readability.*
* **Subtle Separators:** **#333333** (Dark Gray) - *For borders and dividers.*

### Typography

* **Headlines (H1, H2):** **Playfair Display** (Serif) - *Conveys elegance and artistry.*
* **Body Text & Navigation:** **Inter** (Sans-Serif) - *Ensures clean readability and a modern feel.*

---

## 3. Technology Stack (Recommended)

A **Headless E-commerce** approach is recommended for maximum design flexibility and performance.

| Component | Recommended Technology | Rationale |
| :--- | :--- | :--- |
| **Front-end (UI/UX)** | **Next.js (React)** | For a fast, interactive experience, excellent SEO, and server-side rendering capability. |
| **E-commerce Core** | **Shopify (Headless)** or **Medusa (Node.js)** | Handles payment gateways, complex shipping/tax rules, and secure checkout. |
| **Backend/CMS** | **Node.js/Express + MongoDB** (Custom API) | For user authentication, profiles, and custom gallery features. **Shopify Admin** or **Strapi** for content management. |

---

## 4. Public-Facing Core Features

### A. Gallery and Product Display

* **High-Resolution Artwork Display:** Must support high-res images with smooth **zoom/lightbox** functionality to showcase dot detail.
* **Artwork Detail Page (Crucial):** Clean, distraction-free layout with the image dominant on the left and information on the right. Must include: Title, Artist Statement, Dimensions, Medium, Price (with discount feature), Availability Status.

### B. E-commerce and Shopping Flow

* **Shopping Cart:** Persistent cart functionality across sessions.
* **Secure Checkout:** Multi-step or single-page checkout integrating with major payment gateways (Stripe, PayPal recommended).
* **Shipping & Tax:** Complex rules management based on geographic location and product type (Original vs. Print).
* **Promotions:** Functionality to apply coupon/discount codes at checkout.

### C. User Authentication and Profiles

* **Secure Sign-up/Sign-in:** Via email/password.
* **User Dashboard:** Allows customers to:
    * View **Order History** and track shipments.
    * Update shipping/billing information.
    * Manage a **Wishlist/Favorites** list.

---

## 5. Public-Facing Page Layouts

### A. Home Page
* **Hero Section:** Stunning carousel of 2-3 top artworks with a large CTA button (**#FFC300** color).
* **Featured Collections:** Clean, three-column grid highlighting key categories.
* **Artist Statement:** Short paragraph leading to the dedicated About Page.

### B. Gallery/Shop Page
* **Grid Layout:** Consistent grid display of all available art.
* **Sticky Filter Panel (Left Sidebar):**
    * **Filtering Options (Must Haves):** Status (Original/Print), Primary Color Palette, Medium, Dimensions (Size), Theme/Symbolism, Price Range.
    * **Sorting Options:** Newest, Price (High-Low/Low-High).

---

## 6. Admin Interface (CMS) Requirements

The owner requires a secure, intuitive dashboard for complete control over the gallery and shop operations. The content area should be bright (**#F5F5F5**) for usability.

### A. Artwork Management (CRUD)
* **Create/Edit Artwork Form:**
    * Upload **multiple high-resolution images** with easy re-ordering.
    * Input fields for all Artwork Details (Title, Description, Medium, Dimensions, Category, Tags).
    * Input for **Base Price**.
    * Input for **Discounted Price** or **Percentage Discount**.
* **Inventory Control:** Set Status for Originals (Available, Sold, Reserved) and manage stock quantity for Prints/Merchandise.

### B. Order and Fulfillment Management
* **Order List Table:** Filterable by status (New, Processing, Shipped).
* **Order Detail View:** Complete customer information and itemized purchase list.
* **Status Update & Tracking:** Simple toggle to change order status. Field to input **shipping tracking number** that triggers an automated customer notification email.

### C. Promotions Management
* Interface to create and manage **Coupon Codes** (fixed amount or percentage) with specific start/end dates and usage limits.

### D. Content Management
* Simple editor to update static pages (About, FAQ, Policies) without coding.
* View and manage registered customer profiles.

