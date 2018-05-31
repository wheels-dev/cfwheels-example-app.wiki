Included is a somewhat rudimentary logging system. It logs the flash, and you can add your own calls to the logging system.

### Creating a log entry

The easiest way to create a log entry is via the `addLogLine()` helper.

Example Usage:

```
// Simple notifications:
addLogLine(type="security", message="User Logged in!");
addLogLine(type="email", message="Email Was Sent in the background", severity="success");
addLogLine(type="email", message="Email Failed to Send!", severity="danger");

// Storing Data
try {
  // Bad Stuff
} catch(any err){
  addLogLine(type="error", message="Ouch, something bad here...", severity="danger", data=err);
}
```

* @type Required: Anything you want to group by: i.e, email | database | user | auth | login | flash etc.
* @message Required: The Message
* @severity One of info (default) | warning | danger
* @data Arbitary data to store alongside this log line. will be serialized
* @createdBy Username of who fired the log line. Defaults to `anon` or the currently logged in user.

The user's IP is automatically calculated and stored alongside, as is obviously, the timestamp.