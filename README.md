# Lab 05 - Combinatorial Logic

In this lab, you’ve learned real world applications of digital logic, as well
as how to assemble your own Verilog modules. In addition, you’ve learned how
the constraints file maps your inputs and outputs to real pins on the FPGA.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Name
Fernando Luna Anaya
## Lab Summary
In this lab implemented two circuits in which the output of one circuit is the input for "A" in the second circuit. 
## Lab Questions

### 1 - Explain the role of the Top Level file.
The top level file acts as the manager of the design. It can intantiate the other modules and in this lab it created "wires" to connect the output of circuit A into the input of circuit B.
### 2 - Explain the function of the Constraints file.
The constraints file acts a bridge between verilog and the physical basys board. It tells the compiler which switch is connected to which pins which allows the software to turn switches on and turn the leds on.
### 3 - Was the selection of Minterm and Maxterm correct for each circuit? What would you have chosen?
Both selections were correct as either method will get you the same solution. But in the circuit A using minterms would have been more efficient as there were 4 1's and 12 0's. As for circuit B there were 8 of each so either wouldve been fine. I would have chosen minterms for both to keep the same format and be more effecient in the case of circuit A.
