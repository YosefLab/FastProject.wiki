*Covariates for each sample to also evaluate against projections.  This is where you can input information such as time or stimulus or batch*
 
Text, Tab-delimited

First line is a tab-separated list of sample labels.  Labels here should match sample labels in the expression data matrix file.
Each subsequent line contains:
 
    <Name> TAB <Signature Type> TAB <Value for sample 1> TAB <Value for sample 2> TAB … etc
 
<Signature Type> should be either “numerical” or “factor”
Numerical signature values must be parse-able to a float.  Factors can be anything (including numbers), and are treated differently with regards to calculating significance of signature/projection pairings.

Example:

<table>
<thead>
<tr><th></th><th></th><th>S1</th><th>S2</th><th>S3</th><th>S4</th><th>...</th></tr>
</thead>
<tbody>
<tr><td>Type</td><td>Factor</td><td>Wild</td><td>Wild</td><td>KO</td><td>Wild</td><td>...</td></tr>
<tr><td>Time</td><td>Numerical</td><td>0</td><td>4</td><td>4</td><td>6</td><td>...</td></tr>
<tr><td>Cluster</td><td>Factor</td><td>11</td><td>7</td><td>1</td><td>8</td><td>...</td></tr>
</tbody>
</table>
