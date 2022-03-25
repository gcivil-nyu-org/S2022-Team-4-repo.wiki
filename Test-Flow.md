1. collect staticfiles `python manage.py collectstatic --noinput`

2. create a tests fold in the sub-app.

3. create a test file `test_xxx.py`

4. write unit test cases.

5. set sub_app as the target, run coverage, like `coverage run --source=users manage.py test` 

6. check test results and fix bugs.

6. run `coverage html`, it will generate a fold `htmlcov`.

7. open `index.html`