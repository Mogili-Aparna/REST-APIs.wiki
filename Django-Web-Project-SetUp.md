### Setting Up a Django Project

setting up a Django project in a virtual environment using Pipenv and Visual Studio Code.

---

### Prerequisites
* Latest version of Python
* Visual Studio Code with necessary extensions
* Pipenv installed

---

### Setting Up the Project

1.  **Create a Project Directory:** Create a new directory for your project. Let's call it **LittleLemon**.

2.  **Install Django:** Navigate to the project directory in your terminal and run the following command to install Django and create a virtual environment:

    ```bash
    pipenv install django
    ```

3.  **Activate the Virtual Environment:** Activate the newly created virtual environment by running the command below. This will open a new shell session within the virtual environment.

    ```bash
    pipenv shell
    ```

4.  **Create the Django Project:** Use `django-admin` to create a new Django project within the current directory.

    ```bash
    django-admin startproject LittleLemon .
    ```

---

### Creating a Django App

1.  **Create the App:** With your project set up, you can now create a new Django app. In this example, we'll call it **LittleLemonAPI**. Run the following command:

    ```bash
    python manage.py startapp LittleLemonAPI
    ```

2.  **Run the Server:** To check if everything is working, run the Django development server.

    ```bash
    python manage.py runserver
    ```

    The server will run on port 8000 by default. You can access it at `http://127.0.0.1:8000`. To use a different port, specify it after the command, like so:
    ```bash
    python manage.py runserver 9000
    ```

---

### Configuring VS Code

1.  **Open the Project in VS Code:** Open your **LittleLemon** project directory in Visual Studio Code.

2.  **Select the Python Interpreter:** Access the Command Palette by pressing `Cmd + Shift + P` (on macOS) or `Ctrl + Shift + P` (on Windows/Linux). Type "Python: Select Interpreter" and choose the interpreter that Pipenv created for your project. This is a crucial step to ensure VS Code uses the correct virtual environment.

3.  **Open the Integrated Terminal:** Go to the `Terminal` menu and select `New Terminal`. VS Code will automatically activate the virtual environment for you. You will see the name of the virtual environment in the terminal prompt.

Now you can run all your Django commands, like `python manage.py runserver`, directly within the integrated terminal in VS Code without any issues. You can also open multiple terminal sessions as needed by clicking the plus `+` icon.


### Command Summary

| Command | Purpose |
| :--- | :--- |
| `pipenv install django` | Installs Django and creates a virtual environment for your project. |
| `pipenv shell` | Activates the virtual environment, opening a new shell session. |
| `django-admin startproject LittleLemon .` | Creates a new Django project in the current directory. |
| `python manage.py startapp LittleLemonAPI` | Creates a new Django app named `LittleLemonAPI`. |
| `python manage.py runserver` | Runs the Django development server, typically on port 8000. |

