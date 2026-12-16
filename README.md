# EAS4803-FinalCode

This Repository contains an R Markdown file that contains two main sections. The first section includes the code to reproduce Figure 8 and Table 2 from the paper “Otolith oxygen isotope profiles as potential indicators of large-scale migrations in Atlantic bluefin tuna (Thunnus thynnus)” by Brophy et al. (2025). The second section includes the code for addtional work based off of the reproduced results.

Citation: 
Brophy, D., Tray, E., Vaughan, L., Lastra-Luque, P., Artetxe-Arrate, I., Jeon, H., Whitehouse, M., & Fraile, I. (2025). Otolith oxygen isotope profiles as potential indicators of large scale migrations in Atlantic bluefin tuna (Thunnus thynnus). Marine Environmental  Research, 212, 107530. https://doi.org/10.1016/j.marenvres.2025.107530 

The necessary data for this code has been made publicly available by the original publishers on Zenodo. Visit https://zenodo.org/records/16903463 to download the appropriate datasets. For this script, only the ‘d18O_temperature relationships.csv’ file is needed.  

After the dataset has been downloaded, the proper packages needed to be loaded into R before the dataset can be inputted into the program. Run the ‘Packages’ block to do so and install packages as needed. After the packages have been loaded, run the ‘Data input and set up’ block and choose the ‘d18O_temperature relationships.csv’ file in the file explorer pop up. 

After this, the set up is done and the results from the original paper can be reproduced.  

Running the block ‘Linear Model (Seawater Temperature)’ creates and analyzes the linear model comparing δ18Ooto − δ18Osw and seawater temperature with the fixed effects variable of FishID. These results were used to create Table 2. 

Running the block ‘Linear Model (Cranial Temperature)’ creates and analyzes the linear model comparing δ18Ooto − δ18Osw and cranial temperature with the fixed effects variable of FishID. These results were used to create Table 2. 

Running the block ‘Figure Reproduction’ creates a figure reproduction of Figure 8. In the original paper, visualizing the statistics shown in Table 2.

Running the block ‘Linear Model for Additional Work’ creates and analyzes the linear model comparing otolith δ18O and salinity, age group, and the interaction between the two with the fixed effects variable of FishID.

Running the block ‘Figure for Additional Work’ creates a figure to visualize the results of the previous linear model.
