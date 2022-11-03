
# Introduction  

The clean-up phases are used to collect information from functional coverage monitors and scoreboards to see whether the coverage goal has been reached or the test case has passed. All the results are collected and reported in this phase, like for example the number of error’s during the simulation can be  reported. The cleanup phases will start once the run phases are completed. They are implemented as functions and work from the bottom to the top of the component hierarchy.  

![cleanuphases](https://user-images.githubusercontent.com/110398433/199475518-b6feb858-c77d-4e53-830b-91d960c9a31b.png)  

          Fig-1 Types of clean up phases.

## Cheat sheet of clean up phases  

**Sr No.** | **Arrays Types**         | **Description**                                                                   |  **Execution Approach**   | **Phase type** |
|---|------------------------------------------ | -----------------------------------------------------------------------------------|---------------- |-----|
1|[Extract phase](https://github.com/ShahidShann/Clean-up-phase/wiki/Clean-up-phases#extract-phase) | Extracts data and final state information from scoreboard and testbench components. | Bottom to Top | Function |   
2|[Check phase](https://github.com/ShahidShann/Clean-up-phase/wiki/Clean-up-phases#check-phase) | Checks DUT behavior and identity for any error that occurred during the execution of the testbench. | Bottom to Top | Function | 
3|[Report phase](https://github.com/ShahidShann/Clean-up-phase/wiki/Clean-up-phases#report-phase) | Used to display simulation results. It can also write results to the file.| Bottom to Top | Function |
4|[Final phase](https://github.com/ShahidShann/Clean-up-phase/wiki/Clean-up-phases#final-phase) |  Used to complete any outstanding actions that are yet to be completed in the testbench.| Bottom to Top | Function |  

          Table-1 Cheat Sheet   


## Extract phase

This phase is used to retrieve and process the information from functional coverage monitors and scoreboards. This phase may also calculate any statistical information that will be used by report phase.  

## Check phase  

This phase is used to check that the DUT behaved correctly and to identify any errors that may have occurred during the execution of the test bench.

## Report phase

This phase is used to display the results of the simulation or to write the results to file.  

## Final phase

Used to complete any outstanding actions(like closing files and terminate co-simulation engines) that are yet to be completed in the testbench.  



**Code snippet**:-  





**Output**:-  

![op_cl_ph](https://user-images.githubusercontent.com/110398433/199653238-4f0af344-1daf-484c-9806-3faf07263cb3.png)  

          Fig- Output of all clean up phases


**GitHub lab link**:-  
**Github Logfile link**:-   




