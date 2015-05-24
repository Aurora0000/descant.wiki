# On Debian/Ubuntu

    sudo apt-get install python3 python3-pip git
    git pull -b master https://github.com/Aurora0000/descant.git
    cd descant
    sudo pip3 install -r requirements.txt

Done!


# On other distributions

Install Python 3, Pip and Git.

    git pull -b master https://github.com/Aurora0000/descant.git
    cd descant
    sudo pip3 install -r requirements.txt

Pip 3 may be named something different (like `pip-3.4`) on other operating systems.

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

# Installing Using Vagrant
Firstly, you need to install Docker and Vagrant (rather obviously). Then, download the repository and execute this:

    vagrant up --provider=docker

Descant will then be running on `localhost:8001`.

# Running
**If you're using OpenShift, don't bother with this!**

In the descant directory, run these commands:

    sudo python3 ./manage.py makemigrations
    sudo python3 ./manage.py migrate
    sudo python3 ./manage.py runserver

Descant will then be running at `http://localhost:8000`.
