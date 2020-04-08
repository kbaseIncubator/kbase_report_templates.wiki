Creating new templates can often involve trial and error, and setting up a script to allow you to test your templates before you integrate them into a KBase app will save a lot of time and tears. The included script `app.py` launches a lightweight [Bottle](https://bottlepy.org/) server that you can use to test out your new template.

### Install bottle and Template Toolkit Python

Both `bottle` and `Template Toolkit Python` are available to install via `pip`.

If you are already familiar with using python, you can use the following steps to install bottle and Template Toolkit and start exploring templates:

    $ virtualenv develop                    # Create virtual environment
    $ source develop/bin/activate           # Change default python to virtual env
    (develop)$ pip install -U bottle Template-Toolkit-Python    # Install bottle and TTP to virtual env

More detailed installation instructions are available at the [bottle installation instructions](https://bottlepy.org/docs/0.12/tutorial.html#installation).

Start the bottle server:

    (develop)$ python app.py

and go to [http://localhost:9090/](http://localhost:9090) to see the server index page. A number of example templates used to generate KBase reports are provided to help you get started.
