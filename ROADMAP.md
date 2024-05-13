# ROADMAP
This wiki page is the general roadmap that shows where we're going with the application. It should help clarify things, and help us avoid making conflicting changes that need to be resolved when we're coding (if we're all on the same page).

## Input validation
The current input validation was a more readable version of what existed when we joined the project. The quotations below show how the rules for each input widget may be the same, or there may be rules in addition to the rules common to every model, or a rule might have a different value depending on a particular model selection.

(The widget names/ids are on the left side of the equality, and these have been made non-specific to a particular model by removing the model name/type suffix. Keep reading to understand why.)

**Additional rule(s) only**
```r
    `SIR-Stochastic` = list(
      stochasticModelVariableNumberOfReplicates = c(sv_integer(), sv_between(0, 100, c(FALSE, TRUE))),
      beta        = c(sv_between(0, 1)),
      gamma       = c(sv_between(0, 5)),
      population  = c(sv_gt(0)),
      susceptible = c(sv_gt(0)),
      infected    = c(sv_gte(0)),
      recovered   = c(sv_gte(0))
    ),

    SIR = list(
      beta        = c(sv_between(0, 1)),
      gamma       = c(sv_between(0, 5)),
      population  = c(sv_gt(0)),
      susceptible = c(sv_gt(0)),
      infected    = c(sv_gte(0)),
      recovered   = c(sv_gte(0))
    ),
```

**Different acceptable parameter ranges**
```r
    SIRD = list(
      beta        = c(sv_between(0, 0.5)),
      gamma       = c(sv_between(0, 0.5)),
      delta       = c(sv_between(0, 0.5)),
      population  = c(sv_gt(0)),
      susceptible = c(sv_gt(0)),
      infected    = c(sv_gte(0)),
      recovered   = c(sv_gte(0)),
      dead        = c(sv_gte(0))
    ),

    SEIR = list(
      beta        = c(sv_between(0, 1)),
      gamma       = c(sv_between(0, 3)),
      sigma       = c(sv_between(0, 0.5)),
      population  = c(sv_gt(0)),
      susceptible = c(sv_gt(0)),
      exposed     = c(sv_gte(0)),
      infected    = c(sv_gte(0)),
      recovered   = c(sv_gte(0))
    ),
```

The input widgets are reduced in number in the present UI code (as of 2024-05-13). There is only one $\beta$ widget, only one $\gamma$ widget, and so on. When a user chooses a particular model (whether a pre-defined model taking parameter and variable values from the literature or manually specifying these values) _the rules may or may not change_, as previously stated.

I am refactoring this topic within the server and UI to make several changes.

* Widget descriptions are specific to the model type
  * SI- model types
    * $\beta\ \text{the rate of becoming infectious}$
    * $\gamma\ \text{the rate of recovery}$
  * SE- model types
    * $\beta\ \text{the rate of becoming exposed}$
    * $\gamma\ \text{the rate of becoming infectious}$
* Validated widget inputs are specific to the model type


## Spreadsheet usage with Google Sheets
At the moment we have a spreadsheet which houses and organizes the parameter and variable values which we will use when the user wants to used published models rather than specifying their own.

What we require is code to work with _Excel_ files, which we'll export from Google Sheets and include in the repository for simplicity.

The "excel" topic in the codebase will work with the XLSX file and work with is as a tibble. When importing the data we need to convert the individual sheets into groups in the tibble, since the headers _should be the same in every sheet._