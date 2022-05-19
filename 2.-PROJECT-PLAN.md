# PROJECT PLAN

## INTRODUCTION
"Durian ( Durio zibethinus ) is a Southeast Asian tropical plant famous for the sulfury and onion-like odor of its fruits. This species is of major economic value, especially in China. Despite the importance of durian as a tropical fruit crop, there are few genetic studies about this species. This study aims to describe a draft whole-genome assembly of the D. zibethinus Musang King cultivar and characterize important genes and pathways involved in different processes in durian."

The authors of the paper are listed below:

Bin Tean Teh, Kevin Lim, Chern Han Yong, Cedric Chuan Young Ng, Sushma Ramesh Rao, Vikneswari Rajasegaran, Weng Khong Lim, Choon Kiat Ong, Ki Chan, Vincent Kin Yuen Cheng, Poh Sheng Soh, Sanjay Swarup, Steven G Rozen, Niranjan Nagarajan & Patrick Tan

## ANALYSES

The tasks are the basic analysis:

Reads Quality Check -FastQC
Analyses Genome Length -Jellyfish
Genome Assembly -CANU
Polish Assembly -Pilon
Assembly Quality Check -QUAST
trimming + quality check -Trimmomatic + FastQC
Transcriptom Assembly -Tophat
Assembly Quality Check -detonate
Structural Annotation -MAKER
Functional Annotation -eggNOGmapper
Differential Expression -Htseq & R's Deseq


## DATA MANAGEMENT


## PIPELINE


![project_plan drawio (3)](https://user-images.githubusercontent.com/98015303/160607796-f1abdb52-cc86-45d3-b89d-8d311c9a0316.png)


