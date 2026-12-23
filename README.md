# code3
code3
import numpy as np

A = np.array([[3, 1, 2],
,
              [2, 1, 5]], dtype=float)
b = np.array([11, 10, 19], dtype=float)

x = np.linalg.solve(A, b)
eigenvalues, eigenvectors = np.linalg.eig(A)
determinant = np.linalg.det(A)
inverse_A = np.linalg.inv(A)
reconstruction = A @ x

print("Solution x:", np.round(x, 3))
print("Verification (A @ x):", np.round(reconstruction, 3))
print("Determinant:", np.round(determinant, 3))
print("Eigenvalues:", np.round(eigenvalues, 3))
