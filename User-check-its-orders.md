Feature: Order show

Scenario: User is log in and want to see its previous orders

    As an user
    Given I am log in
    I want to check my previous orders
    Because I want to remember what I bought previously
    When I go on my profile page
    And I see all my previous orders
    And click on an order
    Then I see all item I bought with that order

Scenario: User is log in and want to another user's orders

    As an user
    Given I am log in
    I want to see the order of another user
    Because ??????
    When I go on an order page which belong to another user
    Then I got redirected to the home page
    And I see "You are not allowed" notice

Scenario: User is not log in

    As an user
    Given I am not log in
    I want to see the order of another user
    Because ??????
    When I go on another user edit page
    Then I got redirected to the log in
    And I see "Please log in" notice