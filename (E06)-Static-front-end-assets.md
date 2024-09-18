## Hackershack
* How to make a website with Python and Django - STATIC FRONTEND ASSETS (E06)
* https://www.youtube.com/watch?v=rzEXSEkS8gM

# Bootstrap
https://getbootstrap.com/

## Download a Bootstrap theme
https://startbootstrap.com/theme/freelancer
Free themes can be downloaded to use, there are some paid themes too if required.

1. Download a theme and extract into the hackershack_website/static/theme directory

## Install Bootstrap theme
1. Open `settings.py` and ensure that the staticfiles app is installed. `"django.contrib.staticfiles"`
2. In `settings.py` ensure the the `STATIC_URL` is defines to all of the static files
3. Create a new variable called `STATICFILES_DIRS` where Django will search for the static files

### Test the path to the Bootstap theme

1. Open `templates/index.html`
2. Add `{% load static %}` to the top of the page to load the static asset
3. Add an image to the html referencing an image in the new theme and using the static asset loaded at the top of the page. `<img class="masthead-avatar mb-5" src="{% static 'theme/assets/img/avataaars.svg' %}" alt="..." />`
4. Restart the server and observe the image in the browser.

### Start using the Bootstrap theme dependencies

1. Open `static/theme/index.html` and copy the header css and js dependencies
2. Paste the dependencies above into the head of `templates/base.html`, remove the duplicated header if necessary
3. Add `{% load static %}` to the top of `templates/base.html`
4. Update any `href` with the static functionality tested above `href="{% static 'theme/css/styles.css' %}"` 
5. Open `static/theme/index.html` and copy the header js dependencies
6. Paste the js dependencies to the bottom of `templates/base.html`
7. Update any `src` with the static functionality used above `src="{% static 'theme/js/scripts.js' %}"`
8. Use developer tools to ensure that css and js are loading, there will probably be an error if not

### Navigation

1. Open `static/theme/index.html` and copy the nav elements
2. Copy into `templates/base.html` and observe in the browser, should be responsive
3. Code out scrollspy in `js/scripts.js` This is for single page navigation which isn't being used in this project
4. Create `themes/css` to overide the Bootstrap CSS file in `static/theme/css`
5. Add the new stylesheet to `base.html` to overide the Bootstrap styles
6. Add `id="main"` to to `main` tag in `templates/base.html`
7. Update with any other styles required
8. Add fonts if necessary
