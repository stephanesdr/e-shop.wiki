``` go
Feature : Authentification
```
``` go
   Scenario : Visitor sign up
     As an unregistered user
     I want to sign up
     Because I want to access content
     Given I choose my username/password
     When I go on sign-up page
     And enter my username and password and confirmed password
     And click on 'Sign up'
     Then I'm logged in
     And I see "You are now logged in". notice
```  
```go
   Scenario : User Login
     As an registered user
     I want to log in
     Because I want to access content
     Given I know my username/password
     When I go on sign-in page
     And enter my username and password
     And click on 'Log in'
     Then I'm logged in
     And I see "You are now logged in". notice
```
```go
   Scenario : User Forgot password
     As an registered user
     I want to log in
     Because I want to access content
     Given I forgot my username/password
     When I go on sign-in page
     And enter my username and password
     And click on 'Forgot password'
     And enter my email
     And click on "Yes I have forgotten my password"
     Then I should receive an email with a link to reset my password
```
```go
   Scenario : Admin Login
     As an registered admin
     I want to log in
     Because I want to access and modify or check content
     Given I know my username/password
     When I go on sign-in page
     And enter my username and password
     And click on 'Log in'
     Then I'm logged in
     And I see "You are now logged in as an admin". notice
     And I see a sidebar appear dedicated for specific admin features
```