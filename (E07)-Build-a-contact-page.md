## Create a new app

1. Create a `contact` folder in the `apps` directory
2. Run make command to create the app. `make compose-manage-py cmd="startapp contact hackershack_website/apps/contact"`
3. Update `INSTALLED_APPS` in `settings.py` with the new application definition
4. Create a `urls.py` file in the `apps/contact` directory
5. Ensure that the the `name` variable in `class ContactConfig(AppConfig)` in `apps/contact/apps.py` is named the same as it is in `INSTALLED_APPS` in `settings.py`
6. Update `apps/contact/urls.py` with the relevant content from `apps/public/urls.py`
7. Update `apps/contact/views.py` with the relevant content from `apps/public/views.py`
8. update `urls.py` with a path to the new app

## Create the form

1. Extend the Django forms class in `apps/contact/forms.py` with the form fields
2. Import the form created above into `apps/contact/views.py`
