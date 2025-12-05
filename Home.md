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


> 
> Starting MEM16x8 Memory Tests
> 

> Test 1: Writing to all 16 addresses...
>   Writing ADDR=0, DATA=0
>   Writing ADDR=1, DATA=17
>   Writing ADDR=2, DATA=34
>   Writing ADDR=3, DATA=51
>   Writing ADDR=4, DATA=68
>   Writing ADDR=5, DATA=85
>   Writing ADDR=6, DATA=102
>   Writing ADDR=7, DATA=119
>   Writing ADDR=8, DATA=136
>   Writing ADDR=9, DATA=153
>   Writing ADDR=10, DATA=170
>   Writing ADDR=11, DATA=187
>   Writing ADDR=12, DATA=204
>   Writing ADDR=13, DATA=221
>   Writing ADDR=14, DATA=238
>   Writing ADDR=15, DATA=255
>   Write complete.

> Test 2: Reading from all 16 addresses...
>   PASS: ADDR=0, Read=0 (Expected=0)
>   PASS: ADDR=1, Read=17 (Expected=17)
>   PASS: ADDR=2, Read=34 (Expected=34)
>   PASS: ADDR=3, Read=51 (Expected=51)
>   PASS: ADDR=4, Read=68 (Expected=68)
>   PASS: ADDR=5, Read=85 (Expected=85)
>   PASS: ADDR=6, Read=102 (Expected=102)
>   PASS: ADDR=7, Read=119 (Expected=119)
>   PASS: ADDR=8, Read=136 (Expected=136)
>   PASS: ADDR=9, Read=153 (Expected=153)
>   PASS: ADDR=10, Read=170 (Expected=170)
>   PASS: ADDR=11, Read=187 (Expected=187)
>   PASS: ADDR=12, Read=204 (Expected=204)
> INFO: [USF-XSim-96] XSim completed. Design snapshot 'MEM16x8_tb_behav' loaded.
> INFO: [USF-XSim-97] XSim simulation ran for 1000ns
> launch_simulation: Time (s): cpu = 00:00:06 ; elapsed = 00:00:07 . Memory (MB): peak = 1095.215 ; gain = 14.738
> run 10 us
>   PASS: ADDR=13, Read=221 (Expected=221)
>   PASS: ADDR=14, Read=238 (Expected=238)
>   PASS: ADDR=15, Read=255 (Expected=255)

> Test 3: Overwriting addresses 5, 10, 15...
>   Writing ADDR=5, DATA=255
>   Writing ADDR=10, DATA=128
>   Writing ADDR=15, DATA=0
>   Reading back overwritten addresses...
>   PASS: ADDR=5, Read=255
>   PASS: ADDR=10, Read=128
>   PASS: ADDR=15, Read=0

> Test 4: Verify other addresses unchanged...
>   PASS: ADDR=0 unchanged, Read=0
>   PASS: ADDR=7 unchanged, Read=119

> Test 5: Rapid write/read cycles...
>   PASS: Rapid W/R at ADDR=0, Read=100
>   PASS: Rapid W/R at ADDR=1, Read=101
>   PASS: Rapid W/R at ADDR=2, Read=102
>   PASS: Rapid W/R at ADDR=3, Read=103

> Test 6: Multiple writes to same address...
>   Write 1: ADDR=8, DATA=50
>   Write 2: ADDR=8, DATA=75
>   Write 3: ADDR=8, DATA=100
>   PASS: Final value at ADDR=8 is 100

> 
> ALL TESTS PASSED!
> 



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


> DOT PRODUCT COMPUTATION TEST

> [0] WR=0 SEL=0 keyIn=  0 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0

> [20000] Writing Vector A...
> [20000] WR=1 SEL=0 keyIn=  1 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [30000] WR=1 SEL=0 keyIn=  2 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [40000] WR=1 SEL=0 keyIn=  3 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [50000] WR=1 SEL=0 keyIn=  4 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [60000] WR=1 SEL=0 keyIn=  5 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [70000] WR=1 SEL=0 keyIn=  6 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [80000] WR=1 SEL=0 keyIn=  7 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [90000] WR=1 SEL=0 keyIn=  8 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [100000] WR=0 SEL=0 keyIn=  8 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> ---- DUMP VECTOR A ----
> A[0] =   1
> A[1] =   2
> A[2] =   3
> A[3] =   4
> A[4] =   5
> A[5] =   6
> A[6] =   7
> A[7] =   8

> [110000] Writing Vector B...
> [110000] WR=1 SEL=1 keyIn=  8 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [120000] WR=1 SEL=1 keyIn=  7 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [130000] WR=1 SEL=1 keyIn=  6 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [140000] WR=1 SEL=1 keyIn=  5 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [150000] WR=1 SEL=1 keyIn=  4 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [160000] WR=1 SEL=1 keyIn=  3 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [170000] WR=1 SEL=1 keyIn=  2 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [180000] WR=1 SEL=1 keyIn=  1 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [190000] WR=0 SEL=1 keyIn=  1 | RD=0 COMP=0 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> ---- DUMP VECTOR B ----
> B[0] =   8
> B[1] =   7
> B[2] =   6
> B[3] =   5
> B[4] =   4
> B[5] =   3
> B[6] =   2
> B[7] =   1

> [200000] Starting dot product computation...
> [200000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=1 DONE=0 | dataA=  0 dataB=  0 | RESULT=    0
> [205000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=1 DONE=0 | dataA=  1 dataB=  8 | RESULT=    0
> [210000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=0 | dataA=  1 dataB=  8 | RESULT=    0
> [215000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=0 | dataA=  2 dataB=  7 | RESULT=    0
> [225000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=0 | dataA=  3 dataB=  6 | RESULT=    0
> [235000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=0 | dataA=  4 dataB=  5 | RESULT=    0
> [245000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=0 | dataA=  5 dataB=  4 | RESULT=    0
> [255000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=0 | dataA=  6 dataB=  3 | RESULT=    0
> [265000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=0 | dataA=  7 dataB=  2 | RESULT=    0
> [275000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=0 | dataA=  8 dataB=  1 | RESULT=    0
> [285000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=1 | dataA=  1 dataB=  8 | RESULT=  120
> [295000] WR=0 SEL=1 keyIn=  1 | RD=1 COMP=0 DONE=1 | dataA=  2 dataB=  7 | RESULT=  120

> RESULT: Dot Product = 120
> PASS

