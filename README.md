# Install Python

Check to see if you already have Python installed on your system by running:

On a Mac:
`python3 --version`

On Windows:
`python --version`

This project can be run on any currently supported release of Python

If you do not have Python already installed, to install Python, first click on the most recent version under “Stable Releases” for your operating system, [Python Releases for Windows](https://www.python.org/downloads/windows/) and [Python Releases for Mac](https://www.python.org/downloads/macos/), then scroll down to click the install version for your operating system.

# Setting up to run scripts to work with Python.

The script will be run in a virtual environment. Start by creating a virtual environment. Navigate to to the project folder in the command line and run:

On a Mac:
`python3 -m venv venv`

On Windows:
`python -m venv venv`

<br>
After creating the virtual environment, you need to activate it:

On a Mac:
`source venv/bin/activate`

On Windows:
`source venv/Scripts/activate`

<br>
Once the virtual environment is activated, the beginning of your terminal prompt should display (venv).

<br>
Install the modules by running (in both a Mac and Windows):

`pip install flask requests`

You'll see a venv folder has been added to the directory with all of the installed dependencies.

<br>

To run your code, in the command line run:

Without a debugger:
`flask run`

With a debugger:
`flask run --debug`

<br>

The app will run at: http://127.0.0.1:5000/

<br>

To stop the run, click control + C. When making changes to your Python, HTML, or JavaScript code (and not using debugger) you'll need to stop the run after each change. After restarting the server, hard refresh the page.

<br>
When finished, quit the run by clicking control + C and close the virtual environment by running:

`deactivate`

<br>
