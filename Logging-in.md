![Login Screen](https://cfwheels.org/blog/wp-content/uploads/2018/06/127.0.0.1_60050_login-1-e1528298388599.png)

After running the initial database migrations, some default user accounts should be available:

* admin@domain.com 
* editor@domain.com
* user@domain.com
* user2@domain.com
* user3@domain.com (Pending Verification)

All of them have the password set to `Password123!`

### Remember me

![Remember Me](https://cfwheels.org/blog/wp-content/uploads/2018/06/127.0.0.1_60050_login-e1528298459636.png)

This app can set a small encrypted cookie with the user's email when they tick the `Remember Me` checkbox: it deliberately doesn't' *actually* keep the user logged in, but will save them at least re-typing their email address each time.