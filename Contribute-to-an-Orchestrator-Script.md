All ReverseDSC Orchestrator Scripts are open source projects and are open to contribution from the community. In order to contribute to the various projects, you are expected to have some basic level of knowledge in how GitHub works. This wiki page aims at simplifying the process of contributing back to an Orchestrator script by providing you with a step-by-step process. 

***
1. **Fork the base repository**
* Navigate to the main repository page of the Orchestrator Script you wish to contribute to (e.g. https://GitHub.com/Microsoft/SQLServerDSC.Reverse);

* In the top right corner of the page, click on the **Fork** button; ![Fork button in GitHub](https://i0.wp.com/nikcharlebois.com/wp-content/uploads/2017/10/Fork.png)

* A dialog box asking you to select the account to fork the repository will appear. Select you account from the list. ![Select Account to fork under](https://i2.wp.com/nikcharlebois.com/wp-content/uploads/2017/10/personna.png)

* The forking process should only take a few seconds. While the forking is in progress you will see the following screen. ![Forking progress](https://i1.wp.com/nikcharlebois.com/wp-content/uploads/2017/10/Forking.png)

* Once completed, you have now a completely forked repository, meaning you have an exact replica of the main repository, under you own GitHub account. The changes you will be working on, will be done in this new forked repository. Once you are satisfied with your changes, they can be submitted back to the owners of the main Orchestrator Script repository via what we call a **Pull Request** (covered later in this post).

2. **Create a Feature Branch**

* Creating a Fork is the equivalent of creating a separate workspace for you to start working on your changes. What we need to do now, is create a new Branch inside that Fork. Think of a branch as being a project within your workspace. Every feature or issue you work on should be in its own branch. By default, when you forked the main repository, you created a copy of the **Master** repository from the main repository, inside your fork. Every branch you create in your fork, will essentially be a copy of that Forked Master branch. Let's put all this in context:
    
          **Main Repository**                             **Forked Repository**
                 Branches:                                      Branches:
                     - Master                                         - Master
                                                                           --> Feature 1
                                                                           --> Feature 2
                                                                           --> ...

In the example above, Feature 1 and Feature 2 are both branches that were created from the Master branch of the Forked Repository. In order to submit the changes in Feature 1 back into the Main Repository, you will need to first create a Pull Request to have Feature 1 merged back into the Master branch of your Forked Repository, and then once done, create yet another Pull Request to merge the Forked Repository's Master branch (which now includes the changes for Feature 1) back in the Main Repository's Master branch.

* To create a branch, navigate to the main page of your Forked Repository, and click on the **Branch** button. ![Branch button](https://i1.wp.com/nikcharlebois.com/wp-content/uploads/2017/10/Branch.png)

* The next step is not intuitive, but to create a new branch, simply start typing the name of the new branch you wish to create and press enter.![Create a new GitHub Branch](https://i2.wp.com/nikcharlebois.com/wp-content/uploads/2017/10/createbranch.png)

* This will automatically create the branch inside your Forked Repository. In order to validate that you are currently viewing file from the branch you just created, you should now see the Branch button listing the newly created branch on the Forked Repository's home page.![New Branch in GitHub](https://i2.wp.com/nikcharlebois.com/wp-content/uploads/2017/10/Branch1.png)

3. Cloning the Newly Created Branch
* In GitHub, cloning is the process of "downloading" the content of a branch onto your local machine for editing. My recommendation here will be to download and install the GitHub client for Windows https://desktop.github.com/. It just makes thing a lot easier than having to deal with the console Git client (or even the VSCode built-in tools for that matter).