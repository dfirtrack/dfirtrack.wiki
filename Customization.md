# Customization

## Non-changeable items

### Info

The following items are only changeable within the django admin site.

* Analysisstatus
* Artifactstatus
* Systemstatus
* Taskpriority
* Taskstatus

So only an admin is able to create, update or delete any of these.
DFIRTrack comes with a generic set of suggestions that should fit for common use cases (delivered by migrations, mainly in `dfirtrack_main.migrations.0002_default_values`).
Otherwise an admin needs to login (via admin site) and modify these items.

### Buttons

Three out of these items are visualized by buttons.
For changing the visual appearance or adding new items the corresponding buttons have to be modified.
This can be done in `dfirtrack_main.templates.dfirtrack_main.includes`.

* Systemstatus: `button_systemstatus.html`
* Taskpriority: `button_taskpriority.html`
* Taskstatus: `button_taskstatus.html`

Adding or editing them should be self-explanatory.
The servers have to be restarted afterwards.
Either the development server or any other used WSGI application.
Do not forget to update the static files into your web server directory (`(dfirtrack_venv) $ python3 manage.py collectstatic`) in the latter case.
