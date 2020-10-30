# How to contribute a new method to jfa

So you want to add a new statistical method to jfa? Great, your help on this open-source project is much appreciated. If you do not have a fork and a clone of the `jfa` repository, please read the Wiki page on [setting up the `jfa` repository](https://github.com/koenderks/jfa/wiki/Setup). In this guide, we will go through the process of adding a benchmark to jfa step by step. You will learn where to change the underlying R code and how to make a pull request to merge your changes.

- [Step 1: Create a new method in `helpers.R`](#step-1-create-a-new-method-in-helpersr)
- [Step 2: Add the new method to the `evaluation()` function](#step-2-add-the-new-method-to-the-evaluation-function)
- [Step 3: Creating a unit test for your method](#step-3-creating-a-unit-test-for-your-method)
- [Step 4: Making a pull request](#step-4-making-a-pull-request)

## Step 1: Create a new method in `helpers.R`
Navigate to your local clone of the jfa repository. You should see a folder `R` in there. In this folder is a file `helpers.R` that contains most of the existing methods in `jfa`.

## Step 2: Add the new method to the `evaluation()` function

## Step 3: Creating a unit test for your method
Each new method requires a benchmark so that it can regularly be tested for inconsistencies and errors. Check out [how to contribute a new benchmark to jfa](https://github.com/koenderks/jfa/wiki/Benchmarks) for a guide on how to add a unit test that checks your method.

## Step 4: Making a pull request
When the benchmark of the new method has passed the tests, you may commit and push your changes to your version of the `jfa` repository. Next, you can open a new pull request to merge your changes into the `development` branch of [koenderks/jfa](https://github.com/koenderks/jfa). First, navigate to the [koenderks/jfa](https://github.com/koenderks/jfa) repository on GitHub. There, go to the **Pull request** tab. Click on **New pull request**, select **Compare across forks**, and select the branch that contains your added benchmark. 

![image](https://user-images.githubusercontent.com/25059399/97697271-10e16680-1aa7-11eb-8c53-683a9b6b07b7.PNG)

Click on **Create pull request** to create the pull request. You are now finished adding the method. Keep an eye on the status and conversation in the pull request to see if any changes are requested by the maintainer.