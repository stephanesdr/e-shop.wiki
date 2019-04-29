Feature: Edit orders status

Scenario: User in an admin and want to change 

    As an admin
    I want to edit status of orders
    Because I want user to be informed of when will they get their orders
    Given I am on the administration page
    When I go on the order page
    And select a status next to an order
    And click on "Edit"
    Then the order status is changed
    And I see a "The status of this order has been changed"
    And the user get an update mail