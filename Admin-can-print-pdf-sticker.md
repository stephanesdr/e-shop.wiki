Scenario: Pdf printable contact information for admin  

    As a login Admin  
    I want to print contact information
    Given I am login like an Admin  
    When I am on admin orders dashboard
    And click on etiquette button  
    Then I'm redirected to the contact information pdf view 