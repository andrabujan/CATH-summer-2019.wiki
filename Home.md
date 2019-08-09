

# Welcome to the CATH-summer-2019 wiki!


This page is dedicated to the best approach to naming various superfamilies. Here, you will find a step-by-step guide on how to name CATH homologous superfamilies and how to write comprehensive descriptions, including some general naming guidelines, as well as issues to pay attention to when naming or re-naming a superfamily. Happy SFam naming!


## How to Name Superfamilies and How to Write a Good Description - A Step By Step Guide

### 1. Getting Started - Choose a Superfamily 

If you're new to CATH, welcome!  If not, welcome back! If you need a refresher on what a superfamily is or how the CATH hierarchy works, feel free to browse through these nice resources on the CATH website (http://www.cathdb.info/wiki/doku/?id=tutorials:index, [1]) 

So, what is a superfamily? Long story short, a homologous superfamily in CATH groups together protein domains which are thought to share a common ancestor and can therefore be described as homologous. This 'definition' will be useful to keep in mind in particular when you are choosing a name for the superfamily, as it needs to be as general as possible in order to include most of (preferably all) the protein domains within the superfamily, but at the same time, it also needs to be unique, concise and relatively short and easy to read/understand. Coming up with a name might seem a daunting task at first but after you go through a few examples and practice a bit yourself, it will slowly start to become an easier process in time.

The first step is to find a superfamily that you want to name. You might ask yourself 'Why can't I just choose a superfamily at random?' but as you will see, it might be quite tricky to find a suitable name for some of them, so the following steps will hopefully give you an idea on how to select a superfamily that might be easier to name. Please note that this workflow is what I generally do during the superfamily naming process, so you might find other resources that you would prefer to use, or you might want to take some of the steps in a different order, or might not check some of the resources I've described at all; don't worry, as long as you stick to the naming guidelines, everything will be alright!

> 1. start at the Superfamily list, and select the 'Superfamilies with no original name' tab
* this option will filter out the superfamilies that currently have no name in CATH (so they appear as numbers only, for example 2.40.40.70)
* the main priority (at the moment) is to name superfamilies with no original name and write an appropriate description to the larger and more important superfamilies
* however, if you are curious you can also check the other tab called 'Superfamilies with original name'
     * this tab sorts superfamilies that currently have a name in CATH
     * here might be a lot of cases where these superfamilies have names that do not correspond to the guidelines
     * if you see any typos or 'forbidden words' you can select the superfamily and make the corresponding changes
     * most of the superfamilies in this category will have no descriptions associated with them.
* ideally, we don't want to name superfamilies of uncharacterised proteins or DUFs (domain of unknown function) as they are not a top priority

> 2. sort by %shared proteins or % shared residues
* usually if %shared proteins and %shared residues >=70-80% => good mapping
* you can sort the superfamilies by %shared proteins and start naming those superfamilies
* there might be superfamilies that have a good %shared residues score, but the %shared proteins; in that case, pay attention to the members of the superfamily and see if the name and the description that you have in mind are suitable for all the proteins within the superfamily

> 3. selecting a superfamily
* you may want to check medium-large superfamilies, so have a look at the FunFam Count (ideally don't go with the superfamilies that have none or 1-2 FunFams), and Sequence Count (at least 3-4 digit numbers, the larger, the better, since that means that the superfamiliy is probably more important)
* if you're new to this process, it might be a good idea to select a superfamily that has an InterPro name associated with it
* tip: I would suggest to always open the superfamily page in a new tab so you don't lose track of the superfamilies that you've already named; I usually keep a list of the superfamilies that I have named so I will know exactly which one comes next (if you want to see how my list looks, you can check the section)
* great, now the real Sfam work begins!

### 2. Familiarise Yourself with the Superfamily

> 4. check the 'Curation comments' and the 'Edit' sections
* after you've chosen the superfamily that you want to name, have a look at the 'Curation comments' section (bottom of the page) and then at the 'Edit' box (top of the page, just above the superfamily ID)
* in this way, you can see if the superfamily has been previously visited or/and annotated by another curator
* if there are no comments or changes with the superfamilies, it's good to go!
* if the superfamily has been edited by another curator and the confidence is low, or the name and description do not match our current naming criteria, you can start editing it according to the correct guidelines (in particular if the previous curator ticked the 'I have little confidence in this annotation' option)
* it might also be helpful to look at how many domains the superfamily contains to get an overall idea about the superfamily; then you can decide how you can write the description that will represent most of the domain members of that particular superfamily
     * in other words, if the superfamily contains a lot of domains and they seem to be very diverse and have a variety of functions, localisations etc, you might want to leave it for later or discuss it with someone, since it might be quite tricky sometimes to try to include everything in the description box
     * if the superfamily has fewer domains, it might be easier since you will be able to check all the articles associated with the representative domains PDBs

> 5. check the 'Keywords' tab
* these are the UniProt Keyword Pairs
* what keyword pairs are most abundant?
* from this tab, you can get an overall idea about what proteins are included in this superfamily
* remember/write down some keywords so that you'll know what to look for when reading the literature
* if the most abundant keywords are 'uncharacterised protein', please see the relevant section which describes in more detail the naming process of this type of superfamilies

> 6. check the 'SwissProt' entries
* what is UniProtKB/Swiss-Prot?
     * is a manually annotated protein sequence database, which brings together experimental results, computed features and scientific conclusions
     * here you can find annotated entries for many species, but the main focus is model organisms of distinct taxonomic groups to ensure the presence of representative members of all protein families
     * together with UniProtKB/TrEMBL, its computer-annotated supplement maintained at the European Bioinformatics Institute (EBI), UniProtKB/Swiss-Prot constitutes the UniProt knowledgebase (UniProtKB) [source: https://www.ebi.ac.uk/training/online/glossary/uniprotkbswiss-prot]
* in this tab, you can find the top 100 UniProt/SwissProt entries associated with this superfamily
     * in other words, these are the proteins/domains that the superfamily consists of
     * if you click on the ID, it will take you to the UniProt page of that protein
* it may be difficult when there are many uncharacterised proteins (see relevant section for Uncharacterised protein superfamilies)
* it may also be difficult when there is a variety of different proteins and it's hard to come up with a common, comprehensive name that will represent the superfamily, since the literature doesn't seem to specify functions or localisations for all domains
     * in this case, checking individual UniProt pages of proteins might be helpful

> 7. check the 'Species' tab
* this may be worth keeping in mind when you're writing the description; in case the domain is only relevant in e.g. viruses, bacteria, invertebrates or plants etc, then it is worth mentioning that the domain is significantly represented in e.g. arachnids, plants, bacteria, viruses etc or that the superfamily mostly comprises viral protein X
* note that this only applies when there is a significant difference in the abundance across various species (e.g. it works if it's 500 in Bacteria and only 1,3, 10 in other species, but you should reconsider it if it's 200 in Bacteria, 200 in Invertebrates, 100 in Plants and Fungi etc)

> 8. check 'GO terms' and 'Enzymes' tabs 
* these tabs are just for you to get an idea of what functions the proteins might have overall
* you don't need to mention this in the description, unless you feel like it's of utmost importance
* keep some functions in mind, they might be useful when you're reading the literature and later on when you start writing the description
* GO = Gene Ontology - this term is used to describe the biology of a gene product in any organism [source: https://www.ebi.ac.uk/training/online/glossary; you can read more about GO at http://geneontology.org/]
     * you can search through the 3 tabs here - Molecular Function, Biological Processes and Cellular Component and find out more about the functions of the protein members of the superfamily
* EC number = Enzyme Commission - this is a classification nomenclature for enzyme reactions [source: https://www.ebi.ac.uk/training/online/glossary; https://enzyme.expasy.org/ can also be a useful resource]
     * here you can find the EC codes and the enzymatic activities associated with the superfamily you chose
     * just to point out, most of the times it's just a reaction written or the description of what the enzyme does (e.g. hydrolyses something, reduces something else etc); again, you don't have to write that, it's more just for your information

> 9. also check the 'FunFams' tab when available
* FunFams refer to functional families
* the information here might be useful when naming the superfamily, as it will help you to create a unique and specific name

### 3. Coming Up with a Suggestive, Significant and Unique Name

> 10. check Pfam and InterPro for suggested names and descriptions
* these are the most essential tools for coming up with a good name for the superfamily;
* they will also help with writing the descriptions, but this will be discussed in the next section

> 11. check PDBs and access the papers that describe a certain protein/domain/motif etc
* find the figures and confirm the where the representative domain is, what it does, what name it has (if suggested by the authors of the paper)
* read the research papers available about one protein (or more) and find what it does, where the domain of interest is located, what function it has;
* also check PDB IDs links
* if there are less than 10-15 PDBs for a superfamily it is worth checking all the papers to confirm that the suggested superfamily name is good

> 12.	in difficult situations:
* search PDBe, InterPro, Pfam, or just google the structure or name or code
* ask for help, write down the issues etc

## How to Write a Good and Comprehensive Description

* don't waffle - keep it as short as possible, but write as much significant information as you can
* generally, the description should include what protein(s)/domain(s)/region(s)/motif(s) etc the superfamily describes, their function(s), key roles and structural characteristics or, where it is the case, briefly include some distinctive features of the superfamily that make it different from other superfamilies. The descriptions vary according to the amount of information available from the scientific literature and other annotation sources, such as InterPro or Pfam.
* the description should include:
     * a short introduction about the superfamily - mentioning what the superfamily includes, mention the organisms where the domain was characterised or where it is often found, describe what the entry represents. Often background information about the superfamily function or importance was added.
     * description of what the superfamily entry represents, what conformation, topology or fold it has and where it is located - for instance: C-terminal/N-terminal, functional domain, helical bundle or beta-sheet domain, subunit of a protein, monomer/homodimer, full-length protein etc.
     * description of the domain function (if known)
     * all descriptions have references, usually at the end of the description - PMID or doi where cited directly or modified from research papers, Pfam ID and InterPro ID when descriptions are based on their annotations.


* don't forget to include the citation !!!


## Uncharacterised protein superfamilies
* score with little confidence since there is little information available so any annotations or descriptions are poor.
* mention DUF domain ID from Pfam
* include Pfam and InterPro ID

- - - -

# InterPro Guidelines

* Must be no more than 100 characters
* Must be unique
* Must start with upper case (unless initial term represents an accepted and common abbreviation, e.g. tRNA, rRNA, cAMP)
* Only capitalise proper nouns within the name (e.g. Gram)
* Gene product abbreviations, the first and last letter should be capitalised: AbcA; this is irrespective of the genome nomenclature standards for individual organisms.
* Can contain the following grammatical symbols:
     * Slash - / represents 'or' or 'and', e.g. subunits B/E, alpha/beta, 1/2
     * Prime - ' and brackets: (),[] can be used in enzyme or chemical terms
     * Hyphen, can be used as a modifier, e.g. Abc1-like, archaeal-like
* Must not contain the following grammatical symbols:
     * underscore
     * dash
     * mathematical symbols +, -, *, \
     * colon
     * semi-colon
Must not contains the following words:
     * plurals e.g. proteins, subunits
     * with
     * within
     * on
     * an
     * to
     * in
     * involved
     * protein - unless it is specifically part of the Name e.g. Uncharacterised conserved protein (UCP), Vacuolar protein sorting (Vps)
     * CONJUNCTIONS: for, and, nor, but, or, so
* Avoid referring to the following, unless this is accurate representation of the protein family name:
     * organs
     * tissue types
     * cell types
* Generally avoid the use of the following terms:
     * precursor
     * homologue
     * paralog
     * ortholog
     * gene
* Positional restraints; names should not begin with:
     * Predicted
     * Probable
     * Putative
* Modifiers
     * type
     * related,
     * associated
* These should ONLY be used with a hyphen, attached to the term they are intended to modify, e.g. bacterial-type, Abc1-related, Vps21-associated.
* Avoid acronyms and abbreviations in names wherever possible
     * Exceptions are the use of abbreviations used for protein COMPLEXs, for example: DASH complex, subunit Spc19, MRN complex, subunit Mre11

## Name structure
* Order the name with the most general classification first, going to the most specific, with taxonomy at the end (taxonomy to be added only if necessary to distinguish one entry from another):
     * STEM (class/family/protein name), SUBDIVISION (type, subunit, example gene-product name), POSITION (C/N-terminal), TAXONOMY
     * Use the terms site, domain, family and superfamily where these names accurately describe the biology (e.g. SH2 domain describes a known domain)
     * Separate parts of names using commas
     * Regarding, taxonomy, this should only be used if it is necessary to specify a particular lineage. For example:
          * RNA polymerase alpha subunit, C-terminal, archaea
          * Phosphoenolpyruvate carboxylase, archaeal-type
          * Phosphoenolpyruvate carboxylase, bacterial/plant-type
* Name conventions for uncharacterised families/domains:
     * Protein/Domain of unknown function DUFnnnnn = Pfam (note n= numeric character)
     * DUF numbering is provided by Pfam
     * Uncharacterised conserved protein UCPnnnnnn = PIRSF
     * UCPnnnnnn, numbering is taken from the method accession (PIRSF006287 = UCP006287). Either provided by PIR or added by InterPro where applicable.
     * Conserved hypothetical protein CHPnnnnn = TIGRFAMs
     * CHPnnnnn, numbering is taken from the method accession (TIGR01620 = CHP01620). Either provided by TIGR or added by InterPro where applicable.
     * Uncharacterised protein family UPFnnnn = Swiss-Prot
     * UPFnnnn, numbering is provide Swiss-Prot.
     * also used by Pfam when they model Swiss-Prot families.
* Where a set of UPF Swiss-Prot entries are deemed to be representative of the InterPro entry the Swiss-Prot naming convention will be used in preference to the member database convention for families of unknown function.
     * Uncharacterised protein family , = InterPro
     * Uncharacterised_<text/modifier>
     * For use where a member database family does not use its own format for an entry where the contents have no known function.




- - - -

Many superfamilies have been automatically renamed by Ilya (see his repo here https://github.com/CATH-summer-2018/SFAM-renaming) So it would be worth having a look at some of the superfamilies he pulled out and flag out the issues in case they are present in superfamilies currently found in CATH.





- - - - 





As promised, here is an example of how the table/list of the superfamilies that I have curated looks, so that I can keep track of my work. I use and Excel spreadsheet, but you can use anything that works for you (for example you can create a Word document, or use the 'Notes' app, or even pen and paper, but with the last one it's quite difficult to ctrl+F a handwritten table...)

 SFam ID  | Difficulty  | Confidence | Need to come back/discuss? | SFam Name | Status | Details/Comments
 -------- | ----------- | ---------- | -------------------------- | --------- | ------ | ---------------- 
 1.10.3700.10 | easy | 1 = I don't even know where to start | Yes (I'll come back to it later but I don't need help) | Name 1 | this section is just for me to keep track of what I've done with the particular superfamily | write anything that might be useful to you or other curators
 1.20.120.470 | easy-medium | 2 = I have very little confidence in this annotation; it needs to be checked | No (I'm pretty confident on this) | Name 2 | added name but not description | you can add comment about what you've found difficult 
 1.20.1270.150 | medium | 3 = I am reasonably confident in the name, less confident in the description | Maybe | Name 3 | added description but not name | or you can just say 'I have no idea how to start'
 3.90.1730.10 | medium-hard | 4 = I am reasonably confident in this annotation, but I would like to have it checked | TBD (= to be discussed; Yes - I need to come back to it but I need some help, it's a tricky case)           | Name 4 | added comment/TBD | or point out that the superfamily name already exists
 3.30.2270.10 | hard | 5 = I think this is a good annotation | Discussed | Name 5 | added both name and description | or that you updated the existent name or description
 4.10.20.10 | very hard | - | - | Name 6 | edited existing name and updated description | or anything else that you find relevant



References/Sources that I've used throughout:
* [1] obviously, http://www.cathdb.info/wiki and http://www.cathdb.info/wiki/doku/?id=faq
* [2] https://www.ebi.ac.uk/training/online/glossary/ - this is such a fantastic website, there are many resources you can find here, my favourites are the online trainings/short courses; the online glossary was a blessing, especially when I felt so lost with all the 'terrifying' terminology (there is a very nice online training on their website called 'Bioinformatics for the Terrified' - it's a great first step to get yourself acquainted with  the world of bioinformatics)