About: 
This project implements the "Quantum Teleportation protocol" using "Qiskit". 
Quantum teleportation is a communication protocol, that transfers the state of a qubit from one location (Alice) to another (Bob) using the concepts of "Entanglement" and "Classical communication".

Steps used:
1. Prepare Alice's qubit in the desired state (`0`, `1`, `+`, `-`).  
2. Create a Bell pair between qubit 1 and Bob's qubit.  
3. Apply teleportation protocol(CNOT and Hadamard gates).  
4. Measure Alice's qubits and record outcomes.  
5. Apply classical corrections on Bob's qubit based on Alice's measurement.  
6. Verify if Bob's final qubit state matches with Alice's initial state.

