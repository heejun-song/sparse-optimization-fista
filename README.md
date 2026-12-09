# Sparse Optimization with ISTA and FISTA

## Overview

This project explores numerical methods for solving sparse optimization problems, with a particular focus on the Least Absolute Shrinkage and Selection Operator (LASSO).

We aim to develop and analyze proximal gradient methods, including the Iterative Shrinkage-Thresholding Algorithm (ISTA) and its accelerated variant, FISTA.

## Mathematical Problem

We consider the following optimization problem:

$$
\min_{x \in \mathbb{R}^n}
\frac{1}{2}\lVert Ax-b \rVert_2^2
+\lambda\lVert x \rVert_1,
$$

$$
\mathbb{R}, \mathbb{Z}, \mathbb{Q}, \mathbb{N}
$$

where:

- $A$ is a given measurement matrix.
- $b$ is an observed data vector.
- $x$ is the unknown coefficient vector.
- $\lambda > 0$ controls the sparsity of the solution.

## Objectives

- Understand the mathematical foundations of proximal gradient methods.
- Implement ISTA and FISTA from scratch using Python.
- Analyze convergence behavior and computational performance.
- Investigate the influence of regularization parameters.
- Visualize and compare numerical results.

## Planned Technologies

- Python
- NumPy
- SciPy
- Matplotlib
- pytest

## Project Structure

The repository will be organized into mathematical documentation, algorithm implementations, experiments, and tests.

## Project Status

**Status:** In development.

## License

This project is licensed under the MIT License.
