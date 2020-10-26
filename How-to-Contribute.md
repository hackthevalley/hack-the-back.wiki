## Table of Contents

-   [Prerequisites](#Prerequisites)
-   [Setting up and Knowing Your Development Workspace](#setting-up-and-knowing-your-development-workspace)
    -   [Access the Code Base](#access-the-code-base)
    -   [VSCode Workspace](#vscode-workspace)
    -   [PyCharm Workspace](#pycharm-workspace)
-   [Run Development Server](#run-development-server)
    -   [Initial Set Up](#initial-set-up)
    -   [Run 'em](#run-em)

## Prerequisites

The following tools are **required**:

-   [Git](https://git-scm.com/): For version control.
-   [Python (Version 3.8)](https://www.python.org/downloads/release/python-386/): For running the code.
-   [Pipenv](https://pipenv-fork.readthedocs.io/en/latest/install.html): For easily managing virtual environments.

The following tools are **suggested**:

-   [VSCode](https://code.visualstudio.com/) or [PyCharm](https://www.jetbrains.com/pycharm/) ([Free License for Students](https://www.jetbrains.com/community/education/#students)): For an ideal development workspace.
-   [Docker](https://docs.docker.com/get-docker/): For containerization in production.

## Setting up and Knowing Your Development Workspace

Let's prepare an ideal workspace environment for us to code, test and deploy in.

### Access the Code Base

First, fork this repository (if you're not part of the HTV development team). Then, clone the fork (or this repository) locally:

```
git clone https://github.com/<<<github-account>>>/hack-the-back.git
```

### VSCode Workspace

Open up the cloned repository on VSCode. Now, you should notice a `.vscode/` folder in the root directory. This contains all the default configurations that sets up an ideal workspace for you. Learn more below.

#### Extensions

The `.vscode/extensions.json` file contains all the recommended extensions that should be installed on VSCode. These recommended extensions should've popped up on the bottom right corner of your screen. Install them if you can.

#### Settings

The `.vscode/settings.json` file contains all the workspace settings for VSCode. Currently, it's set up such that you can easily format and lint your code when you save, as well as test your code when you need to.

Whenever changing VSCode settings for yourself, please be wary of making changes to `.vscode/settings.json`. Always double check any changes you made before committing.

#### Launch

The `.vscode/launch.json` file configures VSCode for you so you can easily run and debug the development server from VSCode. Learn more about [debugging here](https://code.visualstudio.com/docs/editor/debugging).

### PyCharm Workspace

Open up the cloned repository on PyCharm.

_Any project-specific settings for PyCharm should not be committed to the main respository. This is why the `.idea/` folder is in `.gitignore`._

#### Setting Python Interpreter

Open _Preferences > Project: hack-the-back > Project Interpreter_. Then select "Python 3.8 (hack-the-back)". This will set the python interpreter to Python 3.8 with the virtual environment. If you couldn't find the project interpreter, maybe you should run `pipenv install` in the PyCharm terminal first.

#### Launch Configurations

Learn more about [adding configurations here](https://www.jetbrains.com/help/idea/run-debug-configuration.html), so that you can easily run and debug code like you would on VSCode.

## Run Development Server

### Initial Set Up

Follow the steps in order in the root of the project for the initial set up.

1. Set up virtual environment and install all dependencies (including dev dependencies)
    ```bash
    PIPENV_VENV_IN_PROJECT=1 pipenv install --dev
    ```
2. Enter the pipenv shell (enter virtual environment)
    ```bash
    pipenv shell
    ```
3. Generate a "SECRET_KEY" value
    ```bash
    # Enter the Django shell
    (hack-the-back) python manage.py shell
    >>> from django.core.management.utils import get_random_secret_key
    >>> print(get_random_secret_key())
    ```
4. Copy the random secret key that you just generated
5. Exit the Django shell
    ```bash
    exit()
    ```
6. Create a `.env` (environment variables) file in the root directory with the content below. Then save!
    ```
    SECRET_KEY=<<<paste-here>>>
    DEBUG=True
    ```
7. Restart the virtual environment such that the environment file is loaded into the virtual environment
    ```bash
    exit
    pipenv shell
    ```

### Run 'em

Now, it's time to run the development server! :metal:

To do so, run `python manage.py runserver` in a `pipenv shell` (where the environment file is loaded). Open up a browser and go to [http://127.0.0.1:8000/api/v1/graphql](http://127.0.0.1:8000/api/v1/graphql).

You can find a list of other [Django administrative tasks here](https://docs.djangoproject.com/en/3.1/ref/django-admin/).
