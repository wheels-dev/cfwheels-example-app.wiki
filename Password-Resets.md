## About

![PW RESET](https://cfwheels.org/blog/wp-content/uploads/2018/06/127.0.0.1_60050_password_forgot-e1528298591986.png)

If your application settings allow it, a user can reset their password via the forgotten password link. An email is sent out with a URL which includes a token set on the user's account when they make the request. The token is only valid for 2 hours, and gets set back to blank when used.

## Conditions

Only verified accounts can create password resets. This is to prevent confusion/illicit access from newly registered accounts. Logged in users can't create password resets either.

## Email Templates

The password reset email templates can be found in `/views/emails/`