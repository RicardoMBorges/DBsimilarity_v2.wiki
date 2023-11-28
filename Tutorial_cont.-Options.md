#### Options available for DBsimilarity (for now)

##### Option 1: Basic similarity network visualization
* Using the notebook file (**DBsimilarity_simple.ipynb**), users can import a target list of SMILES structures (from an MS-based dereplication, literature, databases like Lotus, NPAtlas, etc) and calculate similarities among each pair of compounds for visualization (using e.g. Cytoscape).


##### Option 2: Combining two different database of structures
* Using the notebook file (**DBsimilarity_combine_compound.ipynb**), users can import a target list of SMILES structures (from an MS-based dereplication, literature, databases like Lotus, NPAtlas, etc), an additional list of SMILES structures with features of interest, and calculate similarities among each pair of compounds for visualization (using e.g. Cytoscape).


##### Option 3: Exploring information to find valuable compounds
* Using the notebook file (**DBsimilarity_combine_taxon.ipynb**), users can import a target list of SMILES structures (from an MS-based dereplication, literature, databases like Lotus, NPAtlas, etc), an additional list of SMILES structures with features of interest (more likely ChEMBL), and calculate similarities among each pair of compounds for visualization (using e.g. Cytoscape), similar to Option 2. Additionally, users will be able to plot a word cloud to indicate potential properties based on similar active compounds from the list of of SMILES structures with features of interest.

* For example, ChEMBL provide compound lists with several "drug indications" (the term "EFO" is used). Once users have their similarity networks calculated across compounds from both databases (target + ChEMBL), it will be possible to indicate those "drug indications" with repeating occurrence. This information can be extrapolated to indicate "drug indications" for a given study.


##### Option 4: Exploring information to find valuable species
* Using the notebook file (**DBsimilarity_combine.ipynb**), users can import a target list of SMILES structures (from an MS-based dereplication, literature, databases like Lotus, NPAtlas, etc), an additional list of SMILES structures with features of interest (more likely ChEMBL), and calculate similarities among each pair of compounds for visualization (using e.g. Cytoscape), similar to Option 2. Additionally, users will be able to plot a word cloud to indicate potential species based on similar active compounds from the list of of SMILES structures with features of interest.

* For example, Lotus DB provide compound lists with a columns named "Unordered_taxonomy" where it lists every taxon that show a given compound. it will be possible to indicate those taxons with repeating occurrence for a given "drug indication". This information can be extrapolated to indicate taxons potentially active for a given study.

