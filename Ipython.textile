# Flask app.context
import app from youre_app eg. 

`from wm import app`

`
with app.app_context():
    o = Ofert.query.all()
    for i in o:
        print(i)
`


# Build personalized ipython 

**Step 1:** Make sure you have the latest ipython version installed

`$ ipython --version`

**Step 2:** find out where your config file is

`$ ipython profile create`

**Step 3:** Open the config file with an editor based on the location of your config file. I use atom. For example:

`$ atom ~/.ipython/profile_default/ipython_config.py`

**Step 4:** Look for the following lines in the config file:

`c.InteractiveShellApp.extensions = []`
change it to:

`c.InteractiveShellApp.extensions = ['autoreload']`
and then uncomment that line

find:

`c.InteractiveShellApp.exec_lines = []`
change it to:

`c.InteractiveShellApp.exec_lines = ['%autoreload 2']`
and then uncomment that line

Done.