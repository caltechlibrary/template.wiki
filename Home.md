Create a new repository using the template
-------------------------------------------

1. Please follow the steps in [this GitHub page](https://help.github.com/en/articles/creating-a-repository-from-a-template) to create a new GitHub repository from this template repository.
1. Modify the `README.md` file as needed for your project.
1. Delete the original `codemeta.json`, copy `codemeta-TEMPLATE.json` to `codemeta.json`, and fill out as needed.
1. Change the URL for the issue tracker in the file `.github/SECURITY.md` to point to your repo's issue tracker.
1. Change the URL for the issue tracker in the file `CONTRIBUTING.md` to point to your repo's issue tracker.
1. Change the URL for the issue tracker in the file `SUPPORT.md` to point to your repo's issue tracker.
1. If the repo will not use Python, remove the file `INSTALL-Python3.md`.
1. If the repo will not involve Elasticsearch, remove the file `INSTALL-Elasticsearch.md`.
1. Go to the _Settings_ tab for the repository, select _Community Standards_ from the left-hand sidebar, and click the **Enable** button for "Repository admins accept content reports".
1. Go to the _Security_ tab for the repository and click the button **Enable vulnerability reporting** next to "Private vulnerability reporting". Also enable any other features that may be appropriate, such as code scanning and secret scanning.
1. Set up an [issue template](https://help.github.com/en/articles/creating-issue-templates-for-your-repository) and optionally a [pull request template](https://help.github.com/en/articles/creating-a-pull-request-template-for-your-repository).

Tips for maintaining your repository
------------------------------------

* When you make new releases, write a summary of the changes in `CHANGES.md`, and update `codemeta.json`.
