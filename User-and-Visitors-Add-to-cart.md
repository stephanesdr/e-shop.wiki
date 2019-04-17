### Feature: Add to cart

### Scenario: User and Visitors can add to cart

    As a user or a visitor
    I want to get the selected product in my cart
    Because I expect to buy it soon
    When I select the product
    And I click on the add_to_cart_product_button
    Then I can see the product if i go to my cart_page
    And I can see a notification in the cart_icon

### Scenario: Notification system

    As a user or a visitor
    I want to know if my cart is empty 
    When I watch cart_icon
    And I've added to cart a product
    Then I can see the number of product there are in my cart
    
    