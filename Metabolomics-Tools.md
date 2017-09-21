### erictools contains a few convenience functions to start working with metabolomics data:

`read_metabolomics()` is a read in function that looks in a given directory containing .csv files in wide format. The names of .csv files are used as the method name and compound names remain as they are listed in the .csv. You can replace NA values with a constant value of your choice (with `na.value=1000`), or you can replace NA's with the minimum value recorded for that compound divided by 10 using the `min_over10=T flag`

      #read in .csv files from given directory, replace na values with 5000
      meta <- read_metabolomics(directory="K:/Eric.Littmann/metabolomics/", na.value = 5000)

      #replace na values with minimum per compound divided by 10
      meta <- read_metabolomics(directory="K:/Eric.Littmann/metabolomics/", min_over10=TRUE)

If the function has trouble reading in certain sample ID's it will print the ID's it can't coerce into regular BMT format, but will process the metabolomics tables. These names can be modified upstream or downstream as needed to join with other datasets



### making basic ggplot object heatmap that can be used in conjunction with other gg objects
`plot_meta_hm()` is a plotting function that uses long form tables of metabolite data (like the dataframe generated with `read_metabolomics()`

      #can be used in conjunction with 16S tax plot object (called 'tax') and yingtools2::gg.stack()
      meta_plot <- plot_meta_hm(meta,row_mean_centered=T,organize_by="cluster")
      gg.stack(tax,meta.plot,heights=c(1,5))