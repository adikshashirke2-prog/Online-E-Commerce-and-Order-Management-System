# Project Name
# Online-E-Commerce-and-Order-Management-System
## Introduction
the online e-commerce and order management system is a web based application where customer can search product, add item to their shopping carts, make payment and track their orders
## Stakeholders
1. Customers
2. Admin
3. Developer Team
4. Management Team
5. Suppliers
6. Product Owners
## User Stories
|ID| User story|
|--|--|
| US-1 | As a customer, I want to search and filter products, so that I can easily find the products I need |
| US-2 | As a customer, I want to add and remove items from my shopping cart, so that I can manage my order before checkout |
| US-3 | As a customer, I want to make secure online payment, so that I can complete my purchase safely |
| US-4 | As a customer, I want to track my order, so that I know the current delivery status |
| US-5 | As a store admin, I want to add ,edit ,delete product listings, so that I can manage the product catalog |
| US-6 | As a store admin, I want to receive lock stock alert, so that I can restock products on time | 
| US-7 | As a customer, I want to give product rating and reviews, so that I can share my shopping experience with others |
| US-8 | As a customer, I want to request returns and refunds within 7 days of delivery, so that I can get a refund for defective product |
## Acceptance Criteria (Given-When-Then)
### US-1: Search and Filter products
**Given:**A customer is on the home page.
**When:**The customer enters a product name in the search box.
**Then:**The system display matching product.

### US-2: Shopping cart management
**Given:**A customer is viewing an available product.
**When:**The customer clicks the add to cart button. 
**Then:**The product is added to the shopping cart and the cart count is updated.

### US-3: Secure online payment
**Given:**A customer has added product to cart.
**When:**The customer selects a payment method and completes the payment.
**Then:**The system confirms the order and generate the order id.

### US-4: Order tracking
**Given:**A customer has successfully placed an order.
**When:**The customer opens my order page.
**Then:**The system displays the current order status and expected delivery date.

### US-5: Mange product listings
**Given:**Store admin is logged in into the admin dashboard.
**When:**The admin add a new product with valid details.
**Then:**The product is saved and displayed in the product catalog.

### US-6: Low stock alerts
**Given:**A product has minimum stock limit of 5 units.
**When:**The product stock becomes less than 5 units.
**Then:**The system sends a low stock notification to the store admin.

### US-7: Product rating and reviews
**Given:**A customer has purchased and received  a product.
**When:**The customer submit rating and review.
**Then:**The system saves and display the review.

### US-8: Return and refund
**Given:**A customer has received a product within a last 7 days.
**When:**The customer submit a valid return request. 
**Then:**The system register the return request and display its status

## Definition of ready
-Description is clear.
-Acceptance criteria are defined
-Story is estimated
-Dependencies are identified
-Story is prioritized 
## Definition of done
-Coding is completed
-Code is reviwed
-Unit testing is completed
-Qualiy testing is passed
-Documentation is updated
-Feature is deployed to staging

