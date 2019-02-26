## Q: How to upgrade pip packages?

You may need to upgrade packages (like Django) in case of security fixes.

First, make sure you activate your virtual environment! Please refer to the Installation page.

`python -m pip install --upgrade package-name` 

OR

`python3 -m pip install --upgrade package-name` _(Use this if you're using Mac or Linux)_

- Replace `package-name` with the name of the package, like `django`

- Doing this will attempt to upgrade the package.

After upgrading the package, make sure you update the `requirements.txt` file by:

`pip freeze > requirements.txt` Make sure you in the folder where the requirements.txt is located.

Afterwards, make sure you notify others.