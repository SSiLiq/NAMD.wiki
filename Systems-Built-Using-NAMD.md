> > Dr. Alexandre S. de Araujo has extensive experience in building and simulating **all-atom molecular dynamics systems**. Based on this expertise, we will share **basic tutorials**, as well as **scripts developed by the group**, including **analysis scripts** for systems built using **NAMD**.

> > Each step will include **comments and detailed explanations** that are important for specific types of systems. If you have any questions or suggestions, please feel free to contact us.

> > Let's get started!

# Peptides (Construction Using NAMD 1.9.3)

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


# Membrane (Using CHARMM-GUI)

To understand the use of lipid bilayers in computational systems containing peptides, some references are extremely important¹. After reviewing this literature, the reasons for using **model membranes** become clear and help support the details discussed later in the **System Assembly Protocol**.

The website used for lipid bilayer construction is **CHARMM-GUI**, which allows the building of both simple and complex membrane systems. The platform provides a wide variety of lipids parameterized in **all-atom resolution**, facilitating model generation and offering a detailed description of the system of interest.

CHARMM-GUI provides a detailed tutorial for the **Membrane Only System** workflow, which is the method used here to create a simulation box containing **lipid bilayers, water, and ions**:  
https://charmm-gui.org/?doc=tutorial&project=membrane&chapter=membrane_cpr1&sub=intro

Additional details and precautions will be discussed throughout the protocol, along with links to complementary tutorials when necessary. When accessing the following link:  
https://www.charmm-gui.org/?doc=input/membrane.bilayer#  
you will be directed to the main Membrane Builder page and should proceed as described below.

---

### System Preparation in CHARMM-GUI

After defining the desired membrane composition and system parameters, CHARMM-GUI will automatically prepare the selected system.  
At this stage, **no user interaction is required** — simply wait until the system generation process is completed.

---

### Downloading and Choosing the System Files

After downloading and extracting the compressed file, two system options will be available:

- **Step6.6 files**  
  In this option, the membrane system has already undergone **pre-energy minimization**. These files can be used directly to continue the simulation workflow.

- **Step5 `.pdb` and `.psf` files**  
  Using these files requires **additional energy minimization and equilibration time**, since the system has not yet been relaxed.

For energy minimization, use the **`em.conf`** configuration file.

---
### Energy Minimization and Equilibration

After building the membrane system, it is necessary to perform **energy minimization** followed by **equilibration** to relax the system and remove unfavorable contacts introduced during system assembly.

At this stage, example configuration scripts are typically used, such as:

- `em.conf` — energy minimization (https://github.com/SSiLiq/NAMD/blob/main/em.conf)
- `md_eq.conf` — equilibration (https://github.com/SSiLiq/NAMD/blob/main/md_eq.conf)

These configuration files define general simulation parameters, including force field settings, boundary conditions, constraints, and basic run controls. The specific values and protocols may vary depending on the membrane composition, system size, and simulation goals.

In this context, the scripts serve as **generic templates** for membrane-only systems and can be adapted as needed for different setups. More detailed explanations of these files and parameter choices will be provided in dedicated sections of the documentation.

---

### References

1. Membrane Biology – LibreTexts - https://phys.libretexts.org/Courses/University_of_California_Davis/Biophysics_241%3A_Membrane_Biology
2. Lipid Molecules – Phospholipids - https://bio.libretexts.org/Bookshelves/Introductory_and_General_Biology/General_Biology_(Boundless)/03%3A_Biological_Macromolecules/3.05%3A_Lipid_Molecules_-_Phospholipids
3. Molecular Modeling of Membranes - https://doi.org/10.1007/978-1-4939-1465-4_4