Feature: Edit cart content

Scenario: User login or not delete an item from cart

    As an user or a visitor
    I want to edit my cart content
    Because I want to control what I'm about to buy
    When I go on my cart page
    And click on "Delete Item" button next to an item
    Then the item is deleted from my cart
    And I see "This Item had been deleted" notice

Scenario: User login or not change the quantity of an Item from cart

    As an user or a visitor
    I want to edit my cart content
    Because I want to control what I'm about to buy
    When I go on my cart page
    And select a quantity number for an item
    And click "Ok"
    Then the quantity of this item had been changed
    And I see "Cart information has been modified" notice