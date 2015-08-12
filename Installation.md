# Installation

Install using pip, including any optional packages you want...

````
pip install djangorestframework
pip install Django-ImmOrbit
pip install markdown       # Markdown support for the browsable API.
pip install django-filter  # Filtering support
````

Add 'rest_framework' to your <INSTALLED_APPS> setting.

````
INSTALLED_APPS = (
    ...
    'Django-ImmOrbit',
    'rest_framework',
)
````