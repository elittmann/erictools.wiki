### erictools contains functions for quickly reading and plotting 16S uparse outputs:

          #erictools 16S R demo
          rm(list=ls())
          library(dplyr)
          library(ggplot2)
          library(phyloseq)
          library(devtools)
          library(ape)
          library(stringr)
          library(tidyr)
          #devtools::install_github("elittmann/erictools")
          library(erictools)
          library(yingtools2)
          
          #set to uparse output directory for 16S run
          #will be located in folder just outside of where your pools are...
          phy <- read_uparse("/Volumes/cmiclab/Sequencing.Data/Simone/18SEP2017_Analysis/uparse/")
          
          ###SAMPLE DATA CLEAN UP--------------------------
          #pull out sample names, extract metadata using regular expresssions. 
          #also a good time to left join with metadata, but remember samples must match oligos names EXACTLY!
          #can skip if you don't want to filter/sort by metadata for now
          samp <- get.samp(phy) %>%
            mutate(exp=str_extract(pattern="SB[0-9]+|Amp",sample),
                   exp=if_else(exp=="Amp","SB089",exp)) %>%
            replace_na(list(exp="SB086"))
          
          #put sample data back into phyloseq object
          sample_data(phy) <- set.samp(samp)
          
          ### PLOT ABUNDANCES FOR ALL SAMPLES
          plot_yt_tax(phy,taxlabelangle = 90,threshold = .05,pctseqs = T,taxtextsize = 2.5) +
            ggtitle("Simone's Mouse Study")

![](https://github.com/elittmann/erictools/blob/master/sample_16s_plot.png)

