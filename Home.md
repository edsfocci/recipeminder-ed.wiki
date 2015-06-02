# Installing Django on Windows - No Anaconda

* Feel free to skip parts where you know things are already installed
* These instructions assume you are installing Python 3.3.x, so assuming it will be installed in C:\Python33


#### Install Python for Windows:
***

> https://www.python.org/downloads/

* Make sure at "Customize Python" to install "Add python.exe to Path". The only reason you would need to not install this is if you want to install multiple versions of Python (only for advanced users)
* If you do not, prepare to type C:\Python33\python all the time


#### Unfortunate souls will need to install pip:
***

* Python 2.7.9 and later (on the python2 series), and Python 3.4 and later include pip by default:

> https://pip.pypa.io/en/latest/installing.html#pip-included-with-python

Download get-pip.py:

> https://bootstrap.pypa.io/get-pip.py

Open your command line:

    cmd

Go to where you downloaded get-pip.py and run it:

    python get-pip.py

* Note: needs internet connection, downloads 1.6 MB of files

Run this:

    python C:\Python33\Tools\Scripts\win_add2path.py

Log off and log back in (or restart your computer)


#### Install Django (finally!):
***

    pip install Django

* Note: needs internet connection, downloads 6.2 MB of files
