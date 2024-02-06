### Installation
1. Users must install Python-3.11.6

##### For Windows:
2. Download files [run.bat], and [requirements.txt]

...and save those files inside the directory intended to be used for DBsimilarity (e.g. C:\Users\user\Documents\DBsimilarity)

3. Double-click the file run.bat (for Windows)

* the files [run.bat] will create a dedicated environment and install all required dependencies. Once installed, the next time users run the files [run.bat], it will not re-install but rather open the Jupyter Notebook

4. Users must run [run.bat] to open the Jupyter Notebook


##### For Linux:
2. Instalation and use must be done from the Teminal

`cd directory_intended_for_DBsimilarity`

`dos2unix run.sh`

`chmod +x run.sh`

`./run.sh`


### Each project has its own directory

Each Project will have its own directory and (we find that) it´s easier to have the target compound list as the same name as the Project.

![image](https://github.com/RicardoMBorges/DBsimilarity_v2/assets/15653685/59534dd0-7d9d-4f26-98ae-f0ef647c4d9d)


### IMPORTANT:

    If the user has a list of structures in .sdf format, use the following script to convert it to .csv.
```
# This script will search for .sdf files in the specified folder and its subfolders, 
# process each one, and save the corresponding CSV files with the same name in the same 
# directory as the original SDF file. Make sure to replace the folder_path variable with 
# the path to your folder containing the .sdf files.

# Run: activate the env_rmb_rdkit, navegate to the path where this file is saved and run it
# python sdf_to_csv.py

import os
from rdkit.Chem import PandasTools

# Specify the folder containing your .sdf files 
folder_path = "C:\\Users\\borge\\Documents\\DBsimilarity\\Mikania\\" # Change as needed

# Function to process an SDF file and save it as CSV
def process_sdf_file(file_path):
    try:
        df = PandasTools.LoadSDF(file_path, embedProps=True, molColName=None, smilesName='smiles')
        csv_filename = os.path.splitext(file_path)[0] + ".csv"
        df.to_csv(csv_filename, sep=";")
        print(f"Processed {file_path} and saved as {csv_filename}")
    except Exception as e:
        print(f"Error processing {file_path}: {str(e)}")

# Recursively traverse the folder and its subfolders
for root, dirs, files in os.walk(folder_path):
    for file in files:
        if file.endswith(".sdf"):
            sdf_file_path = os.path.join(root, file)
            process_sdf_file(sdf_file_path)

```


This cell will get the path for the chosen Project, and select the directory's name as a variable "Project" to be used as part of the filenames for producing files. 
```# Get the current working directory
current_directory = %pwd
# Extract the last folder from the path
last_folder = os.path.basename(current_directory)
Project = last_folder
```

Tip: 
```
%pwd .. # This will bring the current path where the current notebook is 
```

### Reading the input file with data (the database)
Users have 2 main situations:
1. Work with a unique list of compounds
* This would be the case for a visualization of the chemical space of a list of structures.
* The reason why the InCHI Key is added here is because of the uniqueness of InCHI Key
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

### Combine different lists of compounds
* The next cell only needs to be done if the user is working with 2 lists of compounds where they will be combined and compared (situation #2)
```
def merge_dataframes(df_list, key_column):
    # Merge the dataframes using pivot_table
    merged_df = pd.concat(df_list, axis=0, ignore_index=True)
    merged_df = merged_df.pivot_table(index=key_column, aggfunc='first').reset_index()
    # Create the additional columns
    for i, df in enumerate(df_list):
        col_name = f"additional_column_{i+1}"
        merged_df[col_name] = merged_df[key_column].isin(df[key_column]).astype(int)
    # Fill missing values with 0
    merged_df = merged_df.fillna(0)

    return merged_df

# Combine both dataframes
merged_df = merge_dataframes([df_target,df_ChEMBL], 'InchiKey')
df_Interest = merged_df.loc[merged_df['additional_column_1'] & merged_df['additional_column_2'] == 1]
print(f"Size of the merged structure databases: df_target + df_ChEMBL ({df_target.shape[0]+df_ChEMBL.shape[0]}) = {merged_df.shape[0]}")
print(f"Size of the original structure database to study: {df_target.shape[0]}")
print(f"Size of the ChEMBL structure database used as seed for compounds of interest: {df_ChEMBL.shape[0]}")
print(f"How many compounds can be promptly identified as compounds of interest (co-occurring in both databases): {df_Interest.shape[0]}")
```


### Define Compounds of Interest as compounds that appear to be part of both lists of compounds
* The next cell only needs to be done if the user is working with 2 lists of compounds where they will be combined and compared (situation #2)
* This can promptly help with bioactivity dereplication

```
df_Interest = merged_df.loc[merged_df['additional_column_1'] & merged_df['additional_column_2'] == 1]
print(f"How many compounds can be promptly identified as compounds of interest (co-occurring in both databases): {df_Interest.shape[0]}")
```

### Adding information on Drug Indications according to ChEMBL
* Users might want to add information that was not directly filtered from ChEMBL.
* This can help add value to a given sample/taxon

```
%cd ../../Structure_Similarity_Chemoinformatics-main/CHEMBL
Drug_indication = pd.read_csv("drug_indication_072023_phase2up_smallmolecules.csv", sep=";")
print(f"Number of Drug Indications from CHEMBL: {Drug_indication.shape[0]}")
os.chdir(current_directory)
```


### Add Drug Indication information to the list of Compounds of Interest 
```
# Merge the DataFrames based on 'molecule_chembl_id' column
Efo_Terms = Drug_indication.merge(df_Interest, on='molecule_chembl_id', how='inner')

Efo_Compounds = Efo_Terms[["molecule_chembl_id","EFO Terms","Parent Molecule Name","Np Likeness Score","Max Phase for Indication","InchiKey"]]
Efo_Compounds.to_csv('Drug_indications_for_coocurring_compounds.csv', sep=";",index=False)
print(f"A new CSV file is saved for the drug indications of those compounds ({df_Interest.shape}) that co-occur in both databases.")
```


### Plot a Word Cloud for the Drug Indications based on the Compounds of Interest
* This can promptly help with bioactivity dereplication
```
from collections import Counter

# Filter out None values from 'efo_term' column
Efo_Compounds = Efo_Compounds.dropna(subset=['EFO Terms'])

# Count the occurrences of each string in 'efo_terms' column
efo_counts = Counter(Efo_Compounds['EFO Terms'])

# Word Cloud for 'efo_term'
plt.figure(figsize=(10, 6))
wordcloud = WordCloud(width=800, height=400, background_color='white').generate_from_frequencies(efo_counts)
plt.imshow(wordcloud, interpolation='bilinear')
plt.axis('off')
plt.title('Word Cloud for EFO Terms')
# Save the image with high resolution
plt.savefig('Word_Cloud_for_EFO_Terms_for_Cooccurring_Drugs.png', dpi=300)
plt.show()
```


### Adding Basic Chemical Information
* Users might want to add information to their database by including some basic molecular descriptors:
   * SlogP
   * Molecular Weight
   * Molecular Weight-1.007824 (for the [M-H]-)
   * Molecular Weight+1.007824 (for the [M+H]+)
   * Molecular Weight+22.98977 (for the [M+Na]+)
   * Molecular Weight+38.96370 (for the [M+K]+)
   * InCHI
   * InCHI key (this was done before)


```
# How to get INCHI, INCHIKey, and Exact Mass (molecular weigth) from a series of SMILES
mform = []
mw2 = []
mw_pH2 = []
mw_pNa2 = []
mw_pK2 = []
mw_nH2 = []
m11 = []

for mol in merged_df['SMILES']: # for-loop in every row to use the 'smiles' entrees 
    mform1 =  CalcMolFormula(Chem.MolFromSmiles(mol)) # calculate the exact molecular weigth 
    mform.append(mform1) # create a list of exact molecular weigth 
    
    mw = Descriptors.ExactMolWt(Chem.MolFromSmiles(mol)) # calculate the exact molecular weigth 
    mw2.append(mw) # create a list of exact molecular weigth 
      
    mw_nH = Descriptors.ExactMolWt(Chem.MolFromSmiles(mol)) - 1.007824 # calculate the exact molecular weigth 
    mw_nH2.append(mw_nH) # create a list of exact molecular weigth 
    
    mw_pH = Descriptors.ExactMolWt(Chem.MolFromSmiles(mol)) + 1.007824 # calculate the exact molecular weigth 
    mw_pH2.append(mw_pH) # create a list of exact molecular weigth 
    
    mw_pNa = Descriptors.ExactMolWt(Chem.MolFromSmiles(mol)) + 22.98977 # calculate the exact molecular weigth plus Na
    mw_pNa2.append(mw_pNa) # create a list of exact molecular weigth 
    
    mw_pK = Descriptors.ExactMolWt(Chem.MolFromSmiles(mol)) + 38.96370 # calculate the exact molecular weigth plus K
    mw_pK2.append(mw_pK) # create a list of exact molecular weigth 
    
    m1 = Chem.MolToInchi(Chem.MolFromSmiles(mol)) # produce the INCHI formula
    m11.append(m1) # create a list of INCHI formula
    
merged_df['MolFormula'] = mform      # include the newly created lists into the DataFrame
merged_df['Inchi'] = m11
merged_df['MolWeight'] = mw2
merged_df['MolWeight-1H'] = mw_nH2
merged_df['MolWeight+1H'] = mw_pH2
merged_df['MolWeight+Na'] = mw_pNa2
merged_df['MolWeight+K'] = mw_pK2

# save .CSV file with the datafile2 (extended version)
merged_df.to_csv(Project + '_'+ Target +'_extended.csv')
print(f"A new CSV file was saved with all the structures in both databases with additional valuable information, to list: Molecular Formula, Inchi code, Molecular Weight, expected m/z values for [M-H]-, [M+H]+, [M+Na]+, and [M+K]+.")
```


### Creating useful file for third-party tools
* NPClassifier: https://pubs.acs.org/doi/10.1021/acs.jnatprod.1c00399
```
# Constructing the .csv file to be submitted to NPClassifier 
df_NPclassifier0 = merged_df[["InchiKey","SMILES"]]
df_NPclassifier0.to_csv(Project + '_for_NPClassifier.csv', index = False)
```

##### Plot occurrence of classifications from NPclassifier
```
import matplotlib.pyplot as plt
import seaborn as sns

df_NPclassifier_data = pd.read_csv("NPCLASSIFIER.tsv", sep=";")

Category = 'pathway_results'

# Count the frequency of each class
class_counts = df_NPclassifier_data[Category].value_counts()

# Creating a bar plot for class distribution
plt.figure(figsize=(10, 10))
sns.barplot(x=class_counts.values, y=class_counts.index, palette="viridis")
plt.title(f'Distribution of {Category} in the Dataset')
plt.xlabel('Frequency')
plt.ylabel('Class')
plt.show()
```

##### Plot occurrence of classifications from NPclassifier
```
import matplotlib.pyplot as plt
import seaborn as sns

Category = 'pathway_results'

# Count the frequency of each class
class_counts = df_NPclassifier_data[Category].value_counts()

# Creating a bar plot for class distribution
plt.figure(figsize=(10, 10))
sns.barplot(x=class_counts.values, y=class_counts.index, palette="viridis")
plt.title(f'Distribution of {Category} in the Dataset')
plt.xlabel('Frequency')
plt.ylabel('Class')
plt.show()
```

##### Plot interactive scatterplot with occurrence of two categories from NPclassifier
```
import plotly.express as px
import numpy as np
# Assuming 'scatter_data' is already prepared as before
scatter_data = df_NPclassifier_data.groupby(['class_results', 'superclass_results', 'pathway_results']).size().reset_index(name='count')
scatter_data['log_count'] = np.log1p(scatter_data['count'])

# Creating an interactive scatter plot with Plotly
fig = px.scatter(scatter_data, x='pathway_results', y='class_results', size='log_count',
                 hover_data=[ 'superclass_results'],  # Additional details to show on hover
                 title='Interactive Scatter Plot with Spot Sizes Representing Occurrences')

# Adjusting layout
fig.update_layout(xaxis_title='Class Results',
                  yaxis_title='Pathway Results',
                  xaxis_tickangle=-45)

# Show the plot
fig.show()
```

##### Plot Sunburst plot with occurrence of categories from NPclassifier
```
import plotly.express as px

# Preparing the data for the Sunburst plot
sunburst_data = df_NPclassifier_data.groupby(['pathway_results', 'superclass_results', 'class_results']).size().reset_index(name='count')

# Creating a Sunburst plot
fig = px.sunburst(sunburst_data, path=['pathway_results', 'superclass_results', 'class_results'], values='count',
                  title='Sunburst Chart of Pathway, Superclass, and Class')

# Show the plot
fig.show()
```

##### Plot clustering "circular plot" with occurrence of categories from NPclassifier
```
import plotly.express as px

# Assuming 'data_cleaned' is prepared as before
circular_packing_data = df_NPclassifier_data.groupby(['pathway_results', 'superclass_results', 'class_results']).size().reset_index(name='count')

# Creating a circular packing plot
fig = px.treemap(circular_packing_data, path=['pathway_results', 'superclass_results', 'class_results'], values='count',
                 title='Circular Packing Chart of Pathway, Superclass, and Class')

# Show the plot
fig.show()
```

* Compound annotation (Level MS1) on MZMine (https://www.nature.com/articles/s41587-023-01690-2)
```
# Create the Custom database for MZMine MS1 match
df_MZmine = datafile2[['MolWeight+1H','MolFormula','lotus_id']]
df_MZmine['Retention Time'] = 0
df_MZmine['ID'] = range(1, len(df_MZmine) + 1)
# ATTENTION - get the expected positive m/z ([M+H]+) when used for positive mode, and the opposite for negative mode
df_MZmine2 = df_MZmine[['ID','MolWeight+1H','Retention Time','lotus_id','MolFormula']]
df_MZmine2 = df_MZmine2.rename(columns={'MolWeight+1H': 'm/z', 'lotus_id': 'identity', 'MolFormula': 'Formula'})

df_MZmine2.to_csv(Project + '_MZMine_CustomeDB_POS.csv',index=False)
```

* Compound annotation on NMRfilter (https://pubs.rsc.org/en/content/articlelanding/2019/FD/C8FD00227D  https://link.springer.com/article/10.1007/s11306-020-01748-1)
```
# Create the Candidate structures file for the NMRfilter
df_NMRfilter= datafile2[['lotus_id','SMILES']]

df_NMRfilter = df_NMRfilter.rename(columns={'lotus_id': 'Mol_ID'})
df_NMRfilter.to_csv('candidates.csv', sep=";",index=False)
```

### Running the similarity

```
# create the column 'Molecules' with the structures for each SMILES entree at the column 'SMILES_parent'
PandasTools.AddMoleculeColumnToFrame(merged_df,'SMILES','Molecule',includeFingerprints=True)
print([str(x) for x in  merged_df.columns])

merged_df2 = merged_df

# Function to calculate Morgan fingerprint
def get_morgan_fingerprint(mol):
    return Chem.GetMorganFingerprintAsBitVect(mol, 2)

# Produce a hashed Morgan fingerprint for each molecule
merged_df2['mfp2'] = merged_df2['Molecule'].apply(get_morgan_fingerprint)

# Function to calculate similarity between Morgan fingerprints
def calculate_similarity(fp1, fp2):
    return DataStructs.DiceSimilarity(fp1, fp2)

# One can compare the similarity between every possible pairs of molecules in the list
# This takes time to run
for r in merged_df2.index:
    colname = merged_df.at[r, 'InchiKey']
    merged_df2[colname] = merged_df2['mfp2'].apply(lambda x: calculate_similarity(x, merged_df2.at[r, 'mfp2']))

Mol_ID_values = merged_df2.loc[:,"InchiKey"]
Mol_ID_values # visualization

# The table of similarity. Note the diagonal (=1)
Mol_ID_values_list = Mol_ID_values.tolist()
simTable = merged_df2[[*Mol_ID_values_list]] # simTable
simTable2 = simTable.iloc[:(len(Mol_ID_values_list))]
simTable2.head(2)

print(f"SimTablet2 is the square matrix (with a diagonal = 1, {simTable2.shape}) with all the similarities calculated between every pair of structures.")
```

* Calculate the correlation matrix and reshape it into 3 columns
   The parameter Corr_Threshold can be modified be the user as needed. The default is 0.85 to filter only similarity values over 0.85.
```
Corr_Threshold = 0.85

# calculate the correlation matrix and reshape into 3 columns
simTable2_corr = simTable2.corr().stack().reset_index()

# rename the column headers
simTable2_corr.columns = ['SOURCE', 'TARGET', 'CORRELATION']

# create a mask to identify rows with duplicate features
mask_dups = (simTable2_corr[['SOURCE', 'TARGET']].apply(frozenset, axis=1).duplicated()) | (simTable2_corr['SOURCE']==simTable2_corr['TARGET']) 

# apply the mask to clean the correlation dataframe
simTable2_corr2 = simTable2_corr[~mask_dups]
simTable2_corr2

# Keep only correlation over a threshold and remove self correlation (cor(A,A)=1)
links_filtered=simTable2_corr2.loc[ (simTable2_corr2['CORRELATION'] > Corr_Threshold) & (simTable2_corr2['SOURCE'] != simTable2_corr2['TARGET']) ]
 
# Build your graph
G=nx.from_pandas_edgelist(links_filtered, 'SOURCE', 'TARGET')
nx.from_pandas_edgelist(links_filtered, 'SOURCE', 'TARGET')
links_filtered.head(3)

# Plot the network:
#nx.draw(G, with_labels=True, node_color='orange', node_size=400, edge_color='black', linewidths=1, font_size=15)

# save .CSV file (3 columns file) with the network for e.g. Cytoscape
links_filtered.to_csv(Project + '_DB_compounds_Similarity_'+ str(Corr_Threshold) +'.csv', sep=";", index=False)
print(f"Done! Now that we have saved the similarity table as a 'Source', 'Target', and 'Interaction' (3 column) table with {len(Mol_ID_values.index)} rows.")
```

### Filtering only similarity networks that has compounds from the target list of compounds
```
# Filter links_filtered based on the 'InchiKey' column in df_target
filtered_links_Target = links_filtered[links_filtered['SOURCE'].isin(df_target['InchiKey']) |
                                links_filtered['TARGET'].isin(df_target['InchiKey'])]

# save .CSV file (3 columns file) with the network for e.g. Cytoscape
filtered_links_Target.to_csv(Project + '_filtered_links_Target_'+ str(Corr_Threshold) +'.csv', sep=";", index=False)
print(f"Done! Now that we have saved the similarity table with compounds that are present in the {Project} database.")
```


### Add value for the compounds/taxon by adding Drug Indication for similar compounds

```
compounds_similar_source = df_ChEMBL.merge(filtered_links_Target,left_on='InchiKey',right_on='SOURCE',how='inner')

# Merge with 'TARGET' column from filtered_links_Target
compounds_similar_target = df_ChEMBL.merge(filtered_links_Target,left_on='InchiKey',right_on='TARGET',how='inner')
# Concatenate the two DataFrames
Compounds_similar = pd.concat([compounds_similar_source, compounds_similar_target], ignore_index=True)
# Drop the redundant 'SOURCE' and 'TARGET' columns
Compounds_similar = Compounds_similar.drop(columns=['SOURCE', 'TARGET', 'CORRELATION'])
# Filter and delete rows with repeating 'molecule_chembl_id'
Compounds_similar = Compounds_similar[~Compounds_similar['molecule_chembl_id'].duplicated()]

print(f"Number of compounds similar to those in TARGET {Compounds_similar.shape}")

# Merge the DataFrames based on 'molecule_chembl_id' column
Efo_Terms = Drug_indication.merge(Compounds_similar, on='molecule_chembl_id', how='inner')
print(Efo_Terms.shape)
Efo_Terms.head(1)

Efo_Compounds = Efo_Terms[["EFO Terms","Parent Molecule Name"]]
Efo_Compounds.to_csv(Project + '_Efo_Compounds.csv', sep=";", index=False)
print(f"Done! Now that we have saved the Efo Term Compounds table with compounds that are similar to the expected compounds.")
```



### Plot a Word Cloud for the Drug Indications based on ChEMBL compounds that are similar to those from the target list
* This can promptly help with bioactivity dereplication
```
from collections import Counter

# Filter out None values from 'efo_term' column
Efo_Compounds = Efo_Compounds.dropna(subset=['EFO Terms'])

# Count the occurrences of each string in 'efo_terms' column
efo_counts = Counter(Efo_Compounds['EFO Terms'])

# Word Cloud for 'efo_term'
plt.figure(figsize=(10, 6))
wordcloud = WordCloud(width=800, height=400, background_color='white').generate_from_frequencies(efo_counts)
plt.imshow(wordcloud, interpolation='bilinear')
plt.axis('off')
plt.title('Word Cloud for EFO Terms')
# Save the image with high resolution
plt.savefig('Word_Cloud_for_EFO_Terms_for_SIMILAR_Drugs.png', dpi=300)
plt.show()

```
Example:
![Untitled](https://github.com/RicardoMBorges/DBsimilarity_v2/assets/15653685/4b0c5df0-8977-4008-b1ae-47bd14facec2)



### Searcing for the interesting species/taxon from the compound similarity routine.
* The taxon information is originally present on the target list of compounds (as a columns "Unordered_taxonomy") and it needs to be added to the network matrix 
* The content of the column "Unordered_taxonomy" must be separated into different columns for each taxon
* Then, only species names are kept, excluding the genus which would add up the information for each species under it.
```
# Merge for 'SOURCE' column
merged_source = pd.merge(links_filtered, merged_df[[
    "InchiKey","DOI","Unordered_taxonomy"]]
                         , left_on='SOURCE', right_on='InchiKey', how='left')
# Merge for 'TARGET' column
merged_target = pd.merge(links_filtered, merged_df[[
    "InchiKey","DOI","Unordered_taxonomy"]]
                         , left_on='TARGET', right_on='InchiKey', how='left')

# Combine the results using logical OR
combined_merged = merged_source.combine_first(merged_target)
combined_merged.to_csv(f"{Project}_filtered_links_Target_0.85-2_tax.csv", sep=";")

# Remove duplicate rows based on the "InchiKey" column
combined_merged2 = combined_merged.drop_duplicates(subset=["InchiKey"])

# create a new dataframe with dummy variables for each unique value in the Unordered_taxonomy column
df_taxon = combined_merged2['Unordered_taxonomy'].str.get_dummies(sep=',')

# join the new dataframe with the original dataframe
#df_taxon = filtered_combined_merged2.join(df_taxon0)

# write the new dataframe to a new CSV file
df_taxon.to_csv('datafile_taxon.csv', index=False, sep=";")

# Convert the counts to a dictionary for the WordCloud
sums = df_taxon.sum()
wordcloud_dict = sums.to_dict()

# Filter out words with only one string
wordcloud_dict = {word: count for word, count in wordcloud_dict.items() if len(word.split()) > 1}

# Generate the word cloud
wordcloud = WordCloud(width=800, height=400, background_color='white').generate_from_frequencies(wordcloud_dict)

# Display the word cloud
plt.figure(figsize=(10, 5))
plt.imshow(wordcloud, interpolation='bilinear')
plt.axis('off')
plt.title('Species/Taxon Word Cloud')
plt.show()
# Save the image with high resolution
plt.savefig('Word_Cloud_for_Species_with_compounds_similar_to_the_ChEMBL.png', dpi=300)
plt.show()
```
Example:

![F-BfPaMXwAA2NOU](https://github.com/RicardoMBorges/DBsimilarity_v2/assets/15653685/4d940fd1-13f7-4a92-8e6f-f3a338ef351a)




```

```



### Check also:
* NMRfilter: Applying NMR compound identification using NMRfilter to match predicted to experimental data
        https://link.springer.com/article/10.1007/s11306-020-01748-1

* DAFdiscovery: Data Fusion-based Discovery (DAFdiscovery) pipeline to aid compound annotation and bioactive compound discovery across diverse spectral data
        https://analyticalsciencejournals.onlinelibrary.wiley.com/doi/abs/10.1002/pca.3178
