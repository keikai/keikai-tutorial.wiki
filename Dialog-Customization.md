Keikai renders all dialogs upon templates, so you can modify a dialog's style by changing its template.

Templates are under `keikai/src/templates/*.pug`

# Template syntax
The syntax used in a template is from [Pug template engine](https://pugjs.org/api/getting-started.html)

# Compile Templates
After you change any of those templates, run the command below to produce new dialog: (no need to restart Keikai server, only reload the browser page)

`$ ./tool/keikai-cli template`


