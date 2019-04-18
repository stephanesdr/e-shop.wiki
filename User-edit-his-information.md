Feature: Edit profile

Scenario: User is log in and want to edit his own profile

    As an user
    Given I am log in
    I want to edit my profile
    Because I want to update my information
    When I go on my profile page
    And click on "Edit"
    And enter my new information on the fields
    And click on "Submit"
    Then my profile is edited
    And I see "Your profile as been edited" notice

Scenario: User is log in and want to edit the profile of an other user

    As an user
    Given I am log in
    I want to edit the profile of another user
    Because ??????
    When I go on another user edit page
    Then I got redirected to the home page
    And I see "You are not allowed" notice

Scenario: User is not log in

    As an user
    Given I am not log in
    I want to edit the profile of another user
    Because ??????
    When I go on another user edit page
    Then I got redirected to the log in
    And I see "Please log in" notice