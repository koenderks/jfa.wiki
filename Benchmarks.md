# How to contribute a new benchmark to jfa

So you want to add a new benchmark, or unit test, to jfa? Great, your help on this open-source project is much appreciated. In this guide, we will go through the process of adding a benchmark to jfa step by step. You will learn how to fork the remote repository, create a local clone of this repository, change the underlying R code, and finally make a pull request to merge your changes. 

- [Forking the `jfa` repository](#forking-the-jfa-repository)
- [Keeping your fork synced via GitHub Desktop (recommended)](#keeping-your-fork-synced-via-github-desktop-recommended)
- [Keeping your fork synced via the Command line](#keeping-your-fork-synched-via-the-command-line)

## Forking the `jfa` repository
A fork is a copy of a repository. Forking a repository allows you to freely experiment with changes without affecting the original project. In order to make changes to `jfa` codebase, you must first fork the `jfa` repository. On GitHub, navigate to the [koenderks/jfa](https://github.com/koenderks/jfa) repository. In the top-right corner of the page, click Fork.

![image1](https://docs.github.com/assets/images/help/repository/fork_button.jpg)

## Keeping your fork synced via GitHub Desktop (recommended)

## Keeping your fork synced via the Command line
You might fork a project to propose changes to the upstream, or original, repository. In this case, it's good practice to regularly sync your fork with the upstream repository. To do this, you'll need to use Git on the command line. 

### Step 1: Set up Git
If you haven't yet, you should first [set up Git](https://docs.github.com/en/free-pro-team@latest/articles/set-up-git). Don't forget to set up [authentication to GitHub from Git](https://docs.github.com/en/free-pro-team@latest/articles/set-up-git#next-steps-authenticating-with-github-from-git) as well.

### Step 2: Create a local clone of your fork
Right now, you have a fork of the `jfa` repository, but you don't have the files in that repository on your computer. You must now create a clone of your fork locally on your computer. On GitHub, navigate to **your fork** of the `jfa` repository. Above the list of files, click **Code**.

![image2](https://docs.github.com/assets/images/help/repository/code-button.png)

To clone the repository using HTTPS, under "Clone with HTTPS", click the notepad icon. To clone the repository using an SSH key, including a certificate issued by your organization's SSH certificate authority, click **Use SSH**, then click the notepad icon. To clone a repository using GitHub CLI, click **Use GitHub CLI**, then click the notepad icon.

![image](https://docs.github.com/assets/images/help/repository/https-url-clone.png)

Next, open Git Bash. Change the current working directory to the location where you want the cloned directory. Type `git clone`, and then paste the URL you copied earlier. It will look like this, with your GitHub username instead of `YOUR-USERNAME`:

```
$ git clone https://github.com/YOUR-USERNAME/jfa
```

Press **Enter**. Your local clone will be created. 

```
$ git clone https://github.com/YOUR-USERNAME/jfa
> Cloning into `jfa`...
> remote: Counting objects: 10, done.
> remote: Compressing objects: 100% (8/8), done.
> remove: Total 10 (delta 1), reused 10 (delta 1)
> Unpacking objects: 100% (10/10), done.
```

Now you have a local copy of your fork of the Spoon-Knife repository.

### Step 3: Configure Git to sync your fork with the original `jfa` repository

When you fork the `jfa` project in order to propose changes to the original `jfa` repository, you can configure Git to pull changes from the original, or upstream, repository into the local clone of your fork.