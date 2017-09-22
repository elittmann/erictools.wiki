### erictools contains a few convenience functions to start working with metabolomics data:

`read_metabolomics()` is a read in function that looks in a given directory containing .csv files in wide format. The names of .csv files are used as the method name and compound names remain as they are listed in the .csv. You can replace NA values with a constant value of your choice (with `na.value=1000`), or you can replace NA's with the minimum value recorded for that compound divided by 10 using the `min_over10=T` flag

      #read in .csv files from given directory, replace na values with 5000
      meta <- read_metabolomics(directory="K:/Eric.Littmann/metabolomics/", na.value = 5000)

      #replace na values with minimum per compound divided by 10
      meta <- read_metabolomics(directory="K:/Eric.Littmann/metabolomics/", min_over10=TRUE)

If the function has trouble reading in certain sample ID's it will print the ID's it can't coerce into regular BMT format, but will process the metabolomics tables. These names can be modified upstream or downstream as needed to join with other datasets. In the event that you are using non-BMT samples, you can ignore this warning message



### making basic ggplot object heatmap that can be used in conjunction with other gg objects
`plot_meta_hm()` is a plotting function that uses long form tables of metabolite data like the dataframe generated with `read_metabolomics()`

      #can be used in conjunction with any ggplot object, for example a 16S tax plot object (called 'tax') and yingtools2::gg.stack()
      meta_plot <- plot_meta_hm(meta,row_mean_centered=T,organize_by="cluster")
      gg.stack(tax,meta.plot,heights=c(1,5))


### erictools demo

      rm(list=ls())
      #load necessary libraries:
      library(reshape2)
      library(devtools)
      library(dplyr)
      library(ggplot2)
      library(stringr)
      library(tidyr)
      library(yingtools2)
      
      #install erictools:
      install_github("elittmann/erictools")
      library(erictools)
      
      
      ##### READ IN -------------------------------------------
      #change this to directory where metabolomic files are located:
      metadirectory <- "/Volumes/castoricenter/Eric.Littmann/U01/Processed_Data/Metabolomics/Pilot_Pt_1044/"
      
      #read in metabolomics data from above directory and combine into one long table, with file names used as methods
      #replace NA values with 1
      meta <- read_metabolomics(metadirectory,na.value=1)
      
      #read in same csv files, replace NA vlaues with minimum value per compound / 10
      meta2 <- read_metabolomics(metadirectory,min_over10 = T)
      
      
      #### SAMPLE ID CLEAN UP--------------------------------
      clean <- meta %>%
        filter(!is.na(Sample_ID))
      
      #correct Sample IDs listed in output from above function...
      fix <- meta %>%
        filter(is.na(Sample_ID)) %>%
        mutate(Sample_ID=gsub("\\_","",sample),
               Sample_ID=gsub("^X","",Sample_ID),
               Sample_ID=if_else(grepl(pattern="1044",Sample_ID),Sample_ID,paste0("1044",sample)))
      
      #combine intermediate dfs after cleaning
      meta <- rbind(clean,fix)
      
      #check that there are no weird sample IDs still in there:
      unique(meta$Sample_ID)
      
      #remove intermediate dfs
      rm(clean,fix)
      
      
      ##### METHOD NAME CLEAN UP---------------------------
      
      #take a look at the method names:
      unique(meta$method)
      
      #recodes = c(old_name = new_name)
      meta <- meta %>%
        mutate(method=recode2(var = method,recodes = c("090417_Meds_for_1044_-_2nd_attempt"="Medications 2",
                                                       "U01_Patient_1044_PFBBr_method_SCFA_and_expanded_coverage_for_EL"="SCFA",
                                                       "cellwall"="Cell Wall")))
      
      #### PLOT HEATMAPS---------------------------------------
      
      #make heatmap by cluster and also facet by method:
      plot_meta_hm(meta,organize_by="cluster",samp_text_size = 5)
      plot_meta_hm(meta,organize_by="method")
      
![](https://github.com/elittmann/erictools/blob/master/big_clustered_hm.png)
      
      #filter for SCFA, make heatmap by cluster:
      meta %>%
        filter(method=="SCFA") %>%
        plot_meta_hm(organize_by="cluster",samp_text_size=10,row_mean_centered=T) +
        ggtitle("Short Chain Fatty Acid")
      
![](https://github.com/elittmann/erictools/blob/master/SCFA_hm.png)
      




