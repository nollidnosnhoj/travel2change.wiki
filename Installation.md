# Quick Start

1. Create a folder for the project somewhere on your computer. 
2. Fork the repository into the folder. [Refer to this article. ](https://help.github.com/articles/fork-a-repo/)
3. Create a new branch 'develop' `git checkout -b origin/develop`
4. In the terminal, create a virtual environment in that project folder. `python -m venv env`. This will create a env folder for your virtual environment.
5. Upgrade pip `python -m pip install --upgrade pip`
6. Navigate to the src folder. `cd src`
7. Install all the packages and dependencies. `python -m pip install -r requirements`
8. Migrate. `python manage.py migrate`
9. Create superuser `python manage.py createsuperuser`
10. Run server `python manage.py runserver`

- If you are working on a new task, create a branch off of the develop branch.

### Reference

https://help.github.com/articles/fork-a-repo/

https://medium.com/@immily/sampe-of-git-workflow-for-small-team-6d5836b9b7ce