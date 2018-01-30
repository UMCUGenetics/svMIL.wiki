# Model description

![](https://github.com/UMCUGenetics/integrative-omics/blob/master/img/annotatorModel.png)

_Note 1_: none of the current conventions and model choices are definite, and can be changed if required. Please make a mention or open an issue on GitHub to let everyone know if you have good ideas about how to improve the model. 

_Note 2_: all class names should correspond to the names of the files for clarity. E.g., the Annotator class should be found in annotator.py. Conventionally, in Python, class names are capitalized, but their corresponding file name are not. 

_Note 3_: all class-specific documentation should be written in the corresponding file. Examples of how I define the documentation using docstrings can be found in TemplateFeatureHandler.py. 

## Input data format

**Format**: tab-delimited <br />
**Filetype**: not defined, any flat file like .txt <br />
**Columns**: <br />

chr1	- First chromosome the variant is located on <br />
s1	- Start position of the variant on the first chromosome <br />
e1	- End position of the variant on the first chromosome <br />
chr2	- (required only for SVs) Second chromosome the variant is located on <br />
s2	- (required only for SVs) Start position of the variant on the second chromosome <br />
e2	- (required only for SVs) End position of the variant on the second chromosome <br />
somatic - (required only for SNVs/SNPs) Value can be yes/no depending on the variant type <br />

_Note 4_: the input data supports SVs, SNVs and SNPs. The column order is not relevant, other columns can be present but are not yet used by the model.

**Example files**: TP.txt (true positive SVs) and TN.txt (true negative SVs). <br />

## How positions are defined for SVs, SNVs and SNPs depending on the input file

chr1, s1 and e1 are required fields for all variant types. For SVs, chr2, s2 and e2 are required fields. 

For SVs, if chr1 == chr2, the s1 position is the start of the SV, and e2 is the end of the SV (e1 and s1 are used for confidence intervals). In case of translocations, s1 and e1 are the start and end positions on the first chromosome, and s2 and e2 are the start and end positions on the second chromosome.

To work with SNVs and SNPs, I made the following changes in main.py:

    - as chr2 is not applicable, copy the value of chr1 to chr2 <br />
    - copy the value of s1 and e1 are s1, and s2 and e2 are e1. In this way, confidence intervals could be allowed   for SNPs/SNVs. <br />
    - a header called 'somatic' is required, which can have the values yes/no, and is used to determine if the value is a SNP or SNV. <br />

A 'regionType' is provided to the model (together with chr1, s1, e1, chr2, s2 and e2), which is 'SV' if the variant has both a chr1 and chr2 defined in the original input file, and if not, is 'SNV' if somatic = yes, and 'SNP' if somatic = no. Any other columns in the file are optional, but are currently not used by the model.

## Output data format

**Format**: tab-delimited <br />
**Filetype**: .txt <br />
**Columns**: <br />

chr1	- First chromosome the variant is located on <br />
s1	- Start position of the variant on the first chromosome <br />
e1	- End position of the variant on the first chromosome <br />
chr2	- Second chromosome the variant is located on <br />
s2	- Start position of the variant on the second chromosome <br />
e2	- End position of the variant on the second chromosome <br />
feature1 - Value of the first feature <br />
featureN - ... <br />

_Note 5_: each feature column will need to have a suitable name and will be defined as the project continues. Ref to where definitions and documentation should go

## Settings file

**Format**: Python file <br />
**Filename**: settings/settings.py <br />
**How to use**: Settings should be grouped for clarity. For example, more general settings can be in a group called 'general', or output file-specific settings can be in a group called 'outputFiles'. Each group is a Python dictionary, in which the keys represent the name of the setting, and the values are the setting value. From within a python script, settings can be loaded as follows (which needs to be done in every file that uses the settings):

```
#First we load the settings file into Python
import sys 
sys.path.append('settings/') #Add the path where the settings are located
import settings #import the settings.py from the settings folder`

annotationOutputFile = settings.outputFiles['annotationOutputFile'] #from the settings, load the value of the setting 'annotationOutputFile' from the outputFiles group. 
```


_Note 6_: for clarity, I think it is best to keep all settings in one file, while grouped by their purpose. 

## Model definition

The **main** function accepts one input file in the format described above. The variants will be extracted from the file and provided to the **Annotator** class. 

The **Annotator** class is responsible for: <br />
1.	Connecting to the database from which the annotations will be requested <br />
2.	Requesting the annotations from the database <br />
3.	Re-formatting the annotations into a human-readable output format <br />
4.	Writing the annotated variants to an output file (see definitions above) <br />

The **DatabaseConnector** class is called from the **Annotator** class, and is responsible for making a connection to the desired database. It serves as an abstraction layer between the **Annotator**, which should not need to know anything about databases, and the actual database handlers (**Neo4J**, **FlatFileDb** or **Virtuoso**), which can speak directly to the database. The **DatabaseConnector** will read the settings file to see which database it should establish a connection with, and then instantiate the right database handler. In this model, it is very easy to switch to a different database, without having to update existing code. All that needs to be done is to update the settings file. 
The **DatabaseConnector** returns a handle to the desired database handler to the **Annotator**, who can then directly ask for a specific annotation from the database, without needing to know which database it is speaking to. 

**Neo4J** (deprecated), **FlatFileDb** and **Virtuoso** (this one is not there yet) are database handlers which can speak directly to a database. They know how to make a connection, query, they know how queries are formatted for their specific database type, and they know how to interpret them. In this way, there is no other part of the code where queries need to be defined, and switching to a different database type does not leave database-specific code lying around in other classes. 

**TadFeatureHandler**, **GeneFeatureHandler** and **HiCFeatureHandler** (not yet implemented) are examples of classes that can format features for the right annotation format. For example, **TadFeatureHandler** can receive the input variant regions, and information about where TADs are located, and compute a number for each variant representing how many TADs it overlaps with. The **…FeatureHandler** classes are called from the **Annotator** through the respective database handler. 

An example setup could be as follows. The main function receives a list of variants. It calls the **Annotator**, which asks the **DatabaseConnector** for a connection with any database. The **DatabaseConnector** obtains from the settings file that it should connect to a flat-file based system, and returns an instance of the **FlatFileDb** class. The **Annotator** then requests annotations for the input variants related to for example TADs and genes. It asks the database handler that it received (instance of **FlatFileDb**) to first compute TAD features. **FlatFileDb** then knows where to find TADs, and reads the TAD-related data from a flat file. It makes an instance of the **TadFeatureHandler**, and provides it with the variants and the read TAD data. **TadFeatureHandler** will then for each variant compute for example how many TADs it overlaps with, and returns this number per SV to the **FlatFileDb**, which in turn returns it to the **Annotator** class. The same process is repeated for genes, which instead calls the **GeneFeatureHandler**. When all features have been computed, the **Annotator** will combine these into a matrix and writes it to an output file. 

## Templates

_Note 7_: below is a general description of how to use the code. For the exact function calls, inputs and outputs, please refer to the documentation in the templates and the actual classes. 

If you wish to add new features/annotations to the model, you will need to do two things:

1.	Make a new **…FeatureHandler** class (or add a new function to an existing one if the type of feature is similar).  <br />
2.	Add a function to the database handler(s) that will instantiate your new class.<br />
3.	Make a call to the function defined in step 2 from the **Annotator** class. <br />
4.	Combine your features with the feature matrix in the **Annotator** class. <br />

In step 1, a new **…FeatureHandler** class can be generated from an existing template, called **TemplateFeatureHandler.py**. In this file, the basic outline and exact requirements for your class are defined. Other than these requirements, you can add whatever you wish to the class to compute your feature(s). Save the file with a sensible name. For example, we make a class called **TadFeatureHandler** to compute TAD-related features. In the class, the example function **computeOverlappingTads** will compute and return the number of TADs that each variant overlaps with.
 
```
class TadFeatureHandler:

	#Compute the annotations for TADs
	def annotate(self, variants, TADs, enabledFeatures = None):
		
		overlappingTads = computeOverlappingTads(variants, TADs)
		
		#Other functions... 
		
		return overlappingTads
		
	def computeOverlappingTads(self, variants, TADs):
	
		#do something with overlapping ... 
		
		return overlappingTads
```

In step 2, we define a function that will call our **computeOverlappingTads** function from a database handler. For example, if we are working with the flat-file based model, we can define a function called **computeTadFeatures** in the **flatFileDb** file. All that this function will do is instantiate the **TadFeatureHandler** class, and call the function **computeOverlappingTads** (and any other features if you defined more). All annotations should be returned.

```

def computeTadFeatures(self, variants): 		 	
	tadFeatureHandler = TadFeatureHandler()
	TADs = getTADs() #Obtain the TADs, in this example from a flat file 	
	annotations = tadFeatureHandler.annotate(variants, TADs) 		 	
	return annotations

```

In step 3, we make the function call to the **computeTadFeatures** function to get the annotations. 

```
tadFeatures = self.databaseConnector.database.computeTadFeatures(variants)
```

In step 4, the new features/annotations should be merged with existing annotations. 

```
allFeatures = dict(existingFeatures.items() + tadFeatures.items())
```



