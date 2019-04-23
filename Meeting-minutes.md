# 4/23/2019

To do:

- We have access to singularity 2.6.0 on Agave, need to figure out how to go from a Docker image to a singularity image now to run the sensitivity analysis.
- Look into internationalization for the Shiny app
- build megadapt slide for CASCADE lightning talk on Friday
- collaborate on methods paper, Andres has an outline and some text already on it (throw up on Google Docs or elsewhere so we can start working together?)


# 2/12/2019

Attendees: Sean (from Seattle), Michael (from Germany), Calvin, Christine, Cindy, Manuela, Andres, Allen

## Megadapt project

- final outcome this semester: a full package of the empirical model with data 
- Manuela has first draft of sensitivity analysis done, generates hypercube with 4 parameters that tests the sensitivity of each parameter (quasi monte carlo ?) relative to the outcome variable of interest. Which outcome variable to pin the sensitivity analysis to? Andres suggests scarcity & flooding
- vulnerability is an index that takes the ratio between the sensitivity * exposure / census block income
- What is the purpose of the sensitivity analysis? Work with Luis.

TODO: get the sensitivity analysis running on ASU HPC since it's fairly time consuming