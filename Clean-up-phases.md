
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

**Code snippet**:-  
```
virtual function void extract_phase (uvm_phase phase);
   super.extract_phase(phase);
   `uvm_info("extract",$sformatf("All values of y in queue q are %0p",q),UVM_LOW)
   
endfunction
``` 

## Check phase  

This phase is used to check that the DUT behaved correctly and to identify any errors that may have occurred during the execution of the test bench.  

**Code snippet **:-  
```
virtual function void check_phase(uvm_phase phase);

   super.check_phase(phase);
   if(count_for_randomization == req.value)
      `uvm_info("check","All randomized values recieved",UVM_LOW)
   else
      `uvm_info("check","Some randomized values are missing",UVM_LOW)

endfunction
```      

## Report phase

This phase is used to display the results of the simulation or to write the results to file.  

**Code snippet**:-  
```
virtual function void report_phase(uvm_phase phase);

   super.report_phase(phase);
   file = $fopen("report_for_driver","w");
   $fdisplay(file,"Total no of randomizations happend are %0d",count_for_randomization);
   $fdisplay(file,"All randomized values of a are %0d",req.a);
   $fdisplay(file,"All randomized values of b are %0d",req.b);
   $fdisplay(file,"Outputs of y are %0p",q);
   $fclose(file);

endfunction
```  

## Final phase

Used to complete any outstanding actions(like closing files and terminate co-simulation engines) that are yet to be completed in the testbench.  

**Code snippet**:-  
```
virtual function void final_phase(uvm_phase phase);
    	
   super.final_phase(phase);
   `uvm_info("final","final phase is working",UVM_LOW)
    
endfunction  
```

## Example  

**Code snippet**:-  
``` 
`include "uvm_macros.svh"
import uvm_pkg::*;

class seq_item extends uvm_sequence_item;
   rand bit [2:0] a;
   rand bit [2:0] b;
   bit [3:0] y;
   int value = 5;
  
   function new (string name = "seq_item");
      super.new(name);
   endfunction
    
   `uvm_object_utils_begin(seq_item)
   `uvm_field_int(a,UVM_DEFAULT)
   `uvm_field_int(b,UVM_DEFAULT)
   `uvm_field_int(y,UVM_DEFAULT)
   `uvm_object_utils_end

endclass:seq_item


class seq extends uvm_sequence#(seq_item);
   `uvm_object_utils(seq);
   seq_item st;
  	
   function new(string name = "seq");
      super.new(name);
   endfunction
  
   virtual task body();
      st = seq_item::type_id::create("seq_item");
      `uvm_info(get_type_name(), "Randomizing the values", UVM_MEDIUM)
      repeat(st.value)
      begin
         `uvm_do(st);
      end 
      `uvm_info(get_type_name(), "Randomization done", UVM_MEDIUM)      
   endtask:body
  
endclass:seq


class sequencer extends uvm_sequencer #(seq_item);

   `uvm_component_utils(sequencer)
    
   function new(string name = "sequencer", uvm_component parent=null);
      super.new(name, parent);
   endfunction
           
endclass


class driver extends uvm_driver#(seq_item);
   `uvm_component_utils(driver)
   seq_item st1;
   int q[$];
   int count_for_randomization;
   int file;
  
   function new(string name = "driver", uvm_component parent=null);
      super.new(name,parent);
   endfunction
  
//build phase
   virtual function void build_phase(uvm_phase phase);
      super.build_phase(phase);
      req = seq_item::type_id::create("seq_item");
   endfunction
    
//run phase
   virtual task run_phase(uvm_phase phase);
      super.run_phase(phase);
      forever
      begin
         seq_item_port.get_next_item(req);
         `uvm_info(get_type_name(),$sformatf(" value of a:%0d , b:%0d" ,req.a,req.b),UVM_LOW)
         count_for_randomization++;
         req.y = (req.a)+(req.b);
         q.push_back(req.y);
         `uvm_info(get_type_name(),$sformatf(" value of y:%0d" ,req.y),UVM_LOW)
seq_item_port.item_done();
end
endtask
              
//Extract phase
              
   virtual function void extract_phase (uvm_phase phase);
      
      super.extract_phase(phase);
      `uvm_info("extract",$sformatf("All values of y in queue q are %0p",q),UVM_LOW)

endfunction
  
//check phase
  
   virtual function void check_phase(uvm_phase phase);

      super.check_phase(phase);
      if(count_for_randomization == req.value)
         `uvm_info("check","All randomized values recieved",UVM_LOW)
      else
         `uvm_info("check","Some randomized values are missing",UVM_LOW)
   endfunction
      
//report phase
      
   virtual function void report_phase(uvm_phase phase);
   
      super.report_phase(phase);
      file = $fopen("report_for_driver","w");
      $fdisplay(file,"Total no of randomizations happend are %0d",count_for_randomization);
      $fdisplay(file,"All randomized values of a are %0d",req.a);
      $fdisplay(file,"All randomized values of b are %0d",req.b);
      $fdisplay(file,"Outputs of y are %0p",q);
      $fclose(file);

   endfunction
      
// final phase
      
   virtual function void final_phase(uvm_phase phase);

      super.final_phase(phase);
      `uvm_info("final","final phase is working",UVM_LOW)
   endfunction
  
endclass      


class agent extends uvm_agent;

   `uvm_component_utils(agent)
   sequencer s;
   driver d;
  
   function new(string name = "agent", uvm_component parent=null);
      super.new(name,parent);  	
   endfunction
  
//build phase

   virtual function void build_phase(uvm_phase phase);

      super.build_phase(phase);
      s = sequencer::type_id::create("sequencer",this);
      d = driver::type_id::create("driver",this);
   endfunction
  
//connect phase 
   function void connect_phase(uvm_phase phase); 
      
      super.connect_phase(phase);
      d.seq_item_port.connect(s.seq_item_export);
   endfunction

endclass
  
class test extends uvm_test;

   `uvm_component_utils(test);
   seq se;
   agent a;

   function new(string name = "test", uvm_component parent=null) 	
      super.new(name,parent);
   endfunction
  
//build phase
   virtual function void build_phase(uvm_phase phase);

      super.build_phase(phase);
      se = seq::type_id::create("seq");
      a = agent::type_id::create("agent",this);

   endfunction
  
//run phase
   virtual task run_phase(uvm_phase phase);

      super.run_phase(phase);
      phase.raise_objection(this);
      se.start(a.s);
      phase.drop_objection(this);
   endtask
              
endclass
  
module top;

   initial begin
      run_test("test");
   end

endmodule
```  
  
  
  
  
  
   





**Output**:-  

![op_cl_ph](https://user-images.githubusercontent.com/110398433/199653238-4f0af344-1daf-484c-9806-3faf07263cb3.png)  

          Fig- Output of all clean up phases


**GitHub lab link**:-  
**Github Logfile link**:-   




