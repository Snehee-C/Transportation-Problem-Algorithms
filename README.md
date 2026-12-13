# Transportation Problem Algorithms

Python implementations of the classic starting-solution methods for the transportation problem, which is about shipping goods from several suppliers to several destinations at the lowest total cost.

- **North-West Corner Method**
- **Least Cost Method**

This builds on the approach in [this IEEE paper](https://ieeexplore.ieee.org/document/10037348) (our work on petroleum transport in Nigerian cities) and fixes one of its limits: **unbalanced problems**, where total supply does not equal total demand, are handled too.

## Running

Open `Transportation method.ipynb`, enter your supply, demand and cost matrix, and run it. It needs only `numpy`.
