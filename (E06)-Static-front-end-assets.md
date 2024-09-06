# Bootstrap
https://getbootstrap.com/

## Download a Bootstrap theme
https://startbootstrap.com/theme/freelancer
Free themes can be downloaded to use, there are some paid themes too if required.

1. Download a theme and extract into the hackershack_website/static/theme directory
2. Open `settings.py` and ensure that the staticfiles app is installed. `"django.contrib.staticfiles"`
3. In `settings.py` ensure the the `STATIC_URL` is defines to all of the static files
4. Create a new variable called `STATICFILES_DIRS` where Django will search for the static files

### Test the path to the theme

1. Open `templates/index.html`
2. Add `{% load static %}` to the top of the page to load the static asset
3. Add an image to the html referencing an image in the new theme and using the static asset loaded at the top of the page. `<img class="masthead-avatar mb-5" src="{% static 'theme/assets/img/avataaars.svg' %}" alt="..." />`
4. Restart the server and observe the image in the browser.

