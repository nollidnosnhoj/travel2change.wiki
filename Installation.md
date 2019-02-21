
# Quick Start

1. In your terminal (or command prompt), navigate to the folder you want to place your project. 
- I have mine at `c:\Development\`

2. Clone the repository: `git clone https://github.com/nollidnosnhoj/travel2change.git`. 
- This will clone the repository. Now in the folder, there should be a `travel2change` folder.

3. Navigate inside the travel2change folder, using your terminal: `cd travel2change`

4. Make sure you have Python 3.6 installed. 

5. Create a virtual environment. 
- If you have Python 3, you can create a virtual environment using `python -m venv env`. 
- **env** is the name of the virtual environment. For Mac/Linux users, replace `python` with `python3`.
- If using venv does not work, you can install virtualenv. [More information here](https://tutorial.djangogirls.org/en/django_installation/). 
6. Activate your virtual environment. 
- Make sure you're in your travel2change folder.
- Windows: `env\scripts\activate`
- Mac/Linux: `source env/bin/activate`. Sometimes, source will not work. If not, use this: `.myvenv/bin/activate`.
- You'll know you activate the virtual environment if the left of your command line has the virtual environment name surrounded by parentheses. `(env)`
7. (Optional) Upgrade your pip. 
- Windows: `python -m pip install --upgrade pip`
- Mac/Linux: `python3 -m pip install --upgrade pip`
8. Install all the packages and its dependencies.
- `python -m install -r requirements.txt`.
- Mac and Linux users may need to use `python3` instead of `python`
- If successful, the terminal should display that you're are downloading packages.
9. After install all the dependencies, you should be able to runserver.
- `python manage.py runserver` 
10. (Optional) You may need to create a new createsuperuser to create an account with superuser status.
- `python manage.py createsuperuser`
- Input your email address, first and last name, and password.
11. (Optional) If you want, you can remove the `project.db` file to start fresh. However, you will need to migrate your project. 
- `python manage.py migrate`.

If you have any questions, create an issue on this Github repo, or ask me on Slack. I'll try to answer. Make sure you take a screenshot of any errors, or post a pastebin link.

**References**
https://tutorial.djangogirls.org/en/django_installation/