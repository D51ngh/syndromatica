# Syndromatica

An interactive walk from classical LDPC codes to quantum LDPC codes, belief propagation and BP–OSD decoding.

**Live site:** https://d51ngh.github.io/syndromatica/

Pick I, X, Y or Z on any of six data qubits. The checks fire on a Tanner graph and a Venn diagram, the syndrome appears below, and the decoder runs step by step.

## The code it uses

Z checks (catch X errors): Z1Z2Z3, Z1Z4Z5, Z2Z4Z6

X checks (catch Z errors): X1X2X5X6, X1X3X4X6

This leaves one logical qubit. The code corrects any single X error and detects any single Z error, but it can't always tell which qubit has the Z error. It is a teaching example, far too small to be sparse like a real qLDPC code.

## Good demo

Press "X on 1 and 6". Belief propagation gets stuck, OSD-0 picks a wrong answer, and OSD-1 finds a correction that is equivalent to the real error.

## Run it locally

Open `index.html` in a browser. There is nothing to install.
