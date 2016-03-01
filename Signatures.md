### What is a Signature?

A Signature is a set of genes with some common characteristic or function.  For example, the set of genes involved in the process of coagulation.

Alternately, signatures can describe changes in gene expression between two conditions.  For example, a signature could describe "When comparing dendritic cells 4 hours post LPS stimulation, Genes A, B, C, D ... are up-regulated and Genes X, Y, Z ... are down-regulated."

### Where can I find signatures?
A great resource for signatuers is the MSigDB, by the Broad Institute
- [http://software.broadinstitute.org/gsea/msigdb/](http://software.broadinstitute.org/gsea/msigdb/)

By using the "Search Gene Sets" dialog, many signatures can be downloaded at once in the .gmt file format, which can be input directly into FastProject without modification.

### Can I create my own signatures?

Yes, you can create your own signatures.  See the section below for information on correctly formatting the signature file.

### Acceptable Signature File Formats(file extension matters, see below)
*List of gene signatures*
 
Text, tab-delimited
Genes should match the row labels in the input data matrix (matching is case insensitive)
 
#### Format A (File ends in .txt extension)
One gene per line (each signature has many lines)
 
    <Signature Name> TAB <Signature Sign> TAB <Gene Name>
 
    <Signature Sign> can be either "plus", "minus", or "both" if it's unsigned.

Alternately, you can just omit the second column and all genes will be treated as unsigned.
 
Example:

<table>
<tbody>
<tr><td>Lin-neg_cell_vs_NKT_cell</td><td>plus</td><td>TEK</td></tr>
<tr><td>Lin-neg_cell_vs_NKT_cell</td><td>plus</td><td>AGPAT5</td></tr>
<tr><td>Lin-neg_cell_vs_NKT_cell</td><td>plus</td><td>HSPA4L</td></tr>
<tr><td>Lin-neg_cell_vs_NKT_cell</td><td>plus</td><td>FAM126A</td></tr>
<tr><td>Lin-neg_cell_vs_NKT_cell</td><td>minus</td><td>UBR1</td></tr>
<tr><td>Lin-neg_cell_vs_NKT_cell</td><td>minus</td><td>CYSLTR2</td></tr>
<tr><td>Lin-neg_cell_vs_NKT_cell</td><td>minus</td><td>ZNF205</td></tr>
<tr><td>Lin-neg_cell_vs_NKT_cell</td><td>minus</td><td>UBXN11</td></tr>
<tr><td>B_cell_vs_CD4T_cell</td><td>plus</td><td>RAB39</td></tr>
<tr><td>B_cell_vs_CD4T_cell</td><td>plus</td><td>EVI2B</td></tr>
<tr><td>B_cell_vs_CD4T_cell</td><td>plus</td><td>GALNS</td></tr>
<tr><td>B_cell_vs_CD4T_cell</td><td>plus</td><td>CRIP3</td></tr>
<tr><td>B_cell_vs_CD4T_cell</td><td>plus</td><td>HES6</td></tr>
<tr><td>B_cell_vs_CD4T_cell</td><td>plus</td><td>HMGXB4</td></tr>
<tr><td>...</td><td>...</td><td>...</td></tr>
</tbody>
</table>

 
#### Format B (File ends in .gmt)
One signature per line, (however "plus" and "minus" genes are split into two lines)
Each line: 

    <Signature Name> TAB <Signature Description> TAB <Gene1> TAB <Gene2> … (etc) 
 
The signature description is ignored by FastProject: that column just exists so the format conforms to the standard .gmt format.
 
To denote signature signs, use two lines to show the signature, with the "plus" genes in one and the "minus" genes in the other.  Add "_plus" to the signature name on the line with the "plus" genes and "_minus" to the signature name on the line with the "minus" genes.  

Example:

<tbody>
<table>
<tr><td>MEMORY_VS_NAIVE_CD8_TCELL_plus</td><td>GSE16522P</td><td>RHOC</td><td>OFD1</td><td>MLF1</td><td>...</td></tr>
<tr><td>MEMORY_VS_NAIVE_CD8_TCELL_minus</td><td>GSE16522</td><td>PTPRK</td><td>S100A5</td><td>IL1A</td><td>...</td></tr>
<tr><td>BCELL_VS_LUPUS_BCELL_plus</td><td>GSE10325</td><td>OXT</td><td>KCNH2</td><td>BTBD7</td><td>...</td></tr>
<tr><td>BCELL_VS_LUPUS_BCELL_minus</td><td>GSE10325</td><td>VAMP5</td><td>WSB2</td><td>CCR2</td><td>...</td></tr>
</tbody>
</table>

