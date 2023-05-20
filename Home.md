Welcome to the AutoPlots wiki!
AutoPlots exists because I'm looking for the easiest way to deliver the best possible plots. I hook into echarts4r because it connects to Echarts which is my favorite javascript plotting library. The plots are beautiful, dynamic, and fully customizable. The trick is enabling users to customize in the easiest way possible, which is the goal of this package. 

There is a package manual in the vignette folder, which displays all functions that are exported in AutoPlots. 

# Contribution Guidance
Contributions are always welcome. Below are some guiding thoughts for helping to contribute. If you can think of more feel free to update this comment. 

Areas of contribution
* Adding new Plot Types: https://echarts.apache.org/en/option.html#series Check out this link for new plot ideas
* Enhancing Existing Plot Types: https://echarts.apache.org/en/option.html Check out this link for ideas for adding new parameters that enable additional customization options. 
* Code generation: would people want to run an automated function and also have source code returned? Code return is interesting because there is a data wrangling component and a plotting component. Perhaps one would want to customize the data wrangling or plotting component and getting the source code could help in that next step. 
* Bug fixes
* Parameter Definitions: Let's make them more descriptive for ease of use. Also, lets add coded examples. There is a function in the package called, "FakeDataGenerator()" that you can use for mock data to demonstrate usage. 

##### Getting Started 