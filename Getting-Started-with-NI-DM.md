## Collaborating with GitHub

The NIDASH Data Model Working Group uses GitHub to coordinate the development of specifications that define aspects of data sharing and derived data using provenance information. Git can be a little challenging at first, but it is worth learning because of the many benefits it provides. 

This tutorial simply documents a few common things you will want to do to keep your repository up to date.

### Forking the NI-DM Repository

In order to contribute to NI-MD, first "fork" a copy of the repository into your own account. Any work that you do will be on your own personal copy of the repository. Any changes you want to contribute can be submitted in the form of a [Pull Request](https://help.github.com/articles/using-pull-requests). 

To fork NI-DM, visit https://github.com/ni-/ni-dm and login. Then click the "Fork" button in the top right of the github webpage. GitHub will show you a brief animation while this process takes place before you are redirected to your personal copy of the repository.

### Cloning the repository

To get started with a copy of the NI-DM repository you will want to create a clone, which creates a local version of the repository.

    git clone https://github.com/<your-github-username>/ni-dm.git

### Adding the "Upstream" Repository

    git remote add https://github.com/ni-/ni-dm.git

### Pulling in Changes

    git fetch upstream
    git merge master upstream/master


