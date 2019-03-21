Keikai engine can run in a secure mode to prevent unauthorized connection. That means each browser should connect to keikai engine through java client (your web application)

# How to enable secure mode:

## Run Keikai Engine in secure mode

`./keikai --secureMode`

## Java Client returns a Secure URI
```
Settings clone = Settings.DEFAULT_SECURE_SETTINGS.clone(); // use the secure settings
clone.set(Settings.Key.SECURE_TOKEN, ((HttpSession) Executions.getCurrent().getSession().getNativeSession()).getId()); // optional: use session id as token
clone.set(Settings.Key.SECURE_ORIGIN, "*//localhost*"); // optional: whether to check origin header

Spreadsheet spreadsheet = Keikai.newClient(remoteServer, clone);
spreadsheet.getSecureURI(request, response, "myDomID"); // use the secure API to add cookie automatically
```