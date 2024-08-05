# Network Visualization
### Code and example dataset
A toy example is stored in "**Example_interaction_between_miRNA_and_protein.Rdata**". The corresponding R code can be found in "**network_plot_example.Rmd**".

**Suppose you have a network dataset in the format below**

| miRNA | gene_symbol | Coefficient | P-value | Regulation |
| --- | --- | --- | --- | --- |
| mmu-miR-1 | gene1 | -0.707 | 0.049| up_regulated |
| mmu-miR-2 | gene2 | -0.784 | 0.021 | down_regulated |
| mmu-miR-3 | gene3 | -0.843 | 0.008| down_regulated |

The "Coefficient" indicates the correlation (e.g. Pearson correlation coefficient) between a miRNA and its potential target gene/protein, calculated from an upstream dataset. "Regulation" indicates whether miRNAs are up-regulated or down-regulated in cases.

## 1. Basic visualization by ggnet2
Required R package: **GGally**, **ggnet2**, **network**

![network_plot_example](https://github.com/user-attachments/assets/b6ecf1c8-2ba3-4a85-950d-ba7ea4a6ec07)
![network_plot_example](https://github.com/user-attachments/assets/7833cdec-5b15-4e35-bd6a-87055f5d3d28)

![](https://github.com/user-attachments/assets/7833cdec-5b15-4e35-bd6a-87055f5d3d28.png)
another plot  

<img src="![](https://github.com/user-attachments/assets/7833cdec-5b15-4e35-bd6a-87055f5d3d28.png)" width="600" height="600">
<img src="https://github.com/user/repository/blob/main/images/my-image.png" width="400" alt="Sample Image">

Reference tutorial:
https://cran.r-project.org/web/packages/ggnetwork/vignettes/ggnetwork.html

***

## 2. Circos plots (chord diagram)
Required R package: **circlize**
### 2.1 Basic chord diagram
We also visualize the network results in a chord diagram. The width of the band indicates the correlation coefficient between a miRNA and a protein.
![basic_chord_diagram_example](https://github.com/user-attachments/assets/41212a5a-4718-4f5c-b164-4e5ef8e7ceb0)
<img src="https://github.com/user-attachments/assets/41212a5a-4718-4f5c-b164-4e5ef8e7ceb0.png" width="600" height="600" />


### 2.2 Modified chord diagram
In some cases, we would like to label the names of miRNA and protein in different colors to indicate the direction of regulation. E.g., in the modified figure below, "red" means "up-regulation" and "blue" means "down-regulation". More tutorials can be found in the links below:
1. https://jokergoo.github.io/circlize_book/book/the-chorddiagram-function.html
2. https://r-graph-gallery.com/chord-diagram.html

![modified_chord_diagram_example](https://github.com/user-attachments/assets/c682f59b-1708-4d86-8f62-a140db5a23e8)

<img src="https://github.com/user-attachments/assets/c682f59b-1708-4d86-8f62-a140db5a23e8.png" width="600" height="600" />






