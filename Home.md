# Welcome to the CATH-summer-2019 wiki!


This page is dedicated to the best approach to naming various superfamilies. Here, you will find a step-by-step guide on how to name CATH homologous superfamilies and how to write comprehensive descriptions, including some general naming guidelines, as well as issues to pay attention to when naming or re-naming a superfamily. Happy Sfam naming!


## How to Name Superfamilies and How to Write a Good Description - A Step By Step Guide

### 1. Getting Started - Choose a Superfamily 

If you're new to CATH, welcome! If not, welcome back! If you need a refresher on what a superfamily is or how the CATH hierarchy works, feel free to browse through these nice resources on the CATH website (http://www.cathdb.info/wiki/doku/?id=tutorials:index, http://www.cathdb.info/wiki and http://www.cathdb.info/wiki/doku/?id=faq). At the end of this article, you can find some of the websites and other resources I have found extremely useful and referenced throughout this help-file. 

So, what is a superfamily? Long story short, a homologous superfamily in CATH groups together protein domains which are thought to share a common ancestor and can therefore be described as homologous [1]. This 'definition' will be useful to keep in mind in particular when you are choosing a name for the superfamily, as it needs to be as general as possible in order to include most of (preferably all) the protein domains within the superfamily, but at the same time, it also needs to be unique, concise and relatively short and easy to read/understand. Coming up with a name might seem a daunting task at first but after you go through a few examples and practice a bit yourself, it will slowly start to become an easier process in time.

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
* you may want to check medium-large superfamilies, so have a look at the FunFam Count (ideally don't go with the superfamilies that have none or 1-2 FunFams), and Sequence Count (at least 3-4 digit numbers, the larger, the better, since that means that the superfamily is probably more important)
* if you're new to this process, it might be a good idea to select a superfamily that has an InterPro name associated with it
* tip: I would suggest to always open the superfamily page in a new tab so you don't lose track of the superfamilies that you've already named; I usually keep a list of the superfamilies that I have named so I will know exactly which one comes next (if you want to see how my list looks, you can check the section)
* great, now the real Sfam naming work begins!

### 2. Familiarise Yourself with the Superfamily

> 1. check the 'Curation comments' and the 'Edit' sections
* after you've chosen the superfamily that you want to name, have a look at the 'Curation comments' section (bottom of the page) and then at the 'Edit' box (top of the page, just above the superfamily ID)
* in this way, you can see if the superfamily has been previously visited or/and annotated by another curator
* if there are no comments or changes with the superfamilies, it's good to go!
* if the superfamily has been edited by another curator and the confidence is low, or the name and description do not match our current naming criteria, you can start editing it according to the correct guidelines (in particular if the previous curator ticked the 'I have little confidence in this annotation' option)
* it might also be helpful to look at how many domains the superfamily contains to get an overall idea about the superfamily; then you can decide how you can write the description that will represent most of the domain members of that particular superfamily
     * in other words, if the superfamily contains a lot of domains and they seem to be very diverse and have a variety of functions, localisations etc, you might want to leave it for later or discuss it with someone, since it might be quite tricky sometimes to try to include everything in the description box
     * if the superfamily has fewer domains, it might be easier since you will be able to check all the articles associated with the representative domains PDBs

> 2. check the 'Keywords' tab
* these are the UniProt Keyword Pairs
* what keyword pairs are most abundant?
* from this tab, you can get an overall idea about what proteins are included in this superfamily
* remember/write down some keywords so that you'll know what to look for when reading the literature
* if the most abundant keywords are 'uncharacterised protein', please see the relevant section which describes in more detail the naming process of this type of superfamilies

> 3. check the 'SwissProt' entries
* what is UniProtKB/Swiss-Prot?
     * is a manually annotated protein sequence database, which brings together experimental results, computed features and scientific conclusions
     * here you can find annotated entries for many species, but the main focus is model organisms of distinct taxonomic groups to ensure the presence of representative members of all protein families
     * together with UniProtKB/TrEMBL, its computer-annotated supplement maintained at the European Bioinformatics Institute (EBI), UniProtKB/Swiss-Prot constitutes the UniProt knowledgebase (UniProtKB) [2]
* in this tab, you can find the top 100 UniProt/SwissProt entries associated with this superfamily
     * in other words, these are the proteins/domains that the superfamily consists of
     * if you click on the ID, it will take you to the UniProt page of that protein
* it may be difficult when there are many uncharacterised proteins (see relevant section for Uncharacterised protein superfamilies)
* it may also be difficult when there is a variety of different proteins and it's hard to come up with a common, comprehensive name that will represent the superfamily, since the literature doesn't seem to specify functions or localisations for all domains
     * in this case, checking individual UniProt pages of proteins might be helpful

> 4. check the 'Species' tab
* this may be worth keeping in mind when you're writing the description; in case the domain is only relevant in e.g. viruses, bacteria, invertebrates or plants etc, then it is worth mentioning that the domain is significantly represented in e.g. arachnids, plants, bacteria, viruses etc or that the superfamily mostly comprises viral protein X
* note that this only applies when there is a significant difference in the abundance across various species (e.g. it works if it's 500 in Bacteria and only 1,3, 10 in other species, but you should reconsider it if it's 200 in Bacteria, 200 in Invertebrates, 100 in Plants and Fungi etc)

> 5. check 'GO terms' and 'Enzymes' tabs 
* these tabs are just for you to get an idea of what functions the proteins might have overall
* you don't need to mention this in the description, unless you feel like it's of utmost importance
* keep some functions in mind, they might be useful when you're reading the literature and later on when you start writing the description
* GO = Gene Ontology - this term is used to describe the biology of a gene product in any organism [2]; you can read more about GO at http://geneontology.org/]
     * you can search through the 3 tabs here - Molecular Function, Biological Processes and Cellular Component and find out more about the functions of the protein members of the superfamily
* EC number = Enzyme Commission - this is a classification nomenclature for enzyme reactions [2]; (https://enzyme.expasy.org/ can be a useful resource)
     * here you can find the EC codes and the enzymatic activities associated with the superfamily you chose
     * just to point out, most of the times it's just a reaction written or the description of what the enzyme does (e.g. hydrolyses something, reduces something else etc); again, you don't have to write that, it's more just for your information

> 6. also check the 'FunFams' tab when available
* FunFams refer to Functional Families
     * since the superfamilies in CATH can often be functionally and structurally diverse, they have been sub-classified into FunFams using a subclassification protocol purely based on sequence patterns
     * relatives within these FunFams are likely to share highly similar structures and functions [1]
* the information here might be useful when naming the superfamily, as it will help you to create a unique and specific name

> 7. find out more about the most representative domains of the superfamily
* all superfamily pages have a 3D view where you can see the most representative protein domain (or domains)
* on the bottom left corner you can find the PDB ID and the chain (these will be useful for later)
* if you hover over the coloured line (which represents the domain) you can see the CATH superfamily code, the PDB and PDBe start and stop residues
* if the domain is part of an MCD (multi-chain domain), there will be several other coloured (more fade) lines; if you hover over those, you will see the superfamilies that those domains are associated with
     * tip: whenever you come across a superfamily with multiple domains, it's useful to check the other superfamilies and see if they have been annotated;
          * if so, you may find it easier to annotate your specific entry;
          * if not, you can access and edit the superfamily yourself, since you are now (or rather, you will be, after reading the associated literature and everything else) familiar with what the other domains do as well; you can use the same introductory paragraph about the protein function and background information about the superfamily; 

### 3. Coming Up with a Suggestive, Significant, Concise and Unique Name

> 1. check Pfam and InterPro
* these are the most essential tools for coming up with a good name for the superfamily;
* usually Pfam and InterPro families have their own names, but they don't always match with how we would like to name our superfamilies; (for example, they sometimes include the word 'superfamily', or other 'forbidden' words such as 'like' or 'putative'; see the relevant section for Sfam naming guidelines)
* you can keep the Pfam/InterPro name but please adjust it to the guidelines for Sfam naming
* Pfam and InterPro will also be extremely helpful when writing descriptions, but this will be discussed in the next section, which is entirely dedicated to writing descriptions

> 2. check the 'PDBs' tab and access the literature associated with the PDBs
* the most helpful research articles to look at are the ones associated with the most representative domain (if you look at the 3D view within the superfamily page, you can see the PDB code and the chain for each representative domain, and you can browse through all representative domains)
* find the figures and confirm the where the representative domain is, what it does, what name it has (if suggested by the authors of the paper)
* read the research papers available about one protein (or more) and find what it does, where the domain of interest is located, what function it has;
* also check PDB IDs links - these will take you to the PDBe website
     * here it might be useful to check the molecule details (under the 'Structure analysis' tab - but be aware that sometimes there is more than one chain and it might not correspond to the CATH superfamily you are analysing)
     * you can see the PDB sequence viewer under the Macromolecules section, how the CATH superfamily overlaps with other databases, such as UniProt, SCOP etc
     * you can also see the topology map, and a 3D view of the domain (which is dark red, while the rest of the protein appears light pink)
* if there are less than 5-10 PDBs for a superfamily it is worth checking all the papers associated with them, to confirm that the suggested superfamily name is good enough

> 3. what **not** to include in a superfamily name
* N-/C-terminal domains UNLESS literature for representative domain PDBs confirms and the same domain name appears in all papers/PDBs/everything associated with the superfamily; Gene3D is also useful to see the multi-domain architecture to increase the confidence that the only way to name the superfamily is to include 'N/C-terminal'
* numbers - domain 1/2 etc UNLESS [see reason above]

> 4. for tricky/difficult cases:
* use the following resources: PDBe, PDBsum, access a few UniProt/SwissProt entries, view the domain in PyMol/RasMol or other 3D viewers, check the catalytic active sites atlas (https://www.ebi.ac.uk/thornton-srv/m-csa/browse/)
* look through the references in the associated literature articles to access other articles that might be relevant
* just google the structure or name or code
* search PubMed - you might find other relevant articles
* ask for help, write down the issues so they can be discussed later
* if you find anything that looks suspicious, such as inconsistent domain chopping etc please raise the issue in the 'Issues' tab of this repository

## How to Write a Good and Comprehensive Description

> 1. check Pfam and InterPro for suggested names and descriptions
> 2. search the PDBs tab
> 3. access the available literature associated with the superfamily

* general tips
     * don't waffle - keep it as short as possible, but write as much significant information as you can
     * keep it simple - we are interested in a significant domain within the superfamily
     * usually the abstract, introduction and discussion sections, as well as some figures in the papers have the most relevant information you need to write the description (in other words, don't waste time reading the methods; sometimes, however, there might be very useful ideas in the results section)
     * generally, the description should include what protein(s)/domain(s)/region(s)/motif(s) etc the superfamily consists of, their function(s), key roles and structural characteristics; also, briefly include some distinctive features of the superfamily that make it stand out
     * the descriptions vary according to the amount of information available across the literature and other annotation sources, such as InterPro or Pfam
     * be as objective as possible, don't include your own comments or opinions (how wonderful this protein is etc)
     * it might a good idea sometimes to check the references that InterPro description are based on, since they are very useful, and it may (rarely) be the case that the papers they cite cannot be found in the PDB tab of the CATH superfamily
     * if you there is no InterPro mapping directly available from the superfamily page, you can go to the InterPro family via the 'InterPro' tab from the Pfam page (in all cases, Pfam is mapped to CATH, even if there is a small % overlap); from there, you can access the homologous superfamily in InterPro, which usually have the most helpful descriptions

* what the the description **should** include:
     * a short introduction/background information about the superfamily - mentioning what type(s) of domains/proteins/motifs etc the superfamily includes, the organisms where the domain was characterised or where it is often found, describe what the entry represents; often background information about the superfamily function or importance was briefly mentioned.
     * description of what the superfamily entry represents, what conformation, topology or fold it has and where it is located - for instance: C-terminal/N-terminal, functional domain, helical bundle or beta-sheet domain, an entire subunit of a protein, monomer/homodimer, full-length/truncated protein etc
     * short description of the domain function (if known)
     * all descriptions have referencesto keep the superfamily name
          * this includes: DOI OR PMID (where cited directly or modified from research papers), Pfam ID and InterPro ID (when descriptions are based on their annotations)
          * use in-text, as well as end-of-text references
          * usually, you can insert references within the text when you copy directly from the literature
          * even if you have in-text references, it's always a good idea to re-write them at the end of each description (leave some spaces after the description), so that when the superfamilies will be updated they will be accessible and visible as links that take you to the particular resource
     * it's always good practice to check the description after it has been submitted, because sometimes when you copy from a pdf or specific websites, the dashes, numbers (1 turns into l) and some other characters (for example greek letters like alpha, beta, psi, phi etc) are not recognised by the text editor so they will appear weird after you submit the description

* what the description **shouldn't** include
     * too much background information about the protein, its function, importance or biomedical applications
     * too much introductory information (e.g. explaining what a ribosome is and what it does) 
     * unnecessary or irrelevant information about other domains within a protein complex
     * you don't need to mention residues, or specific residues unless you are 100% sure it's very specific to the superfamily and it applies across all domains within the superfamily, not only the representative domain

## Uncharacterised protein superfamilies
* these superfamilies aren't a top priority at the moment, but in case you come across a big superfamily full of uncharacterised domains, here's some general tips so you know what to do:
* score with little confidence since there is little information available so any annotations or descriptions are poor
* mention DUF domain ID from Pfam (e.g. DUF123)
* include Pfam and InterPro ID (PF12345)
* an example: Uncharacterised protein PF12345, DUF123, domain 1

- - - -
# Superfamily Naming Guidelines
(Based on the InterPro Guidelines)

* must be no more than **100 characters**
* must be **unique**
* must start with **upper case** (unless initial term represents an accepted and common abbreviation, e.g. tRNA, rRNA, cAMP)
* **capitalisation**: 
     * only capitalise proper nouns within the name (e.g. Gram-positive)
     * gene product abbreviations, the first and last letter should be capitalised: AbcA; this is irrespective of the genome nomenclature standards for individual organisms.
* can contain the following grammatical symbols:
     * Slash (/) represents 'or' or 'and', e.g. subunits B/E, alpha/beta, 1/2
     * Prime (') and brackets ((),[]) can be used in enzyme or chemical terms
     * Hyphen (-) can be used as a modifier, e.g. Abc1-like, archaeal-like
* must **NOT** contain the following grammatical symbols:background
     * underscore
     * dash
     * mathematical symbols +, -, *, \
     * colon
     * semi-colon
* must **NOT** contain the following words:
     * plurals e.g. proteins, subunits
     * prepositions (with, within, on, to, in etc)
     * a/an/one
     * involved
     * protein (unless it is specifically part of the name e.g. Uncharacterised conserved protein UCP, Vacuolar protein sorting Vps)
     * conjunctions (for, and, nor, but, or, so etc)
* **avoid** referring to the following, unless this is accurate representation of the protein family name:
     * organs
     * tissue types
     * cell types
* generally **avoid** the use of the following terms:
     * precursor
     * homologue/homolog
     * paralog
     * ortholog
     * gene
     * chain
     * positional restraints; names should not begin with:
          * predicted
          * probable
          * putative
     * modifiers
          * type
          * related
          * associated
          * like
          * these should ONLY be used with a hyphen, attached to the term they are intended to modify, e.g. bacterial-type, Abc1-related, Vps21-associated
* **avoid** acronyms and abbreviations in names wherever possible
     * exceptions are the use of abbreviations used for protein complexes, for example: DASH complex, subunit Spc19, MRN complex, subunit Mre11
* if it is necessary to include 'N-terminal' or 'C-terminal domain' in the superfamily name, please make sure beforehand that it is the case for most (ideally, all) domains; therefore, please check the multi-domain architecture information available on the superfamily page

## Name structure
* order the name with the most general classification first, going to the most specific (from protein complex to the specific domain)
     * STEM (class/family/protein name), SUBDIVISION (type, subunit, example gene-product name), POSITION (C/N-terminal)
     * use the terms site, domain, family and superfamily where these names accurately describe the biology (e.g. SH2 domain describes a known domain)
     * separate parts of names using commas
     * regarding taxonomy, this should **only** be used if it is necessary to specify a particular lineage (if necessary to distinguish one entry from another), such as:
          * RNA polymerase alpha subunit, C-terminal, archaea
          * Phosphoenolpyruvate carboxylase, archaeal-type
          * Phosphoenolpyruvate carboxylase, bacterial/plant-type
* name conventions for uncharacterised families/domains:
     * protein/domain of unknown function DUFnnnnn = Pfam (note n= numeric character)
          * DUF numbering is provided by Pfam
     * uncharacterised conserved protein UCPnnnnnn = PIRSF
          * UCPnnnnnn, numbering is taken from the method accession (PIRSF006287 = UCP006287)
          * either provided by PIR or added by InterPro where applicable.
     * Conserved hypothetical protein CHPnnnnn = TIGRFAMs
          * CHPnnnnn, numbering is taken from the method accession (TIGR01620 = CHP01620). Either provided by TIGR or added by InterPro where applicable.
     * Uncharacterised protein family UPFnnnn = Swiss-Prot
          * UPFnnnn, numbering is provide Swiss-Prot.
     * also used by Pfam when they model Swiss-Prot families
* Where a set of UPF Swiss-Prot entries are deemed to be representative of the InterPro entry the Swiss-Prot naming convention will be used in preference to the member database convention for families of unknown function.
     * Uncharacterised protein family = InterPro
     * Uncharacterised_<text/modifier>
     * For use where a member database family does not use its own format for an entry where the contents have no known function

Note: many superfamilies have been automatically renamed by Ilya (see his repo here https://github.com/CATH-summer-2018/SFAM-renaming); it would be worth having a look at some of the superfamilies he pulled out and flag out the issues in case they are present in superfamilies currently found in CATH; I am unsure whether the changes have been made or not though (yet)

- - - - 
## Conclusions

As promised, here is an example of how the table/list of the superfamilies that I have curated looks, so that I can keep track of my work. I use and Excel spreadsheet, but you can use anything that works for you (for example you can create a Word document, or use the 'Notes' app, or even pen and paper, but with the last one it's quite difficult to ctrl+F a handwritten table...)

 SFam ID  | Difficulty  | Confidence | Need to come back/discuss? | SFam Name | Status | Details/Comments
 -------- | ----------- | ---------- | -------------------------- | --------- | ------ | ---------------- 
 1.10.3700.10 | easy | 1 = I don't even know where to start | Yes (I'll come back to it later but I don't need help) | Name 1 | this section is just for me to keep track of what I've done with the particular superfamily | write anything that might be useful to you or other curators
 1.20.120.470 | easy-medium | 2 = I have very little confidence in this annotation; it needs to be checked | No (I'm pretty confident on this) | Name 2 | added name but not description | you can add comment about what you've found difficult 
 1.20.1270.150 | medium | 3 = I am reasonably confident in the name, less confident in the description | Maybe | Name 3 | added description but not name | or you can just say 'I have no idea how to start'
 3.90.1730.10 | medium-hard | 4 = I am reasonably confident in this annotation, but I would like to have it checked | TBD (= to be discussed; Yes - I need to come back to it but I need some help, it's a tricky case)           | Name 4 | added comment/TBD | or point out that the superfamily name already exists
 3.30.2270.10 | hard | 5 = I think this is a good annotation | Discussed | Name 5 | added both name and description | or that you updated the existent name or description
 4.10.20.10 | very hard | - | - | Name 6 | edited existing name and updated description | or anything else that you find relevant

- - - - 

References/resources that I've found really useful:
* [1] obviously, http://www.cathdb.info;
* [2] https://www.ebi.ac.uk/training/online/glossary/ - this is such a fantastic website, there are many resources you can find here, my favourites are the online trainings/short courses; the online glossary was a blessing, especially when I felt so lost with all the 'terrifying' terminology (also: there is a really nice online training on their website called 'Bioinformatics for the Terrified' - it's a great first step to get yourself acquainted with  the world of bioinformatics);
* https://www.ebi.ac.uk/thornton-srv/m-csa/browse/;
* http://gene3d.biochem.ucl.ac.uk/;
* https://www.ebi.ac.uk/pdbe/;
* https://www.ebi.ac.uk/interpro/beta/;
* https://www.uniprot.org/;
* http://www.ebi.ac.uk/thornton-srv/databases/cgi-bin/pdbsum/GetPage.pl?pdbcode=index.html;
* http://scop.mrc-lmb.cam.ac.uk/scop/; (please note though that SCOP have a different sort of classification than CATH)