#### Overview
- quantum operations are used to calculate output (hashes, keys, signatures, etc.)
- takes a string of characters as input and output an array of float values

1. characters in string are converted to integers (unicode)
2. extra padding is applied if desired
3. qubit/wire number is determined by length of string (1 qubit per character)
4. if pepper is defined, then quantum machine state is set to pepper values, otherwise superposition is set for each wire
5. converted input is passed through quantum circuit 
6. variance is measured across each qubit/wire
    - if desired gradient for qubit/wire outputs is calculated (before step 7)
7. array of variance measurements is processed into hex or base64

#### Superconductor
- quantum operations used
  - angle embed or superposition (based on existence of pepper value)
  - x,y,z qubit rotations (multiple times)
  - single excitation 
  - strong entanglement layer

#### Photonic
- best with fock based backend (partial support for gaussian backends)
  - for proper gaussian implementation use [GausQash](https://github.com/TimeMelt/GausQash)
- quantum operations used
  - coherent state prep
  - set thermal state
  - photonic wires rotations (x,y,z)
  - displacement step
  - beamsplitter
  - cross kerr
  - cubic phase