# Grover's Search for Sudoku Solutions

## Project Overview

For any given $4 \times 4$ Sudoku puzzle, we will construct a quantum circuit for a Grover's search oracle. We then use this to construct a quantum circuit for executing Grover's search to find a solution to the given puzzle. When memory requirements are not an issue, we can simulate this quantum algorithm in order to find a solution to the given puzzle. 

As a constraint, we are limiting ourselves to only using arbitrary 1-qubit gates, CX, and Toffoli, and some limited use of multi-control Z.

## Inputs and Outputs

For full solution using classical pre and post processing:

Input: dictionary {(row, col) : entry} : the given entries of the Sudoku grid encoded by row and column indexed from 0 to 3.

Output: \[\[row_entries\]\] : A multiarray encoding the entries of each row in the proposed solution


For the quantum Grover circuit:

Input: \[row_code_lengths\] : A list of qubits required to encode the permutation codes for each row
       \[\[missing_in_row\]\]: A multiarray giving missing entries in a given row 
       \[\[missing_in_col\]\]: A multiarray giving missing entries in a given column 
       \[\[missing_in_cell\]\]: A multiarray giving missing entries in a given cell

Output: rowcodes : a bitstring encoding the permutation type of the solution for each row


Design Note: The preprocessing before the quantum Grover circuit is constructed is done whenever a Sudoku object is initialized. For postprocessing, the row codes are decoded and filled in with the necessary missing entries (see step 1 below for details).

## Included Files

This project contains two Jupyter notebooks. 

1. GroverSudoku.ipynb : Contains many of the ideas and explanations of the functions used in the final algorithm. I have included this file mainly for my own benefit since I learned a lot while completing this project and find it interesting to see my thought process along the way.

2. GroverSudokuFinal.ipynb : Contains all necessary functions for constructing a solution to this problem. Also gives a solution for a given Sudoku board (the user may adjust the inputs to this Sudoku board however they like).


## Pseudo-Solution with Explicit Example

Throughout we will adopt qiskit's standard of encoding the least significant bit on the left and the most significant bit on the right, i.e., $100$ is $1$, not $4$. 

### 1. Encode rows by permutation type
Let's consider the following example of a $4 \times 4$ Sudoku puzzle, where 0's represent blank squares:

0 0 0 4

0 0 0 0

2 0 0 3

4 0 1 2

We will encode the possible solutions to the puzzle by encoding the blank entries in each row by permutation type. 

As an example, the first row has 3 blank entries. Therefore all possible solutions for the first row can be encoded by elements of the symmetric group $S_3$. More explicitly, we encode all possible orders of the integers $123$ lexicographically, i.e., 

$123 \rightarrow 0 \rightarrow |000\rangle$

$132 \rightarrow 1 \rightarrow |100\rangle$

$213 \rightarrow 2 \rightarrow |010\rangle$

$231 \rightarrow 3 \rightarrow |110\rangle$

$312 \rightarrow 4 \rightarrow |001\rangle$

$321 \rightarrow 5 \rightarrow |101\rangle$

So, solutions for the first row require 3 qubits to be encoded. If a row has exactly one blank entry, we do not use a qubit to encode that row (the group $S_1$ only has one element). Recall that the group $S_n$ has $n!$ elements, therefore if a row has $n$ blank entries, then we require $\rceil \log_2(n!) \lceil$ qubits to encode all possible solutions in that row. 

For our given example, we require $3 + 5 + 1 + 0 = 9$ qubits to encode all solutions. We will refer to these 9 qubits as $|x\rangle$.

Note that a permutation code by itself only tells us the order of the missing integers. In our implementation, we will need to remember which integers are available in each row. For example, a possible solution for the third row 2 0 0 3 is 2 4 1 3. Since 4 comes after 1, this corresponds to the permutation code $|1\rangle$ ($S_2$ has 2 elements). Without knowledge of the given puzzle, this permutation code could mean that the middle two entries of the row are $2 1$, $3 1$, $4 1$, $3 2$, $4 2$, or $4 3$. Our implementation will remember that $2$ and $3$ are already given in the third row, and so this code must correspond to $4 1$. 

### 2a. Construct a function for making arbitrary multicontrol X gates from Tofolli gates and ancilla qubits

This will come in handy during our implementation and affect the number of ancilla qubits required for computation. We can construct a $C^nX$ gate by using $n + n-1$ qubits and Toffoli gates. To do this, use the first two qubits as control and target the first of the $n-1$ qubits with a Toffoli gate. We are now storing $x_0$ AND $x_1$ in the first of the $n-1$ ancilla qubits. Then inductively use the next qubit from the top $n$ and the previous target as control and target the next ancilla qubit. Do this until we reach the final qubit, storing the value of $C^nX$. Then reverse all other operations to reset the other $n-2$ ancilla qubits.

### 2b. Construct functions for extracting $k$th entry of row from permutation type

Encoding permutation types of rows is nice because it reduces the required memory for storing all solutions and it means that we do not need to verify that each row contains each integer $1-4$ exactly once (each solution encoded via permutation already possesses this feature). The downside of encoding by permutation type is that it becomes mysterious how we could easily determine the $k$ entry of a row from its given permutation type. 

We accomplish this in the solution by looping through all permutation types and essentially flagging the codes corresponding to a specific integer being in the second entry. 

For now, we will note that we want to construct functions called mask_n_entry_e_is_m that accomplish the following:

For a row code corresponding to $n$ blank entries, construct a quantum circuit that takes as input a row code and as its output will change an ancilla qubit from a $0$ to a $1$ if and only if the $e$th blank entry in the row code is the $m$th integer in the order. 

As an example, mask_3_entry_1_is_2($|010\rangle$) would flip the $0$ to a $1$ because $|010\rangle \rightarrow 213$ has 2 as its first entry. 

We need to construct $4$ mask_2 functions, $9$ mask_3 functions, and $16$ mask_4 functions. In general, we need $n^2$ mask_n functions. For a given puzzle, we do not need to construct all of these functions, only the needed ones for making our circuit, but in practice since these functions do not depend on the given puzzle, we could construct all of these quantum circuits beforehand as a toolbox for solving $4 \times 4$ Sudoku puzzles.

### 3. Construct a quantum circuit for verifying each column contains each integer 1-4 exactly once

For each blank square in the entire puzzle ($n$), we now assign a qubit (10 qubits in our example). For each column, we look at the row codes corresponding to blank entries and use the correct mask_n_entry_e_is_m functions for each possible $m$. If the correct corresponding missing entry from the column is found, then we mark the ancilla qubit corresponding to that entry in the column. The column is verified if and only if all entries for blank squares in that column are now set to 1. We repeat for all columns. Then we include $n-1$ ancilla qubits and run $C^nX$ as described in 2a. This will store 1 into the qubit we label as $|col\rangle$ if and only if the columns are verified as correct. After this, we undo all applied operations in order to reset the 10 qubits we started with, as we will be reusing them for verifying the cells. 

This process is a bit complicated, so an example is in order. Let us consider the first column of our example:

0 0 0 4

0 0 0 0

2 0 0 3

4 0 1 2

Now we know that we are checking for whether $1$ or $3$ appears in the first column (this will be found classically in our implementation). 1 is the first element in an order for the first row, 3 is the third element for the first row. Let $a_0$ and $a_1$ be the ancilla qubits for the two blank entries in the first row. If $1$ and $3$ each appear exactly once, we want $a_0a_1 = 11$.  This is the case in the second row as well. Therefore, we run 

mask_3_entry_1_is_1($|$first_row_code$\rangle$) with target $a_0$

mask_3_entry_1_is_3($|$first_row_code$\rangle$) with target $a_1$

mask_4_entry_1_is_1($|$second_row_code$\rangle$) with target $a_0$

mask_4_entry_1_is_3($|$second_row_code$\rangle$) with target $a_1$

### 4. Construct a quantum circuit for verifying each cell contains each integer 1-4 exactly once

Repeat the above process except for each $2 \times 2$ cell of the puzzle. Since we reset the $n$ used ancilla qubits, we can reuse them here. We can also reuse the $n-2$ ancilla qubits used for computing $C^nX$. We only add in one extra qubit for storing the infomation of whether the cells have been verified. 

Therefore, so far we require $9 + 10 + 8 + 2 = 29$ qubits to complete this computation for this example. In general, we need $2n$ ancilla qubits, where $n$ is the number of blank squares in the puzzle. 

### 5. Use 3 and 4 to construct the oracle $U$ for Grover's search

Constructing the oracle $U$ is now trivial. A correct solution to the puzzle can be detected when the two qubits corresponding to the final results of the verification of columns and cells are $11$. Therefore, we construct $U$ by first applying the quantum circuit constructed in $3$, then the quantum circuit constructed in $4$, then we apply $CZ$ to the two qubits corresponding to the final results for columns and cells, then apply the inverse of $4$ and then the inverse of $3$.

### 6. Construct the diffuser $S$

This is standard for any implementation of Grover's search. We apply $H^m \circ X^m \circ C^{m-1}Z \circ X^m \circ H^m$ on the $m$ qubits corresponding to the row codes (see step 1 for a reminder on how we find $m$ for a given puzzle). 

### 7. Find the optimal $K$ for times to run $G = S \circ U$ in order to maximize probability of finding solution on measurement

This is also standard for Grover's search. If $m$ is the number of qubits required to encode a given puzzle, then 

$$K = \left\lceil \frac{\pi}{2 \ \Theta} \right\rceil,$$

where

$\Theta = 2 \ \arcsin\left(\sqrt{2^{-m}}\right)$.


### 8. Construct full grover_circuit

First apply $H^m$ to the qubits corresponding to row codes to place them in superposition. Then apply $G^K$. Then measure the first $m$ qubits to get the correct solution to the puzzle with high probability. 

### 9. Run grover_circuit and decode the row codes of the output to find solution to the puzzle (if it exists).

This final step will appear in the implementation. We simulate our constructed circuit using qiskit-aer and then decode the row codes in order to see the solution to the puzzle that we found. 

## A Comment on Preprocessing and Postprocessing

We designed this solution with the hope of minimizing the number of required qubits. In order to do this, there is some preprocessing and postprocessing required. More specifically, we must keep track of which integers are missing in each row, column, and cell. This is accomplished whenever a new Sudoku object is initialized. We also use classical methods for encoding the permutation type of each row and decoding the solution in postprocessing. 

If one is interested in a solution that includes no preprocessing or postprocessing, then I encourage them to read the solution outlined in the first section of GroverSudoku.ipynb. The solution given there should work in theory, but uses 80 qubits total. We could improve this by removing the registers corresponding to given squares of the puzzle, but then we would still use (80 $- 2*$given) qubits. This can likely be further improved with more temporary ancilla qubits.

## Memory Requirements

For a $4 \times 4$ Sudoku puzzle with $n$ blank squares, we require at least $2n$ qubits for our computation (from the ancilla qubits in steps 3 and 4). We also require however many qubits $m$ are necessary for encoding the possible solutions for each row. This depends on the given puzzle. It can computed as described in step 1 as:

$$m = \sum_{\text{rows with } n \text{ blank squares, } n \geq 2} \lceil \log_2(n!) \rceil.$$

The example given in GroverSudokuFinal.ipynb is 

0 0 0 4

0 0 0 1

2 1 4 3

4 3 1 2

Our solution requires $3 + 3 + 0 + 0 + 2*6 = 18$ qubits to solve the puzzle. 






