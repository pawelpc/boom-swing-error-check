# Specification: Machine Boom Angle Verification - Program 2

## 1. Objective & Architecture Overview

Create a standalone, single-file HTML application (`program2.html`) that calculates boom angle errors using an eigenvalue decomposition approach to establish a Root-Sum-Square (RSS) best-fit plane across all available valid data points.

### Deployment Constraints

* **Format:** A single, self-contained `program2.html` file.
* **Environment:** Executable directly in any web browser without server setup.
* **UI Requirements:** Clean HTML5 layout with a file input to upload a CSV dataset, and a structured display area (e.g., text area or formatted div) that outputs the exact JSON data schema defined below.
* **Dependencies:** Use the `mathjs` library via CDN (`https://cloudflare.com`) for covariance matrix calculation and eigenvalue extraction (`math.eigs()`).

### Physical System & Coordinate Definitions

* **Device Under Test (DUT):** A machine boom pivoting in 3D space around a physical pivot point called the **Swing Pin (SP)**.
* **Local Machine Frame (Right-Handed):**
  * **Local X-Axis:** Facing out the front of the machine (aligned with the boom at its zero-swing reference position).
  * **Local Y-Axis:** Vertical axis of the machine (parallel to the Swing Pin axis).
  * **Local Z-Axis:** Lateral direction determined by the right-hand rule ($X \times Y = Z$).
* **Global Survey Frame (UTS):** Expressed as `[Easting (E), Northing (N), Elevation (El)]`. This sequence is strictly **Right-Handed**. The machine sits on an incline, so the Local Y-axis is not parallel to the Global Elevation axis.

---

## 2. Input Data Specifications (CSV Layout)

The parser must handle a strict row-offset structure:

* **Line 1 (Index 0):** Metadata string representing the dataset name. (Ignore during calculation, but store if needed for display).
* **Line 2 (Index 1):** Header columns matching exactly: `Location, SP Easting, SP Northing, SP Elevation, Tip Easting, Tip Northing, Tip Elevation, Angle Reading`
* **Line 3 (Index 2) and beyond:** Valid float data rows.
* **Baseline Reference:** The very first data row (Line 3, where `Location` is `1`) represents the **Zero Swing Position** and establishes the baseline reference for all subsequent angles.

---

## 3. Mathematical Pipeline (Eigenvalue Decomposition / RSS Best Fit)

### Step 1: Parsing and Swing Pin Motion Correction

1. Skip lines 1 and 2. Read data starting on line 3.
2. Capture the initial SP position from the first data row (`Location = 1`): $\vec{SP}_0 = [\text{SP Easting}_0, \text{SP Northing}_0, \text{SP Elevation}_0]$.
3. For each valid row $i$, compute the drift offset vector: $\vec{\Delta}_{drift, i} = \vec{SP}_i - \vec{SP}_0$.
4. Correct the corresponding Tip position: $\vec{Tip}_{corrected, i} = \vec{Tip}_{original, i} - \vec{\Delta}_{drift, i}$.
5. Use $\vec{SP}_0 and \vec{Tip}_{corrected, i}$ exclusively for all subsequent steps.

### Step 2: Best-Fit Plane via Covariance Matrix

1. Calculate the 3D centroid $\vec{T}_{mean}$ of all corrected boom tip points.
2. Center all corrected tip points relative to this centroid: $\vec{T}'_i = \vec{Tip}_{corrected, i} - \vec{T}_{mean}$.
3. Construct the $3 \times 3$ covariance matrix of these centered points using `math.js`.
4. Use `math.eigs()` to extract eigenvalues and eigenvectors.
5. Identify the eigenvector corresponding to the **smallest eigenvalue**. This vector serves as the optimal RSS plane normal vector ($\hat{N}$). 
6. *Orientation Inversion:* If the Elevation component ($\hat{N}_{El}$) is negative, invert the vector ($\hat{N} = -\hat{N}$) to ensure it points generally upward.

### Step 3: Circle Fitting

1. Project the points onto this optimal plane.
2. Solve a 2D least-squares circle fit on the plane to determine the optimized Center ($\vec{C}$) and Radius ($R$).

### Step 4: Construct Local Coordinate Unit Vectors

1. Set Local Y unit vector: $\hat{Y}_{local} = \hat{N}$.
2. Define Local X axis direction using the first tip point: $\vec{X}_{raw} = \vec{T}_1 - \vec{C}$ (where $\vec{T}_1$ is the first corrected tip point from `Location = 1`).
3. Normalize to get the Local X unit vector: $\hat{X}_{local} = \frac{\vec{X}_{raw}}{\|\vec{X}_{raw}\|}$.
4. Find the Local Z unit vector: $\hat{Z}_{local} = \hat{Y}_{local} \times \hat{X}_{local}$. *(This orientation ensures positive atan2 angles align with the sensor's positive-angle direction.)*

### Step 5: Coordinate Transformation & 2D Semicircle Mapping

1. Project all corrected global points into this local frame using dot products:
   $$X_{local, i} = (\vec{Tip}_{corrected, i} - \vec{C}) \cdot \hat{X}_{local}$$
   $$Z_{local, i} = (\vec{Tip}_{corrected, i} - \vec{C}) \cdot \hat{Z}_{local}$$
2. Calculate the in-plane angle using `atan2`: $\theta_i = \operatorname{atan2}(Z_{local, i}, X_{local, i})$.
3. Map points exactly onto the ideal arc radius:
   * $X_{fitted, i} = R \cdot \cos(\theta_i)$
   * $Z_{fitted, i} = R \cdot \sin(\theta_i)$

### Step 6: Angle & Error Calculation

1. Convert the calculated angle to degrees: $\text{Angle}_{calc, i} = \theta_i \times \left(\frac{180}{\pi}\right)$.
2. Calculate individual sensor error: $\text{Error}_i = \text{Angle}_{sensor, i} - \text{Angle}_{calc, i}$.

---

## 4. Output Data Schema

Format the calculations into this exact JSON structure for rendering (must perfectly match Program 1's format for direct text/JSON comparison):

```json
{
  "datasetName": "String from Line 1",
  "correctedData": {
    "swingPinPositions": [[E, N, El], "..."],
    "tipPositions": [[E, N, El], "..."]
  },
  "normalizedSwingAxis": [x, y, z],
  "circleMetrics": {
    "center": [E, N, El],
    "radius": float
  },
  "localUnitVectors": {
    "x_axis": [x, y, z],
    "y_axis": [x, y, z],
    "z_axis": [x, y, z]
  },
  "localCoordinatesRaw": [[x, y, z], "..."],
  "correctedInPlaneCoordinates": [[x_fit, z_fit], "..."],
  "calculatedAnglesDegrees": [float, "..."],
  "sensorErrorDegrees": [float, "..."]
}
```
