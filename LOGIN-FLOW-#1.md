Feature: Login

  Scenario: User Login

*     As a registered user
*     I want to log in
*     Because I want to access content
*     Given I know my username/password
*     When I go on sign-in page
*     And enter my username and password
*     And click on "Login"
*     Then I'm logged in
*     And I see "You are now logged in." notice

  Scenario: User Forgot password
    As a registered user
    I want to log in
    Because I want to access content
    Given I forgot my username/password
    When I go on sign-in page
    And click on "Forgot password"
    And enter my email
    And click on "Yes I have forgotten my password"
    Then I should receive an email with a link to reset my password