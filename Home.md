# Systems Built Using NAMD

Dr. Alexandre S. de Araujo has extensive experience in building and simulating **all-atom molecular dynamics systems**. Based on this expertise, we will share **basic tutorials**, as well as **scripts developed by the group**, including **analysis scripts** for systems built using **NAMD**.

Each step will include **comments and detailed explanations** that are important for specific types of systems. If you have any questions or suggestions, please feel free to contact us.

Let's get started!

## Peptides (Construction Using NAMD 1.9.3)

To understand peptide construction, it is essential to be familiar with two types of files:

- **`.pdb`**¹: an input file that contains the molecular structure information, representing the **X, Y, and Z coordinates** used to describe molecules in **3D space**.
- **`.psf`**²: a file that represents the **molecular topology**, assisting force field applications by defining **bonds, angles, and dihedrals**.

Since we use the **CHARMM36 force field** with **NAMD**, the CHARMM project provides the required **parameter (`.prm`)** and **topology (`.rtf`)** files. These files define interactions for **proteins (peptides), lipids, water, and ions**, and are essential for proper system assembly.

For peptide construction, we will use the **Visual Molecular Dynamics (VMD)** software. VMD allows loading and visualizing molecular structures, as well as performing analyses and system adjustments. The software is freely available and well documented, with numerous tutorials available online.

In this tutorial, we will construct the peptide and prepare it for later use in the **System Assembly Protocol**.

---

### Peptide Construction Steps in VMD

1. Open **VMD** → **Extensions** → **Modeling** → **Molefacture**³  
2. Click **Start Molefacture** → **Build** → **Protein Builder**

After completing **Step 2**, the peptide structure is created. The next step is to save the **`.pdb`** file, which will allow further adjustments and system preparation.

---

### Saving the PDB File

To save the `.pdb` file in VMD:

- In **VMD Main** → **Save Coordinates**
- Under **Select atoms**, choose **All**
- Click **Save**
- Define the file name, select the destination folder, and save the file with the **`.pdb`** extension

---

### Generating the PSF File and Adjusting N- and C-Termini

To generate the **`.psf`** file and properly define the **N-terminal** and **C-terminal** of the peptide, close VMD and reopen the previously saved `.pdb` file. This ensures that topology files are loaded correctly and allows terminal modifications when necessary.

With **VMD opened and the `.pdb` file loaded**:

- Go to **Extensions** → **Modeling** → **Automatic PSF Builder**

In the **AutoPSF** window, follow the steps below sequentially:

#### Step 1
- Remove all loaded topology files
- Load only **`top_all36_prot.rtf`**
- Click **Load Input Files**

#### Step 2
- Select **Everything**
- Click **Guess and Split...**

#### Step 3
- Click **Edit Chain**
- A new window will open:
  - Set the **C-terminal** to **CT2**
  - Keep the **N-terminal** as **NTER**
  - If the peptide has an **acetylated N-terminus**, change it to **ACE**
- Click **Apply**

> **Important note:**  
> Other types of modifications at the **N-terminal** or **C-terminal** regions (such as amidation, nonstandard patches, or chemically modified residues) must be carefully evaluated and manually adjusted when necessary. These modifications depend on the specific system and experimental design and should be applied with caution to ensure consistency with the chosen force field and simulation protocol.

#### Step 4
- Click **Apply Patches and Finish PSF/PDB**
- Select **I’m Feeling Lucky**

After completing these steps, two files will be generated:

- `*_autopsf.pdb`
- `*_autopsf.psf`

These files will be used in the next stage, where the peptide will be placed inside the **simulation box**.

---

### References

1. NAMD Tutorial – PSF Generation  
   https://www.ks.uiuc.edu/Training/Tutorials/namd/namd-tutorial-win-html/node23.html
2. NAMD Tutorial – Terminal Patches  
   https://www.ks.uiuc.edu/Training/Tutorials/namd/namd-tutorial-win-html/node24.html
3. VMD Molefacture Tutorial  
   https://www.ks.uiuc.edu/Training/Tutorials/vmd-molefacture/tutorial-Molefacture.pdf
