Feature: Buy items

Scenario: User is log in

    As an user
    Given I am log in
    I want to make an order
    Because I want to buy the items in my cart
    When I go on my cart page
    And click on "Go to payement"
    And get redirected to the payement page
    And verify and edit my information
    And click on "Buy"
    And enter my credit cart information
    Then my order is created
    And I see "Your order as been registered" notice
    And I get an email with my order confirmation

Scenario: User is not log in

    As an user
    Given I am not log in
    I want to make an order
    Because I want to buy the items in my cart
    When I go on my cart page
    And click on "Go to payement"
    Then I get redirected to the Log In page
    And I see "Please log in in order to confirm your order" notice