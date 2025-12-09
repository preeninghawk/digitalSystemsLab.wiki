Welcome to the digitalSystemsLab wiki!


## Testbenching


### 1. Memory Module
For Design sources, include : 
* `simpleMemory.v`

Simulation sources, include:
* `tb_MEM16x8`

Disable all others.

**result:**
<img width="1031" height="345" alt="image" src="https://github.com/user-attachments/assets/e4efc081-fe47-4da3-aac7-14ed3434d50e" />

**test log**
see `/testbench/result1205/tb_result_MEM16x8.txt`


### 2. Input Module
Design source:
* `InputModule.v`

Simulation source:
* `tb_InputModule.v`

Disable all other modules.


### 3. computation module
Design source:
* `ComputeModule.v`
* `InputModule.v`
* `simpleMemory.v`

Simulation source:
* `tb_compute.v`

Disable all other modules.

**Result**

<img width="957" height="383" alt="image" src="https://github.com/user-attachments/assets/f4cc1734-683c-409b-910f-4698fdf78e8d" />

**test log**
see `/testbench/result1205/tb_result_compute.txt`