# Analysis of Molecular Dynamics Simulations (VMD - Version 1.9.3)

This section describes the post-processing and analysis procedures applied to molecular dynamics trajectories generated using NAMD and analyzed primarily with VMD 1.9.3 and custom scripts.

It includes system preparation, trajectory correction, visualization, quantitative analyses, and data extraction for publication-quality results.

---

## ⚠️ Important Notice: Periodic Boundary Conditions (PBC)

Before performing any structural or dynamical analysis, the system **must be properly centered and wrapped**.

Incorrect treatment of periodic boundary conditions may lead to:

- Artificial unfolding
- Broken membranes
- Fragmented peptides
- Incorrect distance measurements
- Distorted RMSD/RMSF profiles

All trajectories must be corrected prior to analysis.

---

## Step I – Trajectory Re-centering and PBC Correction

### Required Files

The following files are required:

- **Structure file:** `.psf`
- **Reference coordinates:** `.pdb`
- **Trajectory file:** `.dcd` (or `.xtc` / `.trr`)

Load these files into VMD before applying PBC corrections.

---

### Installing PBCTools (If Not Available)

PBCTools is included in most VMD distributions.

To verify:

```tcl
package require pbctools
```

---

### Wrapping and Centering the System

Center the membrane and peptide in the simulation box:

```tcl
pbc unwrap
pbc wrap -center com -centersel "protein or lipids" -compound res -all
```

Alternative (peptide-centered):

```tcl
pbc wrap -center com -centersel "protein" -compound residue -all
```

---

### Saving the Corrected Trajectory

To generate a new trajectory without PBC artifacts:

```tcl
animate write dcd centered.dcd
```

Optionally, save a corrected reference structure:

```tcl
animate write pdb centered.pdb
```

These files should be used for all subsequent analyses.

---

## Step II – Required Files for Analysis

After PBC correction, the following files are recommended:

| File Type | Description |
|-----------|-------------|
| `.psf` | System topology |
| `.pdb` | Reference structure |
| `.dcd` | Corrected trajectory |
| `.log` | Simulation output (optional) |
| `.conf` | NAMD configuration (optional) |

These files ensure reproducibility and consistency.

---

## Step III – Built-in Analyses in VMD 1.9.3

VMD provides several native analysis tools accessible via:

```text
Extensions → Analysis
```