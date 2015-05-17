On Debian/Ubuntu:

    sudo apt-get install python3 python3-django
    sudo pip3 install djangorestframework django-guardian
    sudo pip3 install --upgrade git+git://github.com/sunscrapers/djoser

Done!


On other distributions:
Install Python 3.


    sudo pip3 install Django djangorestframework django-guardian
    sudo pip3 install --upgrade git+git://github.com/sunscrapers/djoser

Pip 3 may be named something different (like `pip-3.4`) on other operating systems.

Then, you must extract Descant somewhere, then move your command prompt to that directory.

    sudo python3 ./manage.py makemigrations
    sudo python3 ./manage.py migrate
    sudo python3 ./manage.py runserver

Descant will then be running at `http://localhost:8000`.