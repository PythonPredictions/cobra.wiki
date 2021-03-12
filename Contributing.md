General remarks
---------------
- Make sure to follow the *PEP 8* styleguide if you make any changes to cobra. 
- You should also write or modify unit test for your changes.
- We are using templates when submitting PR or Issue, please follow them
- Make sure you add Issue number with # to the commit message
- For versioning, we are following the rules of [semantic versioning](https://semver.org/)
- We are following [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

Contribution from outside of Python Prediction
----------------------------------------------

The preferred way to contribute to cobra is to fork the main repository on GitHub, then submit a "pull request" (PR). The first step is to get a local development copy by installing cobra from source through the following steps:

- Fork the `project repository <https://github.com/PythonPredictions/cobra>`_. For more details on how to fork a repository see `this guide <https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/fork-a-repo>`__
- Clone your fork of cobra's repo.
- Open a shell and navigate to the folder where this repo was cloned in.
- Once you are in the folder, execute ``pip install --editable .``.
- Create a *feature branch* to do your development.
- Once your are finished developing, you can create a *pull request* from your fork (see `this guide <https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork>`__ for detailed instructions).
- To avoid duplicating work, it is highly recommended that you search through the issue tracker and/or the PR list. If in doubt, you can always reach out to us through email (cobra@pythonpredictions.com)

Contribution from our team members
----------------------------------
- Pull latest version of development branch to your local repository
- Create a feature branch from the develop branch (follow the correct naming)
- Push your feature branch to the remove and request pull request (PR)
- PR has to have at least one reviewer. Once your PR has been approved, your work is done.



Release workflow
----------------
- Once we finish our milestone (has name of next release), we will create a release
- Before merging develop into master branch, it is recommended to first merge master into branch to avoid polluting master branch [1]
- After PR is approved, we tag the version as a release
- Automated CI pipeline will build and release the packgae on pip (To Be Done)

**Terminology**
* _GitHub Epics_ - groups together issues
* _GitHub Milestone_ - defines product milestone (sprint, big feature, release...)
* _GitHub Project_ - manages development process and people
* _GitHub Labels_ - labels for issues for easy categorization (bug, enhancement...)
* _GitHub Tags_ - way to tag certain commit as a release

Useful reading
* [Epics & Milestones](https://zenhub.medium.com/beginners-guide-to-using-epics-and-milestones-in-github-c0052bfa9de0)
* [Project vs Milestone](https://stackoverflow.com/questions/39591795/what-is-the-difference-relationship-between-github-projects-and-milestones)
* [GitHub Milestones](https://docs.github.com/en/github/managing-your-work-on-github/about-milestones)
* [GitHub Labels](https://docs.github.com/en/github/managing-your-work-on-github/managing-labels)
* [GitHub Tags](https://dev.to/neshaz/a-tutorial-for-tagging-releases-in-git-147e)

Sources
- [1] https://stackoverflow.com/questions/14168677/merge-development-branch-with-master