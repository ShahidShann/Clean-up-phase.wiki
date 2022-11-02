
# Introduction  

The clean-up phases are used to collect information from functional coverage monitors and scoreboards to see whether the coverage goal has been reached or the test case has passed. All the results are collected and reported in this phase, like for example the number of error’s during the simulation can be  reported. The cleanup phases will start once the run phases are completed. They are implemented as functions and work from the bottom to the top of the component hierarchy.  

![cleanuphases](https://user-images.githubusercontent.com/110398433/199475518-b6feb858-c77d-4e53-830b-91d960c9a31b.png)  

          Fig-1 Types of clean up phases.

## Cheat sheet of clean up phases  

**Sr No.** | **Arrays Types**         | **Description**                                                                   |  **Execution Approach**   | **Phase type** |
|---|------------------------------------------ | -----------------------------------------------------------------------------------|---------------- |-----|
1|[Extract phase]() | Used to retrieve and process the information from functional coverage monitors and scoreboards. This phase may also calculate any statistical information that will be used by report phase. | Bottom to Top | Function |   
2|[Check phase]() | Checks DUT behavior and identity for any error that occurred during the execution of the testbench. | Bottom to Top | Function | 
3|[Report phase]() | Used to display simulation results. It can also write results to the file.| Bottom to Top | Function |
4|[Final phase]() |  Used to complete any outstanding actions that are yet to be completed in the testbench.| Bottom to Top | Function |  

          Table-1 Cheat Sheet 


