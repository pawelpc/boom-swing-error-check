# Boom Swing Error Check

A single-file HTML/JavaScript tool that validates a machine boom's on-board angle sensor against ground-truth survey measurements. Upload a CSV of swing-pin and tip coordinates plus sensor readings, and the app fits the best 3D plane and circle through the boom's swept arc, projects every measurement into a local 2D frame, computes the geometric angle from coordinates, and reports the sensor error at each setpoint.

**Live app:** https://pawelpc.github.io/boom-swing-error-check/

The entire program is one file — [`Boom_Swing_Error_Check.html`](Boom_Swing_Error_Check.html) — and runs entirely in the browser. The only external dependency is [math.js](https://mathjs.org/) loaded from a CDN (used for the covariance-matrix eigendecomposition and the linear solve in the circle fit).

---

## Usage

1. Open the live app (link above) or open `Boom_Swing_Error_Check.html` directly in any modern browser.
2. Click **Upload CSV File** and select an input CSV in the format below.
3. Click **Process**. A `<inputname>_results.csv` file is generated and downloaded automatically.
4. A short on-page summary shows the dataset name, measurement count, fitted circle radius, and max/mean absolute error.
5. Click **Show Help** at any time for an in-app reference of every output column.

---

## Input CSV Format

The parser expects a strict row layout:

| Line       | Contents                                                                                   |
|------------|--------------------------------------------------------------------------------------------|
| 1          | Dataset name in column 1 (rest of line ignored).                                           |
| 2          | Header row (ignored by the parser, present for human readers).                             |
| 3 onward   | One data row per measurement setpoint.                                                     |

**Data row columns (8 total):**

| # | Column         | Meaning                                                                       |
|---|----------------|-------------------------------------------------------------------------------|
| 1 | `Location`     | Integer setpoint ID. Row with `Location = 1` is the zero-swing baseline.      |
| 2 | `SP Easting`   | Swing-pin Easting (global survey frame).                                      |
| 3 | `SP Northing`  | Swing-pin Northing.                                                           |
| 4 | `SP Elevation` | Swing-pin Elevation.                                                          |
| 5 | `Tip Easting`  | Boom-tip Easting.                                                             |
| 6 | `Tip Northing` | Boom-tip Northing.                                                            |
| 7 | `Tip Elevation`| Boom-tip Elevation.                                                           |
| 8 | `Angle Reading`| On-machine sensor angle in degrees at this setpoint.                          |

Coordinates are in a right-handed `[Easting, Northing, Elevation]` global survey frame. Units are whatever the survey used (meters or feet) — the math is unit-agnostic; angles are degrees. At least three data rows are required.

**Example:**

```csv
Modified Run 1 Data,,,,,,,
Location,SP Easting,SP Northing,SP Elevation,Tip Easting,Tip Northing,Tip Elevation,Angle Reading
1,1000,5016.883,97.595,998.421,5014.973,101.305,0
2,1000,5016.884,97.595,998.614,5014.839,101.310,5
3,1000,5016.883,97.596,998.817,5014.721,101.314,10
...
```

See [`run1.csv`](run1.csv) and [`run2.csv`](run2.csv) for full examples.

---

## Output CSV Format

The downloaded `<inputname>_results.csv` is plain comma-separated text with three sections.

### 1. Header Block (one key/value per line)

| Field             | Meaning                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------|
| `Input File`      | Filename uploaded.                                                                        |
| `Analysis Date`   | Timestamp of when analysis ran.                                                           |
| `Dataset Name`    | The string from line 1 of the input CSV.                                                  |
| `Circle Center E` | Easting of the best-fit circle center.                                                    |
| `Circle Center N` | Northing of the best-fit circle center.                                                   |
| `Circle Center El`| Elevation of the best-fit circle center.                                                  |
| `Circle Radius`   | Radius of the best-fit circle through corrected tip positions.                            |
| `Normal Vector`   | Unit normal to the best-fit plane (X, Y, Z components on the following line).             |
| `X_axis` / `Y_axis` / `Z_axis` | The three unit vectors of the local orthonormal frame.                       |

### 2. SUMMARY Table (one row per measurement)

| Column         | Meaning                                                                            |
|----------------|------------------------------------------------------------------------------------|
| `Set#`         | Setpoint ID from input.                                                            |
| `Local_X`      | Tip projected onto local X axis (in-plane, toward the first tip).                  |
| `Local_Y`      | Tip projected onto local Y axis (out-of-plane; should be ~0 for a good fit).       |
| `Local_Z`      | Tip projected onto local Z axis (in-plane, perpendicular to X).                    |
| `Sensor_Angle` | Raw angle from the input CSV.                                                      |
| `Calc_Angle`   | Angle from survey coords: `atan2(Local_Z, Local_X)` in degrees.                    |
| `Error`        | `Sensor_Angle − Calc_Angle` in degrees.                                            |

### 3. RAW DATA AND INTERMEDIATE VALUES Table (one row per measurement)

Same input set, but with every intermediate value preserved for audit:

| Column                                | Meaning                                                          |
|---------------------------------------|------------------------------------------------------------------|
| `Set#`                                | Setpoint ID.                                                     |
| `SP_E / SP_N / SP_El`                 | Raw swing-pin coordinates from input.                            |
| `Tip_E / Tip_N / Tip_El`              | Raw tip coordinates from input.                                  |
| `Sensor_Angle`                        | Raw sensor angle from input.                                     |
| `Drift_dE / Drift_dN / Drift_dEl`     | Swing-pin movement vs. setpoint 1 (instrument drift).            |
| `Corr_Tip_E / Corr_Tip_N / Corr_Tip_El`| Tip after subtracting drift.                                    |
| `Local_X / Local_Y / Local_Z`         | Tip in local coordinate frame.                                   |
| `Radial_Dist`                         | `sqrt(Local_X² + Local_Z²)` — should approximate `Circle Radius`.|
| `Fitted_X`                            | `R · cos(theta)` — tip projected onto the ideal arc.             |
| `Fitted_Z`                            | `R · sin(theta)` — tip projected onto the ideal arc.             |
| `Calc_Angle`                          | Same as in summary.                                              |
| `Error`                               | Same as in summary.                                              |

---

## How It Works (Computational Pipeline)

The full pipeline lives in `runPipeline()` inside the HTML file. Major stages:

### 1. Parse and Drift Correction

The first data row's swing-pin position `SP₀` defines the baseline. For every later row, the swing-pin drift `Δ = SPᵢ − SP₀` is subtracted from that row's tip position. This removes any small physical movement of the machine between setpoints, so downstream geometry sees a tip orbiting a single stationary pivot.

### 2. Best-Fit Plane via Eigenvalue Decomposition

The boom tip nominally sweeps a planar arc. To find that plane:

1. Compute the centroid of all drift-corrected tip points.
2. Subtract the centroid (center the cloud).
3. Build the 3×3 covariance matrix of the centered points.
4. Call `math.eigs()` to extract eigenvectors and eigenvalues.
5. The eigenvector with the **smallest eigenvalue** is the plane normal `N̂` (it's the direction of minimum variance — perpendicular to the plane the points lie in).
6. Flip `N̂` if its Elevation component is negative, so it always points generally upward.

This is the RSS (root-sum-square) optimal plane.

### 3. Circle Fit (Kåsa Algebraic Method)

The remaining two eigenvectors form an in-plane orthonormal basis `(u, v)`. Each centered tip point is projected onto `(u, v)` to yield 2D coordinates. The Kåsa method then solves the linear system

```
[u  v  1] · [A, B, C]ᵀ = u² + v²
```

via least squares (`math.lusolve` on the normal equations `AᵀA · x = Aᵀb`). The circle center is `(A/2, B/2)` in the plane; radius `R = sqrt((A/2)² + (B/2)² + C)`. The 2D center is then lifted back into the global frame to give `cGlobal`.

### 4. Local Coordinate Frame

A right-handed orthonormal local frame is constructed at the circle center:

- `Ŷ_local = N̂` (the plane normal).
- `X̂_local`: take the vector from the circle center to the **first** corrected tip point, remove any component along `Ŷ`, and normalize. This anchors the X axis at the zero-swing reference.
- `Ẑ_local = Ŷ × X̂` (right-hand rule). This orientation makes `atan2(Z, X)` increase in the same direction as the sensor's positive readings.

### 5. Project to Local Frame & Compute Angles

For each corrected tip, the displacement from `cGlobal` is dotted into each local axis to yield `(Local_X, Local_Y, Local_Z)`. The in-plane angle is

```
θᵢ = atan2(Local_Zᵢ, Local_Xᵢ)
```

and the snapped-to-arc point is `(R·cos θ, R·sin θ)` — used for `Fitted_X` / `Fitted_Z` and as a sanity-check that points really do lie on the fitted circle.

### 6. Error

The geometric angle is converted to degrees and compared to the sensor:

```
Error_i = Sensor_Angle_i − Calc_Angle_i
```

This per-setpoint error is the central diagnostic the output is built around.

---

## File Layout

```
boom-swing-error-check/
├── Boom_Swing_Error_Check.html   # The entire application
├── index.html                    # Redirect to the app (for Pages root URL)
├── run1.csv                      # Example input
├── run2.csv                      # Example input
├── boom_angle_P2.md              # Original program specification
└── README.md                     # This file
```

---

## Version History

- **v2.1** — Added in-app help panel documenting every CSV column.
- **v2.0** — Output switched from on-page JSON to auto-downloaded CSV with header, summary, and intermediates.
- **v1.0** — Initial eigenvalue-decomposition implementation.
