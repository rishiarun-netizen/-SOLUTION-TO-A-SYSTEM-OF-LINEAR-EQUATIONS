# -SOLUTION-TO-A-SYSTEM-OF-LINEAR-EQUATIONS
## Aim:
To write a python program to find a solution to a system of linear equations.
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1: 
Import the numpy module to use the built-in functions for calculation
### Step 2: 
Prepare the lists from each linear equations and assign in np.array()
### Step 3: 
Using the np.linalg.solve(), we can find the solutions.
### Step 4: 
End the program
## Program:
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np

A = np.array([[1, 2], [3, 4]])
B = np.array([-8, -50])

solution = np.linalg.solve(A,B)
print(solution)


## Output:<img width="1073" height="182" alt="Screenshot 2026-11-27 083255" src="https://github.com/user-attachments/assets/19f9fd1d-d3ee-4c02-9054-8cc5eb74d115" />

## Result: 
Thus the solutions for the linear equations are successfully solved using python program

