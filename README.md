# B2B Footwear Logistics - Technical Architecture

## Technical Architecture Overview
The application follows a modern decoupled architecture using the MEVN stack (MongoDB, Express.js, Vue.js, Node.js).
- **Frontend (UI Layer)**: Built with Vue.js, leveraging Vue Router for SPA navigation and Pinia for robust state management. The client interacts with the backend via RESTful API calls using Axios, ensuring asynchronous, non-blocking data fetching.
- **Backend (API Layer)**: Powered by Node.js and Express.js. It acts as the core orchestrator, handling routing (`/routes`), business logic (`/controllers`), and security (JWT-based authentication, CORS, and cookie parsing).
- **Database (Data Layer)**: MongoDB, accessed via the Mongoose ODM. It provides a flexible schema design ideal for managing complex product variants (colors/sizes), nested arrays, and relational data references (e.g., embedding Product ObjectIds within Orders).

**Data Flow**: User actions in the Vue UI dispatch Pinia actions, which trigger asynchronous API endpoints. The Express controllers receive these requests, validate the payload, perform necessary atomic database operations via Mongoose, and return JSON responses back to update the UI state.

## Core Feature: 24h Stock Reservation (TTL)
A critical business requirement is handling wholesale orders without an integrated payment gateway. To solve this, the system implements a **24-hour Time-To-Live (TTL) stock reservation mechanism**.

**Technical Process**:
1. **Stock Deduction (Reservation)**: When an order is created (status `pending`), the `orderController` executes an atomic `$inc` operation to instantly deduct the requested quantity from the specific product variant's stock array (`"variants.$[v].sizes.$[s].stock": -item.quantity`). This acts as a soft-lock, reserving the items for the buyer.
2. **TTL/Validation Window**: The order is placed in a 24-hour window waiting for manual payment validation (e.g., via bank transfer). 
3. **Resolution**: 
   - **Confirmed**: If the Admin verifies the payment, the order status is updated to `paid`. The stock remains deducted permanently.
   - **Auto-Cancellation & Restock (TTL Expiry)**: If the 24-hour window expires without validation, a background process (or TTL index trigger) automatically flags the order as `cancelled`. During this state transition, the system runs an inverted atomic `$inc` operation to restore the exact reserved quantity back to the respective product variants, making them available again for other buyers.

## Folder Structure Analysis
I organized the project into a clear client and server separation to make it easier to maintain and scale.

### Frontend (`/client/src/`)
- Includes centralized API services, reusable UI components, and Pinia stores to keep the logic out of the views.

### Backend (`/server/`)
- Organized by models, controllers, and routes. This structure ensures that the business logic (controllers) is separated from the database definitions (models).

## Business Logic Diagram
```mermaid
stateDiagram-v2
    [*] --> Cart: User adds items
    Cart --> Pending_Payment: Checkout\n(Stock Atomically Deducted)
    
    state Pending_Payment {
        [*] --> WaitingForTransfer
        WaitingForTransfer --> AdminReview: Payment proof sent
    }
    
    Pending_Payment --> Paid: Admin validates payment
    Paid --> Shipped: Order fulfillment
    Shipped --> Delivered: Order received
    Delivered --> [*]
    
    Pending_Payment --> Auto_Cancelled: 24h TTL Expires\n(No validation)
    AdminReview --> Auto_Cancelled: Payment invalid
    
    Auto_Cancelled --> Stock_Restored: Atomic DB $inc (Rollback)
    Stock_Restored --> [*]
```

## Design Decisions: Why this approach?
Instead of using complex external tools, I chose a pragmatic approach tailored to the footwear factory's needs:

1. **Focus on Margins**: By using manual payment validation via bank transfers, the business avoids high gateway commissions, which is vital for wholesale margins in the current market.
2. **Data Consistency**: I used atomic operations in MongoDB to ensure that stock counts are always accurate, even if multiple users are trying to buy the same item at the same time.
3. **Automation where it matters**: The 24-hour expiration handles the "cleanup" of unpaid orders automatically, so the admin doesn't have to manually restock items from abandoned carts.

