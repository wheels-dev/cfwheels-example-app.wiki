## About

If your application settings allow it, a user can reset their password via the forgotten password link. An email is sent out with a URL which includes a token set on the user's account when they make the request. The token is only valid for 2 hours, and gets set back to blank when used.

## Email Templates

The password reset email templates can be found in `/views/emails/`