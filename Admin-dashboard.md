``` go
Feature: Admin dashboard 
``` 

```` go
Scenario: access dashboard  

    As a login Admin  
    I want to have access to a dashboard  
    Given I am login like an Admin  
    When I am on home page  
    And click on profile button  
    And click on a button dashboard  
    Then I'm redirected to dashboard  
```

``` go
Scenario: add item  

    As a login Admin  
    I want to add an item  
    Given I am on the dashboard
    When I click on "add new item" button
    Then I'm redirected to new item page
    And add information on new item
    When I click on "create" button
    Then I'm redirected to the "item_show" page
    And I see "Item added" notice
```

``` go
Scenario: edit item  

    As a login Admin
    I want to edit an item
    Given I am on the dashboard
    When I click on "edit item" button
    Then I'm redirected to edit item page
    And update information on edited item
    When I click on "update" button
    Then I'm redirected to the "item_show" page
    And I see "Item updated" notice
```

``` go
Scenario: delete item

    As a login Admin
    I want to delete an item
    Given I am on the dashboard
    When I click on "delete item" button
    Then I see a validation window
    And I click on "validate" or "cancel" button
    Then I'm redirected to dashboard
    And I see "Item deleted" or "Item not deleted" notice
```

``` go
Scenario: edit order

    As a login Admin
    I want to edit an order
    Given I am on the dashboard
    When I click on "edit order" button
    Then I'm redirected to "edit_order" page
    And update information on edited order
    When I click on "update" button
    Then I'm redirected to the "order_show" page
    And I see "Order updated" notice
```

``` go
Scenario: delete order

    As a login Admin
    I want to delete an order
    Given I am on the dashboard
    When I click on "delete order" button
    Then I see a validation window
    And I click on "validate" or "cancel" button
    Then I'm redirected to dashboard
    And I see "Order deleted" or "Order not deleted" notice
```

``` go
Scenario: edit user

    As a login Admin
    I want to edit a user
    Given I am on the dashboard
    When I click on "edit user" button
    Then I'm redirected to "edit_user" page
    And update information on edited order
    When I click on "update" button
    Then I'm redirected to the "order_user" page
    And I see "User updated" notice
```

``` go
Scenario: delete user

    As a login Admin
    I want to delete a user
    Given I am on the dashboard
    When I click on "delete user" button
    Then I see a validation window
    And I click on "validate" or "cancel" button
    Then I'm redirected to dashboard
    And I see "User deleted" or "User not deleted" notice
```