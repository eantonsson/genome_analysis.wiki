# Project plan

This project is based on _The draft genome of tropical fruit durian (Durio zibethinus)_, paper 5.

### Aim
The aim with this project is to do a draft assembly of the Durian (Durio zibethinus) genome. It is also to annotate the genome in order to find interesting genes and pathways that make this fruit unique compared to other species. Differences in expression between closely related species will be studied in order to figure this out. 

### Analyses 
The different analyses that will be used is presented in figure 1 below. The figure also describes in what order each analysis will be done and what input each stage will need and what output it will generate. The analysis and the software is presented in the purple ovals and the data in the grey boxes. 

[[https://github.com/eantonsson/genome_analysis/blob/master/images/workflow_diagram_modified.png]]

The most time consuming softwares will probably be Canu and Maker2. Since the genome assembly using Canu will be one of the first things I do I think it will be important to have plenty of time to make sure I have time to redo it and to try it with different settings if I want to. 

### Deadlines
To make sure that this project will be completed in time the work will follow deadlines, these are presented below. I will also aim to set more deadlines during the project to make it easier to plan my work week after week. Every week I want to set new deadlines if needed and possible. 

* 31 march - Done connecting to UPPMAX and getting familiar with how it works
* 17 april - Genome assembly 
* 28 april - Transcriptome assembly 
* 5 may - Annotation
* 8 may - RNA mapping

### Data
Most of the data that will be handled is fasta and fastq which are file formats that I am familiar with. I will keep track of how much space the files require during the project. I will also remove files that I do not need. 

### Organize data
Organizing the data will be crucial in this project. I will always have informative names on files and directories, I will also try to start the names with numbers when necessary. 

There will be three directories in my home folder in UPPMAX. Data, analyses and code. The data directory will contain metadata in an excel sheet and the raw data, these will be kept in two different folders. The analyses directory will contain one folder for every analysis where all the output from that analysis will be saved. The code directory will contain all the codes I use. There will be soft links to my raw data. 

In Github I will try to organize in a similar way but I will not upload raw data and not all the data from my analysis, just relevant results. The scripts and the metadata will be uploaded though. 