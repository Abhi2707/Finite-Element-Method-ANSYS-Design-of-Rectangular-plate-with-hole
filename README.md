# Finite Element Analysis of a Plate with a Hole

ANSYS stress analysis of a rectangular steel plate with a hole, compared with the analytical solution.

The project finds the maximum stress and displacement in the plate, then compares the finite element results with an analytical solution for an infinite plate. The paper reports that the two are in good agreement.

## Model

| Property | Value |
|---|---|
| Material | A514 steel |
| Length | 10 in |
| Width | 5 in |
| Thickness | 0.2 in |
| Hole diameter | 0.5 in |
| Modulus of elasticity | 29 × 10⁶ psi |
| Poisson's ratio | 0.3 |

## Files

| Path | Contents |
|---|---|
| `abhijeet bajpai[fem Research paper].dox.docx` | Paper with the method and results |
| `abhijeet.wbpj` | ANSYS Workbench project |
| `dp0/` | Geometry, material data, solver files and results |

## Getting started

1. Install ANSYS Workbench. The project was solved with version 19.2.
2. Clone the repository and keep the folder structure unchanged.
3. Open `abhijeet.wbpj` in Workbench.

To read the results without ANSYS, open the paper.
