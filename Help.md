List of common technical issues/questions and their fix/answers.

## Frontend Docker Container not updating when changes are made

During the build process for the Docker image, the React app is bundled into a single file for distribution. The HTML, CSS and JS that is created from the build process is then served to the user through the express server found within the `server` directory of the frontend repo. This means that if running the frontend app using Docker, any changes made to the code will not be reflected in the app running in the Docker container.

For developing and testing frontend code changes actively, please use the frontend development server using `npm run dev` instead.

## What are Git Submodules?

Submodules allow you to keep a Git repository as a subdirectory of another Git repository. This is an ideal tool to use when you have a project composed of multiple repositories that you want to combine into a single project, such as using libraries or other dependencies that are developed and maintained separately. This allows us to introduce more services and dependencies into our project in a more scalable approach.

Submodules maintain their own identity – this repository only tracks a specific commit from the submodule’s repository. This means that the submodule's code isn’t directly included in the main project's repository, only a pointer to a specific commit in the submodule’s repository. This also helps to ensure that everyone working on the project is aligned with the same version of each submodule.

## Clone of URL into submodule path failed

This is likely a result of the URL being specified for the given submodule. In the `.gitmodules` file the url specified for the submodules are ssh urls, in accordance with security best practices. If you wish to change the URL to a http url, simply replace the given URL in the file.

```plaintext
[submodule "frontend"]
	path = frontend
	url = NEW_URL_HERE
```

To update the submodule with the new URL, run:

```sh
git submodule sync
git submodule update --init --recursive
```

## How do I update the submodules in this repo?

Since git submodules are tagged to a specific commit, a push to a submodule's repo will not automatically update the version being used here. Should we wish to update the commit hash being used for a submodule, we need to use `git checkout` to the specific branch/hash that we want to update to.

As an example, let's say there is a new stable version of the frontend repo, and I wish to update the submodule to this latest version. I can do the following sequence of steps to update its version in this repository.

```sh
cd frontend
git checkout desired-branch-or-commit
# OR git pull/push and make local changes here
```

To commit this change to the repository, go back to the root directory of this repo and run:

```sh
git add frontend
git commit -m 'Update frontend to latest version'
git push
```

This will push the changes to the repository, ensuring that everyone will now work with the updated version of the frontend repo.


## How do I access the database?

The port bindings for MySQL are 3307:3306, 3307 being our local machine's port and 3306 being the docker host's port. 
To access the database:
1. Through local port: 
```sh
mysql --host=127.0.0.1 --port=3307 -u<user> -p<password>
```
2. Through MySQL container: 
```sh
docker exec -it mysql-db bash 
mysql -u<user> -p<password>
```
Once entered, switch to `MFLG` database.
```sh
USE MFLG;
```

You are now in the Database.

