# Interferon response of SAMD9 in human neutrophils

## Data
GEO GSE326770: 6 donors, untreated and IFN-treated (paired)

## Method
DESeq2 in R, design ~ donor + condition

## Results
- 3,414 genes up and 3,004 down (adjusted p < 0.1)
- SAMD9 up about 7-fold; SAMD9L about 10-fold

![PCA](PCA.png)
![Volcano](volcano.png)

## Limitations
- Only 6 donors
- One treated/untreated pair (likely HC63) shows little difference
- "a" samples were taken as IFN-treated, based on interferon-gene counts
