# Physics-Informed Neural Network (PINN) for ODE Solving

A compact PyTorch implementation of a **Physics-Informed Neural Network (PINN)** that learns the solution of a differential equation by embedding physical laws directly into the training process.

### Equation Solved

dy/dx + 15y = 15[sin(x)] + [cos(x)]

#### Given that ,  y(0) = 0

### Highlights
- Solves ODEs **without labeled data**
- Uses **automatic differentiation** for physics constraints
- Combines **ODE residual + initial condition loss**
- Validates against analytical solution \( \sin(x) \)

**Tech Stack:** PyTorch • NumPy • Matplotlib  

---

> Showcases the Use of deep learning in **Scientific computing and physics-driven modeling**.
