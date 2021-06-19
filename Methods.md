# How to add a new method to jfa

So you want to add a new statistical method to `jfa`? Great, your help on this open-source project is much appreciated. First, if you do not have a fork and a clone of the `jfa` repository, please read the Wiki page on [setting up the `jfa` repository](https://github.com/koenderks/jfa/wiki/Setup). In this guide, we will go through the process of adding a new method to `jfa` step by step. You will learn where to change the underlying `R` code and how to make a pull request to merge your changes.

- [Step 1: Create a new method in `methods.R`](#step-1-create-a-new-method-in-methodsr)
- [Step 2: Add the new method to the `evaluation()` function](#step-2-add-the-new-method-to-the-evaluation-function)
- [Step 3: Creating a unit test for your method](#step-3-creating-a-unit-test-for-your-method)
- [Step 4: Making a pull request](#step-4-making-a-pull-request)

## Step 1: Create a new method in `methods.R`
Navigate to your local clone of the jfa repository. You should see a folder `R` in there. In this folder is a file `methods.R` that contains most of the existing methods in `jfa`.

As possible input options for your new method, you have (among others) access to:
- `confidence`: A numeric value between 0 and 1 specifying the confidence used.
- `n`: An integer larger than 0 specifying sample size used.
- `bv`: A numeric vector of book values of length `n`.
- `av`: A numeric vector of audit values of length `n`.
- `taints`: A numeric vector of taints of length `n`.
- `N`: An integer larger than 0 specifying the population size.

For example, check out the function `.rohrbachBound()` that calculates Rohrbach's augmented variance estimator.

````
.rohrbachBound <- function(taints, confidence, n, N = NULL, rohrbachDelta){
	                      if(is.null(N))
	                           stop("Rohrbach's bound requires that you specify the population size N")
	                      w 			<- 1 - taints
	                      mu 			<- mean(taints)
	                      vars 			<- sum(w^2)/n - (2-(rohrbachDelta/n)) * ((1/2) * ((sum(w^2)/n) - stats::var(w)))
	                      result 			<- list()
	                      result[["confBound"]] 	<- mu + stats::qnorm(p = confidence) * sqrt((1-(n/N)) * (vars/n))
	                      result[["mle"]] 		<- sum(taints) / n
	                      result[["precision"]] 	<- result[["confBound"]] - result[["mle"]]
	                      return(result)
                           }
````

As you can see, the function takes `taints`, `confidence`, `n`, `N`, and `rohrbachDelta` as input arguments, performs some calculations, and then returns a returns a `result` object. It is essential that this `result` object contains at least the three following entries: `confBound` (the upper bound), `mle` (the most likely error), and `precision` (the precision; usually the upper bound minus the most likely error). 

## Step 2: Add the new method to the `evaluation()` function
Now you are ready to add your method to `jfa`. Navigate to the file `evaluation.R` and locate the following piece of code: 

````
# Add new methods here
#
# out       <- .functionFromHelpersFile()
# bound     <- out[["bound"]]
# mle       <- out[["mle"]]
# precision <- out[["precision"]]
```` 

Comment out the code and replace `.functionFromMethodsFile()` with the function that calls your new method. The `evaluation()` function should handle the rest by saving the appropriate results in the following code. Test your method carefully by calling the `evaluation()`, `print.jfaEvaluation()`, and `plot.jfaEvaluation()` functions.

## Step 3: Creating a unit test for your method
Each new method requires a benchmark so that it can regularly be tested for inconsistencies and errors. Check out [how to contribute a new benchmark to jfa](https://github.com/koenderks/jfa/wiki/Benchmarks) for a guide on how to add a unit test that checks your method.

## Step 4: Making a pull request
When the benchmark of the new method has passed the tests, you may commit and push your changes to your version of the `jfa` repository. Next, you can open a new pull request to merge your changes into the `development` branch of [koenderks/jfa](https://github.com/koenderks/jfa). First, navigate to the [koenderks/jfa](https://github.com/koenderks/jfa) repository on GitHub. There, go to the **Pull request** tab. Click on **New pull request**.

![image](https://user-images.githubusercontent.com/25059399/97697271-10e16680-1aa7-11eb-8c53-683a9b6b07b7.PNG)

Select **Compare across forks**, and select the branch that contains your added benchmark. 

![image](https://user-images.githubusercontent.com/25059399/97704322-7d159780-1ab2-11eb-9b11-e7092d9a2c27.PNG)

Click on **Create pull request** to create the pull request. You are now finished adding the method. Keep an eye on the status and conversation in the pull request to see if any changes are requested by the maintainer.