### Import Required Dependencies
All library must be installed (...)
* numpy
* pandas
* seaborn
* plotly
* matplotlib
* networkx
* glob
* os
* rdkit
* chembl_webresource_client (not in use)
* mordred 


### Each project has its own directory

Each Project will have its own directory and (we find that) it´s easier to have the target compound list as the same name as the Project.
This cell will get the path for the chosen Project, and select the directory's name as a variable "Project" to be used as part of the filenames for producing files. 
```# Get the current working directory
current_directory = %pwd
# Extract the last folder from the path
last_folder = os.path.basename(current_directory)
Project = last_folder
```

### Reading the input file with data (the database)
Users have 2 main options:
1. Work with a unique list of compounds
* This would be the case for a visualization of the chemical space of a list of structures.
```# Read the list of compounds to test
Target = Project

df_target = pd.read_csv(Target+".csv", sep=";")
m22 = []
for mol in df_target['SMILES']: # for-loop in every row to use the 'smiles' entrees 
    m2 = Chem.MolToInchiKey(Chem.MolFromSmiles(mol)) # produce the INCHIKEY formula
    m22.append(m2) # create a list of INCHIKEY formula 
df_target['InchiKey'] = m22

print(f"List of compounds to be used for this study is now uploaded. It´s size: {df_target.shape}")

```

2. Work with 2 lists of compounds where they will be combined and compared
* This would be the case where one list of structures is the target (under study) and the other list has valuable information the user might want to find in the target list. In this example, the informative list is a ChEMBL derived CSV file and it is saved in the directory "Structure_Similarity_Chemoinformatics-main/CHEMBL"

```# Define the list of compounds of INTEREST
Filter = "Approved_drugs_small_NP_smiles"
%cd ../../Structure_Similarity_Chemoinformatics-main/CHEMBL
df_ChEMBL = pd.read_csv(Filter+".csv")
os.chdir(current_directory)
print(f"Number of compounds from CHEMBL: {df_ChEMBL.shape}")

# Filter row for empty cells
print(f"Size of the dataframe before filter empty cells: {df_ChEMBL.shape}.")
df_ChEMBL["SMILES"].replace('',numpy.nan,inplace=True)
df_ChEMBL.dropna(subset="SMILES", inplace=True)
# Remove duplicate rows based on the "SMILES" column
df_ChEMBL.drop_duplicates(subset=["SMILES"], inplace=True)
print(f"Size of the dataframe after filter empty and duplicated cells: {df_ChEMBL.shape}.")

m22 = []
for mol in df_ChEMBL['SMILES']: # for-loop in every row to use the 'smiles' entrees 
    m2 = Chem.MolToInchiKey(Chem.MolFromSmiles(mol)) # produce the INCHIKEY formula
    m22.append(m2) # create a list of INCHIKEY formula 
df_ChEMBL['InchiKey'] = m22

df_ChEMBL.to_csv('Approved_drugs_small_NP_smiles.csv', sep=";",index=False)
print(f"A new CSV file was saved for indexing data from Approved_drugs_small_NP_smiles.")
```
Tip: 
```
%cd .. # This will navigate to the upper directory 
```

### Optional: Trace back compound names from Lotus DB
* In our case, the main source of compounds is Lotus DB and the list of compound filtered for the targeted taxon is downloaded as a CSV file and it has no compound name, but other valuable information. The compound names can be retrieved from the "LOTUS_2021_03_simple_extended.csv" file. 
The next cell presents how this is done.

```# Download the Lotus database (see: )
df_lotus = pd.read_csv('../../Structure_Similarity_Chemoinformatics-main/Lotus_full/LOTUS_2021_03_simple_extended.csv', sep = ',')

# Create a datafile to use only the selected information (id and smiles)
df_lotus2 = df_lotus.loc[:,["lotus_id","smiles","InchiKey","name"]]

# Combine the database under study with the Lotus reference to keep compound names
df_Name_index = pd.merge(df_target, df_lotus2, on='InchiKey')
df_Name_index2 = df_Name_index.loc[:,["InchiKey","name"]]
df_Name_index2.rename(columns={"name":"name_lotus"},inplace=True)

df_Name_index2.to_csv('Lotus_name_index_annotation.csv', sep=";",index=False)
print(f"A new CSV file was saved for indexing InchiKey structures to compound name according to.")
```

