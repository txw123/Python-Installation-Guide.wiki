Welcome to the Python-Installation-Guide!

Introduction:

There are very little resources online about installing python and its packages, and sometimes it can be rather confusing on how to go about installing python and hence I came out with this detailed and step by step guide on how to install python the right way and the sequence on how you should install the package.

### First Step (Installing Python):

1. Go to : https://www.python.org/downloads/
Download the latest version.

After you have downloaded it, open the installer:


![](https://www.howtogeek.com/wp-content/uploads/2017/05/ximg_591a18a4aed8c.png.pagespeed.gp+jp+jw+pj+ws+js+rj+rp+rw+ri+cp+md.ic.8f1lV7V3C4.png)

*Remember to tick both the boxes and press install now.

2. After you have installed python, go to command prompt 

(https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/)

3. Double Check whether you have installed python simply by typing the word "python" to your command prompt.
A positive sign would show the following message :

"Python 3.6.3 (v3.6.3:2c5fed8, Oct  3 2017, 18:11:49) [MSC v.1900 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information."

If you did not get the message please restart from step 1.

4. To install package simply type "pip3 install (Package name)" into your command prompt.

However in this guide I will guide you along on the download sequence to prevent bugs.

Download Sequence: (Package Name)

1. numpy (usually I would prefer to go for whl version bcos it has mkl with it)
2. scipy

*Stop here if you have any issues installing one of the two.

Solution:

Go to : https://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
& https://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy

Install the .whl files that is compatible to your platform

After you have installed it, go to command prompt again and type 
for example

"pip3 install C:\Users\user\Downloads\scipy-1.0.0-cp36-cp36m-win_amd64.whl"

*if you download it into your download folder. 

To check "file location" for copy and paste purpose , right click the file press the security tab and the object name will display the location.

![](http://i219.photobucket.com/albums/cc176/txw123/T1.png)

After you have solved the installation issue lets proceed.

3. scikit-learn > pydotplus > pytz > pandas > matplotlib > seaborn

* The packages here are not cater to every needs, but should be sufficient to most people. Install more packages if you need it.

4. Go to http://www.graphviz.org/Download.php
Install graphviz and add Path. You need to install this in order for python to output graph.

*to add path: https://bobswift.atlassian.net/wiki/spaces/GVIZ/pages/20971549/How+to+install+Graphviz+software

### Second Step (Choosing IDE)

Introduction:

An IDE is a platform for you to compose and type your code on. To be honest, you can also type your program on notepad but it is not very ergonomic (e.g you need to run python from shell instead of just pressing the run button)

There are several IDE, I would recommend:

1. Java Eclipse (personally I use Eclipse)

https://marketplace.eclipse.org/content/pydev-python-ide-eclipse
(how to: https://www.youtube.com/watch?v=NDFbXIiqT4o)

2. Atom IDE

https://ide.atom.io/
(Plugin: https://atom.io/packages/ide-python)

3. Spyder

https://pythonhosted.org/spyder/
(*if you install from anaconda be sure to use conda instead of pip)


### Lastly: Python Tutorial Website

If you are new to python, there are a few sites that are great for learning python such as

1. https://www.codecademy.com/learn/learn-python

2. https://www.datacamp.com/courses/intro-to-python-for-data-science

3. https://www.coursera.org/specializations/python (this is probably the most detailed one)


These guides are meant to gather all the information to make it easier for everybody. I claim no credit in this guide.
Thanks for reading!

Written by,

XW





