## Sytem Design

### 1.eCommerce

### Abstract

| Service               | Responsibility                                                                 |
| --------------------- | ------------------------------------------------------------------------------ |
| **API Gateway**       | Routing, authentication enforcement, rate limiting, request filtering          |
| **Auth Service**      | Login, registration authentication, access/refresh tokens, password management |
| **User Service**      | Buyer profile, addresses, preferences                                          |
| **Seller Service**    | Seller profile, seller/store information                                       |
| **Product Service**   | Product catalog, product information, categories, brands, images               |
| **Inventory Service** | Stock quantity, reservations, warehouses, availability                         |
| **Cart Service**      | Shopping cart and cart items                                                   |
| **Order Service**     | Orders, order items, order lifecycle, cancellation                             |
| **Payment Service**   | Payment initiation, confirmation, refund, payment status                       |
| **Delivery Service**  | Shipment, delivery address, carrier integration, tracking                      |


### Architecture Diagram

                         ┌──────────────────────┐
                         │      Web / Mobile    │
                         │        Client        │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │     API Gateway      │
                         │                      │
                         │ • Routing            │
                         │ • Authentication     │
                         │ • Rate Limiting      │
                         │ • Request Filtering  │
                         └──────────┬───────────┘
                                    │
              ┌─────────────────────┼──────────────────────┐
              │                     │                      │
              ▼                     ▼                      ▼
      ┌──────────────┐      ┌──────────────┐       ┌──────────────┐
      │ Auth Service │      │ User Service │       │ Seller       │
      │              │      │              │       │ Service       │
      │ Login        │      │ Buyer        │       │ Seller        │
      │ JWT/Token    │      │ Profile      │       │ Profile       │
      │ Refresh      │      │ Address      │       │ Store         │
      └──────────────┘      └──────────────┘       └──────────────┘

              │                     │                      │
              │                     │                      │
              └─────────────────────┼──────────────────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Product Service    │
                         │                      │
                         │ Product              │
                         │ Category             │
                         │ Brand                │
                         │ Product Images       │
                         │ Product Metadata     │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │  Inventory Service   │
                         │                      │
                         │ Stock                │
                         │ Reservation          │
                         │ Available Quantity   │
                         │ Warehouse            │
                         └──────────┬───────────┘
                                    │
                                    │
              ┌─────────────────────┴─────────────────────┐
              │                                           │
              ▼                                           ▼
      ┌──────────────────┐                       ┌──────────────────┐
      │   Cart Service   │                       │   Order Service  │
      │                  │                       │                  │
      │ Add Item         │                       │ Create Order     │
      │ Remove Item      │                       │ Order Status     │
      │ Cart Quantity    │                       │ Order History    │
      │ Cart Expiry      │                       │ Cancel Order     │
      └────────┬─────────┘                       └────────┬─────────┘
               │                                          │
               │                                          ▼
               │                                ┌──────────────────┐
               │                                │ Payment Service  │
               │                                │                  │
               │                                │ Payment          │
               │                                │ Refund           │
               │                                │ Payment Status   │
               │                                └────────┬─────────┘
               │                                         │
               │                                         ▼
               │                                ┌──────────────────┐
               │                                │ Delivery Service │
               │                                │                  │
               │                                │ Shipment         │
               │                                │ Tracking         │
               │                                │ Pickup           │
               │                                │ Delivery         │
               │                                └──────────────────┘


                 ┌─────────────────────────────────────┐
                 │          Message Broker             │
                 │       Kafka / RabbitMQ              │
                 │                                     │
                 │ OrderCreated                        │
                 │ PaymentCompleted                    │
                 │ StockReserved                       │
                 │ ShipmentCreated                     │
                 │ OrderCancelled                      │
                 └─────────────────────────────────────┘
---
