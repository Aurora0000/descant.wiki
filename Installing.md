# On Debian/Ubuntu

    sudo apt-get install python3 python3-pip
    sudo pip3 install django djangorestframework django-guardian
    sudo pip3 install --upgrade git+git://github.com/sunscrapers/djoser@c54d9f5998a9b542d31b74594acc863cbc01b9ae

Done!


# On other distributions

Install Python 3 and Pip.


    sudo pip3 install django djangorestframework django-guardian
    sudo pip3 install --upgrade git+git://github.com/sunscrapers/djoser@c54d9f5998a9b542d31b74594acc863cbc01b9ae

Pip 3 may be named something different (like `pip-3.4`) on other operating systems.

Then, you must extract Descant somewhere, then move your command prompt to that directory.

    sudo python3 ./manage.py makemigrations
    sudo python3 ./manage.py migrate
    sudo python3 ./manage.py runserver

Descant will then be running at `http://localhost:8000`.

# OpenShift
Clone this repository, then let OpenShift work its magic. Then, do this, using `rhc ssh`.

    cd app-root/runtime/repo
    mkdir wsgi
    cp manage.py wsgi/application
    mv forums wsgi/forums
    mv wsgi/descant
    mv manage.py wsgi/manage.py
    mv static wsgi/static

Then, restart your OpenShift instance.