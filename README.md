## Cluster Sampling

This R Shiny application demonstrates one-stage cluster sampling for
estimating the population mean.

### Objectives
- Determine the required number of clusters
- Incorporate sampling bias, survey cost, and time
- Visualize cluster selection
- Implement Sampling-2 concepts using R Shiny

### Methodology
- Population divided into clusters of equal size
- Entire clusters are sampled (one-stage cluster sampling)
- Sample size expressed as number of clusters (m)
- Sample size formula incorporates:
  - Between-cluster variance
  - Allowable error
  - Bias constraint
- Cost and time computed per cluster

### Formula Used
m = (z² S_c²) / (d² − b²)

where:
- m = number of clusters
- S_c² = between-cluster variance
- d = allowable error
- b = allowable bias

### Tools Used
- R
- Shiny

### How to Run
1. Open RStudio
2. Set working directory to project folder
3. Run `app.R`
4. Click **Run Cluster Design**
