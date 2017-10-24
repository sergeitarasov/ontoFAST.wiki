# Installation
To install and run `ontoFAST` efficiently you need to have [RStudio](https://www.rstudio.com/) software and [devtools](https://cran.r-project.org/web/packages/devtools/index.html) package installed. As soon as `RStudio` is installed, the `devtools` can be intalled by executing the follwoing code from within `RStudio`.
```{r}
# !!! uncomment to run
# install.packages("devtools")
# library("devtools")
```
Now, the package `ontoFAST` can be directly installed from the [ontoFAST repository](https://github.com/sergeitarasov/ontoFAST) at GitHub.

```{r, message=FALSE, warning=FALSE}
# !!! uncomment to run
# install_github("sergeitarasov/ontoFAST")
 library(ontoFAST)
```

# The workflow

The workflow of `ontoFAST` consists of the following steps:

1. Read in required ontology and character statements
    + Ontology can be in `.obo` file format or `.Rmd` R file format. The `.obo` files can be downloaded from [BioPortal](https://bioportal.bioontology.org/ontologies) or other repositories.
    + Characters statements must be in table format which you can import in `R` as a `.csv` file. If you have your character matrix in `nexus` or `tnt` fromat open it up in `Mesquite` and copy character statements to e.g., `Excel` spreadsheet, then save it as `.csv` file. The example of the table file format for character atatements:

|   |CHARACTER_STATEMENTS               |STATE_1 |STATE_2                       |
|:--|:----------------------------------|:-------|:-----------------------------|
|1  |Ocellar corona                     |absent  |present                       |
|2  |Supraantennal groove or depression |absent  |present, accommodating scapes |
|3  |Notch on medial margin of eye      |absent  |present                       |

    
2. Run automatic annotation of characters with ontology using `ontoFAST` functions. This step is optional and can be skipped if not required.
3. Run `ontoFAST` intereactively to make *de novo* character abnnotations, post-process automatic annotations or edit some previous annotations. The interactive mode visualizes the ontology as a network thus providing a convenient way to navigate through it.
4. As soon as annotations are done you can:
    + vizualize annotations using the [sunburst plots](https://bl.ocks.org/kerryrodden/7090426) or export them to [Cytoscape](http://www.cytoscape.org/?gclid=Cj0KCQjwprbPBRCHARIsAF_7gDYZQVw7nJyt7jJNkQJZtr9AoMCkzPlWF_X5OMrqtPAA4P-yT4m69l0aAiBTEALw_wcB) to vizualize the network structure.
    + query annotations using in-built `ontoFAST` functions.
5. Save your results.


# Working with ontoFAST
## Step 1: reading in data

First, we need to read in the required ontology and character statements. This can be done using either **(a)** in-built functions to process ontology and characters or **(b)** manull wayt to create the rquired ontology object. The latter can be usful if finer tuning of information stored in ontology is needed. 

### (a) Quick way to process data

Let's first read in ontology. In this example, I use Hymenoptera anatomy ontology that is available as embedded data set:
```{r}
hao_obo<-HAO
```
Alternatively ontology can be parsed directly from `.obo` file using `get_OBO` function from `ontologyIndex` package.
```{r}
hao_obo=get_OBO(system.file("data_onto", "HAO.obo", package = "ontoFAST"),
                extract_tags="everything", propagate_relationships = c("BFO:0000050", "is_a"))

```
The `hao_obo` object is a list with numerous sublists which contain information of ontology terms and relatinships.

Not, let's read in character statements. I prefer using a simple table format to store characters and their states. So, it can be imported in R for example using `read.csv` function. Here, I use embedded data set from Sharkey et.al. (2011). This data sets contains 392 characters. It also available as both embedded R data set and a `.csv` file.
```{r}
# R embedded data set
Sharkey_characters<-Sharkey_2011

# csv file
Sharkey_characters<-read.csv(system.file("data_onto", "Sharkey_2011.csv", package = "ontoFAST"), header=T,  stringsAsFactors = F, na.strings = "")
```
The automatic processing of data can be done using `onto_process` function. This function extends `hao_obo` object by automatically parsing synonyms, character statements and character IDs. Next, it performs automatic annotation of character statements with ontology terms.
```{r}
hao_obo<-onto_process(hao_obo, Sharkey_characters[,1], do.annot = T)
```
The automatic processing of data is done. Now, you can proceed to the interactive editing of your data. See the **step 2**.


### (b) Manual way to process data
Manual processing assumes that all elements of ontology object have to created manually. See the structure of ontology object here.
First, let's read ontology and characters
```{r}
hao_obo<-HAO
Sharkey_characters<-Sharkey_2011
```
Let's create IDs which will be used to call the characters. We keep all our data in `ontologyIndex` (here `hao_obo`) object that stores the entire ontology.
```{r}
id_characters<-paste("CHAR:",c(1:392), sep="")
hao_obo$id_characters<-id_characters

```
Now, let's add character statements to `hao_obo` and associate them with IDs.
```{r}
name_characters<-Sharkey_characters[,1]
names(name_characters)<-id_characters
hao_obo$name_characters<-name_characters
```
To make automatic annotation more efficient, we can use the synonyms of terms in the ontology. The synonyms are stored in `hao_obo$synonym` but they have to be preprocessed to be available for automatic annotation. To do it we use `syn_extract()` function.
```{r}
hao_obo$parsed_synonyms<-syn_extract(hao_obo)
```
Now, we can run the automatic annotation. You can skip this step if you do not want to use synonyms.
```{r}
hao_obo$auto_annot_characters<-annot_all_chars(hao_obo, use.synonyms=TRUE, min_set=TRUE)
```
The manula processing is done, so you cna proceed to the interactive vozualization (the next step).

## Step 2: running ontoFAST interactively
To run `ontoFAST` interactively, we to create the global `shiny_in` object that will store all the annotations and associated data. To create `shiny_in` object use the `hao_obo` object created previosuly, `make_shiny_in` function, and the assignment operator `<<-`.

```{r}
shiny_in<<-make_shiny_in(hao_obo)
```
Now we can run ontoFAST interactively by executing the line below. It may take a few seconds until all characters are loaded. The function `runOntoFast()` automatically takes in `shiny_in` object to display annotations and ontology. All changes made during intereactive session get automatically saved in `shiny_in`.
```{r}
# !!! uncomment to run
# runOntoFast()
```
By default `ontoFAST` displays all the characters in the data set. Using argument `nchar=N` you my restrict the visualization to `N` characters. You may also use ontoFAST as an ontology browser without loading characters by specifying argument `show.chars=FALSE`.

Here is a quick guide to the intereactive mode of the `ontoFAST`.
