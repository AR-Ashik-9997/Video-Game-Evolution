## Overview

Using the Video Games Sales dataset (16K+ titles), I built a single, clean dashboard with Matplotlib & Seaborn to reveal the most popular genres, regional sales leaders, release trends over decades, and top publishers per platform — all in one glance!

### Check the google Colab

```bash
https://colab.research.google.com/drive/1eMXRFN5_9NRhtKnCnToG-LSyerUMYExV?usp=sharing
```
### Key Features
- Created a **professional multi-panel dashboard** combining 6 advanced plots in a single, beautifully arranged figure  
- Uncovered the complete evolution of gaming:  
  - Rise and fall of genres over decades  
  - Regional sales dominance (NA, EU, JP, Others) via pie chart  
  - Game release density over time using KDE plots  
  - Top publishers by platform (Nintendo, Sony, Microsoft era shifts)  
  - Hidden correlations revealed through an annotated heatmap  
- Designed with custom color palettes, annotations, clean typography, and perfect spacing — ready for presentations or reports  

### Technologies Used
- Python  
- Pandas – Data wrangling & preparation  
- Matplotlib – Figure layout, subplots, GridSpec mastery  
- Seaborn – Statistical & aesthetic plots (heatmap, KDE, countplot, catplot)  
- Google colab – Interactive development  

### Challenges & Learnings
- **Challenge**: Fitting 6 different plot types into one non-cluttered, harmonious figure  
  **Learned**: Advanced `plt.subplots()`, `GridSpec`, `tight_layout()`, and shared styling across axes  

- **Challenge**: Making a dense correlation heatmap actually readable and beautiful  
  **Learned**: Pro-level Seaborn heatmap tricks (`annot=True`, custom `cmap`, masking, linewidths`)  

- **Challenge**: Choosing colors that work across pie charts, heatmaps, and bar plots  
  **Learned**: Color theory for data viz — colorblind-friendly palettes, contrast, and visual hierarchy  

**Biggest growth**: Transformed from making “functional” plots → crafting **portfolio-worthy, storytelling visualizations** people screenshot and share.

### Outcome & Impact
- One of my **highest-engaged LinkedIn posts ever** — gamers + data folks both loved it!  
- Comments like *“This is museum-level visualization”* and *“Best gaming data viz I’ve ever seen”*  
- Now used as my **go-to example** when discussing advanced Matplotlib/Seaborn skills in interviews  
- Leveled up my visual storytelling game — apply these exact principles to client dashboards and reports  
- Proved once again: **Great data + great design = magic**



 


