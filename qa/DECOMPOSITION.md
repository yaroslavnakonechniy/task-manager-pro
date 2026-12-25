# TASK MANAGER — DECOMPOSITION

## User is not logged in
1. Home Page
   1.1 Logo
   1.2 [Create] button -> redirect to 2 (auth guard / intended redirect)
   1.3 [Log in] button -> redirect to 2

2. Login Page
   2.1 Login Form
       2.1.1 'Email' input field
       2.1.2 'Password' input field (with show/hide toggle)
       2.1.3 [Login] button
       2.1.4 [Sign Up] button -> redirect to 3

3. Sign Up Page (/register)
   3.1 Sign Up Form
       3.1.1 "Create an account" form title
       3.1.2 "Fill out the registration form" subtitle
       3.1.3 "Name" input field
       3.1.4 "Email" input field
       3.1.5 "Password" input field (with show/hide toggle)
       3.1.6 "Confirm password" input field (UI note: "Confirm password!")
       3.1.7 [Sign Up] button
       3.1.8 "Already have an account? Log in" link -> redirect to 2

## User is logged in
