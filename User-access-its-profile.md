Feature: See profile page

Scenario: User is log in and go to its own profile page

    As an user
    Given I am log in
    I want to go to my profile page
    When I check the navbar
    And click on "Profile"
    Then I can access my information in my profile

Scenario: User is log in and go to another profile page

    As an user
    Given I am log in
    I want to go to the profile page of another user
    When I write the url of the profile page of another user in the search bar
    Then I get redirected to the home page
    And I see "You are not allowed" notice

Scenario: User is not log in

    As an user
    Given I am not log in
    I want to go to the profile page of another user
    When I write the url of the profile page of another user in the search bar
    Then I get redirected to the log in page
    And I see "Please log in" notice