Installing Dependencies
==================

Python on Windows
----
Install Python 3.10
* Download and Install [Python 3.10.0](https://www.python.org/downloads/release/python-3100/) (3.8 and 3.9 may also work if you already have them installed)
* Add python to your **Path** system environment variable if you didn't already choose that option during the installation process. (e.g. `C:\Python\Python310`)

Python on OSX and Linux
---
This is generally easier but platform specific. We recommend using homebrew on OSX and your integrated manager on linux (e.g. apt-get).

Install Poetry and Dependencies
-----
* Download and install the latest [Poetry](https://python-poetry.org/docs/#installing-with-the-official-installer)
* Add poetry to your **Path** system environment variable (e.g. `C:\Users\Username\AppData\Roaming\pypoetry\venv\Scripts`)
* Run this command in any shell to verify your installation version `poetry about`

Configure OpenAI
---------
In order to avoid having to pass the **OPENAI_API_KEY** to the demo every time, you can set it as an environment variable.
* WINDOWS: Create a System environment variable called **OPENAI_API_KEY** and paste your API key into the value field
* ELSEWHERE: Creating a .env file or adding it to your bash profile should work. Many IDEs also have a way to set environment variables.

Download Runtime Using Itch
---------
* We highly recommend using the Itch desktop app: https://itch.io/app. 
* Thistle Gulch Runtime Project Page: https://fablestudio.itch.io/thistle-gulch
* Locating the Runtime executable: Itch app > Runtime Project Page > Gear Icon > Manage > Open Folder
* Updating to the latest Runtime version: Itch app > Runtime Project Page > Gear Icon > Manage > Check for update

Using PyCharm (optional)
--------
Just a recommendation for our internal team who want to get this setup. Community folks can use any IDE you want.
* Download and install the latest [PyCharm Community Edition](https://www.jetbrains.com/pycharm/download/other.html)
* Open thistle-gulch in PyCharm
* Configure interpreter: 
  - Settings > Project > Python Interpreter > Add Interpreter > Add Local Interpreter > Virtualenv Environment > Existing > 3-dot menu > Locate the python.exe that was installed in the .venv folder - e.g. `thistle-gulch\python\\.venv\Scripts\python.exe`
* Create a Run configuration
  - Run > Edit Configurations > Add New Configuration
  - Python > Choose the python.exe in the .venv directory - e.g. `thistle-gulch\python\\.venv\Scripts\python.exe`
  - module > `thistle_gulch.bridge`
  - Script parameters > `–runtime "PATH_TO_ITCHIO_DIR/ThistleGulch.exe -agents wyatt_cooper"`
  - Working directory: `PATH_TO_thistle-gulch\python`

![Pycharm Run Config](assets/images/pycharm-run-config.png)