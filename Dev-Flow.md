dev url: https://homefix-dev.herokuapp.com/ 

### 1 Fork the repository into the individual repository.

- Click `Fork` at the right top corner of the page. Then it will show up in your individual repository.

- Clone it into the local machine `git clone git@github.com: <your github username>/S2022-Team-4-repo.git`

- Check your branch `git branch -a`

### 2 Set up upstream

- `git remote add upstream https://github.com/gcivil-nyu-org/S2022-Team-4-repo.git`

- `git remote -v`

```
origin	git@github.com:hazenoeasy/S2022-Team-4-repo.git (fetch)
origin	git@github.com:hazenoeasy/S2022-Team-4-repo.git (push)
upstream	https://github.com/gcivil-nyu-org/S2022-Team-4-repo.git (fetch)
upstream	https://github.com/gcivil-nyu-org/S2022-Team-4-repo.git (push)
```

### 3 Update fork code

To make your code up-to-date with Source Repository, run&#x20; 

`git fetch upstream`

&#x20;It will pull the latest code into the upstream branch.

Run `git branch -a` to make sure you are at the `develop` branch.

Then run  `git merge upstream/develop`

### 3 Develop in local machine

- `pip3 install virtualenv`. 

- `virtualenv  venv`

- **Mac** `source venv/bin/activate` 
- **Windows** `venv\Scripts\activate`

- `pip install -r requirements.txt`

- install pre-comment tool `pip install pre-commit`

- install pre-comment hooks. `pre-commit install`. Now it will run black and check flask8 everytime you commit.


Then you have installed the virtual environment!

Now you can develop your code!

- `cd home_fix`

- `python manage.py runserver`

### 4 Format code

Before pushing code to the git repository, we need to format our code style.

- `pip install black` to install the black format tool.

- Run `black .` at the root directory.

If you don't want git to track some files, add file name in the `.gitignore` file.

### 5 Push to the individual repository.

- `git add .`

- `git commit -m " "`

- `git push -u origin develop`

- `https://www.theserverside.com/video/Follow-these-git-commit-message-guidelines`

- Standard for commit messages. e.x. `docs: add develop flows to the wiki`.

### 6 Create a pull request

- Click `Contribute` in your individual repository Github page.
 
- Choose `Open pull request`

![](<https://github.com/hazenoeasy/Gitbook-SDE/blob/master/.gitbook/assets/Screen Shot 2022-02-26 at 1.04.39 PM.png>)

Connect Issues

![](<https://github.com/hazenoeasy/Gitbook-SDE/blob/master/.gitbook/assets/Screen Shot 2022-02-26 at 1.21.00 PM.png>)

### 7 Peer Review

Check `Pull requests` in the Source Repository, if there is no conflict, click merge pull request.

![](<https://github.com/hazenoeasy/Gitbook-SDE/blob/master/.gitbook/assets/Screen Shot 2022-02-26 at 1.21.24 PM.png>)

Rewrite the commit message, add \` close #{issue number}\`, the github bot would detect this issue, and automatically close it.&#x20;

![](<https://github.com/hazenoeasy/Gitbook-SDE/blob/master/.gitbook/assets/Screen Shot 2022-02-26 at 1.21.41 PM.png>)

![](<https://github.com/hazenoeasy/Gitbook-SDE/blob/master/.gitbook/assets/Screen Shot 2022-02-26 at 1.22.12 PM.png>)