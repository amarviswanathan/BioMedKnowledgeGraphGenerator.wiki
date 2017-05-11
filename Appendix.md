<h1 id="appendix" class="unnumbered">Appendix</h1>
<h2 id="property-axioms" class="unnumbered">Property Axioms</h2>
<table>
<caption>Table 1: Entity Mention Axioms (Abstract Syntax)</caption>
<thead>
<tr class="header">
<th align="left"><em>label</em>(<strong>EntityMention, Label</strong>)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><em>hasFrameType</em>(<strong>EntityMention, FrameType</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasObjectType</em>(<strong>EntityMention,ObjectType</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasMentionType</em>(<strong>EntityMention,MentionType</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>fromSentence</em>(<strong>EntityMention,Sentence</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasXref</em>(<strong>EntityMention,XRef</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasStartPosition</em>(<strong>EntityMention,StartPosition</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasEndPosition</em>(<strong>EntityMention,EndPosition</strong>)</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:EnMAxioms]</p> -->
<table>
<caption>Table 2: Event Mention Axioms (Abstract Syntax)</caption>
<thead>
<tr class="header">
<th align="left"><em>label</em> (<strong>EventMention</strong>,<strong>Label</strong>)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><em>hasFrameType</em>(<strong>EventMention</strong>,<strong>FrameType</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasObjectType</em>(<strong>EventMention</strong>, <strong>ObjectType</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasMentionType</em>(<strong>EventMention</strong>, <strong>MentionType</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasMentionSubType</em>(<strong>EventMention</strong>, <strong>MentionType</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>fromSentence</em>(<strong>EventMention</strong>, <strong>Sentence</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasContext</em>(<strong>EventMention</strong>,<strong>Context</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasTrigger</em>(<strong>EventMention</strong>,<strong>Trigger</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasArgument</em>(<strong>EventMention</strong>,<strong>Argument</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasStartPosition</em>(<strong>EventMention</strong>, <strong>StartPosition</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasEndPosition</em>(<strong>EventMention</strong>,<strong>EndPosition</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>boolIsHypothesis</em>(<strong>EventMention</strong>, IsHypothesisBoolean)</td>
</tr>
<tr class="even">
<td align="left"><em>boolIsDirect</em>(<strong>EventMention</strong>,IsDirectBoolean)</td>
</tr>
<tr class="odd">
<td align="left"><em>foundBy</em>(<strong>EventMention</strong>,Finder)</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:EvMAxioms]</p> -->
<table>
<caption>Table 3: Passage Axioms (Abstract Syntax)</caption>
<thead>
<tr class="header">
<th align="left"><em>hasFrameType</em>(<strong>Passage</strong>, <strong>FrameType</strong>)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><em>hasObjectType</em> (<strong>Passage</strong>, <strong>ObjectType</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasMetaObject</em> (<strong>Passage</strong>, <strong>MetaObject</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasStartPosition</em>(<strong>Passage</strong>, <strong>StartPosition</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasEndPosition</em>(<strong>Passage</strong>,<strong>EndPosition</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasIndex</em> (<strong>Passage</strong>, Index)</td>
</tr>
<tr class="even">
<td align="left"><em>hasContent</em>(<strong>Passage</strong>, Content)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasSectionID</em> (<strong>Passage</strong>,SectionID)</td>
</tr>
<tr class="even">
<td align="left"><em>hasSectionName</em>(<strong>Passage</strong>, SectionName)</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:PAxioms]</p> -->
<table>
<caption>Table 4: Sentence Axioms (Abstract Syntax)</caption>
<thead>
<tr class="header">
<th align="left"><em>hasFrameType</em>(<strong>Sentence</strong>, <strong>FrameType</strong>)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><em>hasObjectType</em> (<strong>Sentence</strong>, <strong>ObjectType</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>fromPassage</em> (<strong>Sentence</strong>, <strong>Passage</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasMetaObject</em> (<strong>Sentence</strong>, <strong>MetaObject</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasStartPosition</em>(<strong>Sentence</strong>, <strong>StartPosition</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasEndPosition</em>(<strong>Sentence</strong>,<strong>EndPosition</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasContent</em>(<strong>Sentence</strong>, Content)</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:SAxioms]</p> -->
<table>
<caption>Table 5: Context Axioms (Abstract Syntax)</caption>
<thead>
<tr class="header">
<th align="left"><em>hasFrameType</em>(<strong>Sentence</strong>, <strong>FrameType</strong>)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left"><em>hasObjectType</em> (<strong>Sentence</strong>, <strong>ObjectType</strong>)</td>
</tr>
<tr class="even">
<td align="left"><em>hasScope</em> (<strong>Context</strong>, <strong>Sentence</strong>)</td>
</tr>
<tr class="odd">
<td align="left"><em>hasFacet</em> (<strong>Context</strong>, <strong>Facet</strong>)</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:CAxioms]</p> -->
<h2 id="evaluation-results" class="unnumbered">Evaluation Results</h2>
<!-- <p>[h]</p> -->
<table>
<caption>Table 6: Entity-Event Duality Extractions</caption>
<thead>
<tr class="header">
<th align="left"><strong>Label</strong></th>
<th align="center"><strong>Entity MT</strong></th>
<th align="center"><strong>Event MT</strong></th>
<th align="center"><strong>Event MST</strong></th>
<th align="left"><strong>Sentence</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">TA</td>
<td align="center"><code>protein</code></td>
<td align="center"><code>activation</code></td>
<td align="center"><code>positive-activation</code></td>
<td align="left">Overall , TA , TDH and SDH expression were low</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">prior to E-15, but increased more then four-fold by</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">E-17.</td>
</tr>
<tr class="even">
<td align="left">KO</td>
<td align="center"><code>simple-chemical</code></td>
<td align="center"><code>activation</code></td>
<td align="center"><code>negative-activation</code></td>
<td align="left">Pramipexole treatment lowered V max in WT but not</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">D 3 KO mice ; however , D 3 KO mice had lower</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">V max for [ 3 H ] DA uptake .</td>
</tr>
<tr class="odd">
<td align="left">cholesterol</td>
<td align="center"><code>simple-chemical</code></td>
<td align="center"><code>protein-modification</code></td>
<td align="center"><code>hydroxylation</code></td>
<td align="left">The ’ classical ’ pathway begins with the 7alpha</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">hydroxylation of cholesterol and operates entirely in</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">the liver showed normal histone H3 hypoacetylation</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">and K4 H3 hypomethylation in spite of the very low</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">levels of DNA methylation in this CpG island region .</td>
</tr>
<tr class="even">
<td align="left">GTP</td>
<td align="center"><code>protein</code></td>
<td align="center"><code>protein-modification</code></td>
<td align="center"><code>hydrolysis</code></td>
<td align="left">The tubulins and the actins are filament forming</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">proteins that bind and hydrolyze GTP and ATP</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">, respectively .</td>
</tr>
<tr class="odd">
<td align="left">SRE</td>
<td align="center"><code>family</code></td>
<td align="center"><code>activation</code></td>
<td align="center"><code>positive-activation</code></td>
<td align="left">Nevertheless , c-fos SRE elements with TCF sites are</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">still activated by MKL1 and myocardin such that</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">there may be additional elements that determine</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">sensitivity to MKL1 activation .</td>
</tr>
<tr class="odd">
<td align="left">APN</td>
<td align="center"><code>protein</code></td>
<td align="center"><code>protein-modification</code></td>
<td align="center"><code>glycosylation</code></td>
<td align="left">These results indicate the Cry1Aa-APN interaction</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">was specific and that APN glycosylation was not</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">required for Cry1Aa binding .</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:Duality]</p> 
<p>[h]</p>-->
<table>
<caption>Table 7: Domain Specific Entity Type Mismatch</caption>
<thead>
<tr class="header">
<th align="left"><strong>Label</strong></th>
<th align="center"><strong>MT1</strong></th>
<th align="center"><strong>MT2</strong></th>
<th align="left"><strong>Sentence</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">5-HT</td>
<td align="center"><code>protein</code></td>
<td align="center"><code>simple-chemical</code></td>
<td align="left">An increased 5-HT responsiveness has also been demonstrated for other serotonin</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">receptors than 5-HT 1A and in other projection areas than hippocampus.</td>
</tr>
<tr class="odd">
<td align="left">niacin</td>
<td align="center"><code>protein</code></td>
<td align="center"><code>simple-chemical</code></td>
<td align="left">Some 18.2% of the niacin subjects indicated that they found niacin to be intolerable</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">and would never take it again.</td>
</tr>
<tr class="odd">
<td align="left">Hh</td>
<td align="center"><code>protein</code></td>
<td align="center"><code>simple-chemical</code></td>
<td align="left">Our finding that, in endothelial cells in Matrigel IP mRNA levels decrease while</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">HPtc-1 levels increase demonstrates that a mechanism other than Hh signaling</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">can modulate the expression of these Hh target genes.</td>
</tr>
<tr class="even">
<td align="left">HIV-1</td>
<td align="center"><code>species</code></td>
<td align="center"><code>site</code></td>
<td align="left">The major co-receptors required for entry of HIV-1 are the chemokine receptor molecules</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">CCR-5 ( R5 HIV-1 isolates ) and CXCR-4 ( X4 HIV-1 isolates ) , which are used by</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">monocytes and macrophage- tropic and T-cell tropic HIV-1 viruses, respectively.</td>
</tr>
<tr class="odd">
<td align="left">HT</td>
<td align="center"><code>protein</code></td>
<td align="center"><code>cellline</code></td>
<td align="left">Using HT prevalence data from the NHAHES III study , an estimated lambda S value is</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">about 28 for HT .</td>
</tr>
<tr class="odd">
<td align="left">Sec</td>
<td align="center"><code>protein</code></td>
<td align="center"><code>cellline</code></td>
<td align="left">The five Campylobacter strains analyzed in this study have the Sec dependent and Sec</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">independent ( twin-arginine translocation ‘ TAT ’ ) protein export pathways for the</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">secretion of proteins across the inner and periplasmic membrane .</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:EnTM]</p>
<p>[h]</p> -->
<table>
<caption>Table 8: Domain Specific Event Subtype Mismatch</caption>
<thead>
<tr class="header">
<th align="left"><strong>Label</strong></th>
<th align="center"><strong>MST1</strong></th>
<th align="center"><strong>MST2</strong></th>
<th align="left"><strong>Sentence</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">histone</td>
<td align="center"><code>acetylation</code></td>
<td align="center"><code>methylation</code></td>
<td align="left">Trichostatin A ( TSA ) and 5-aza-deoxy-cytadine ( 5-aza-dC ) have been found to</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">increase histone acetylation and decrease DNA methylation , respectively .</td>
</tr>
<tr class="odd">
<td align="left">ADP</td>
<td align="center"><code>acetylation</code></td>
<td align="center"><code>methylation</code></td>
<td align="left">The physical characteristics of the histones are precisely regulated in the cell by</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">an elaborate network of post-translational modifications that include</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">acetylation , methylation , phosphorylation , ubiquitination and ADP ribosylation .</td>
</tr>
<tr class="even">
<td align="left">H3</td>
<td align="center"><code>acetylation</code></td>
<td align="center"><code>methylation</code></td>
<td align="left">Our ChIP analysis of the inactive X at the SYBL1 locus in an ICF female ( PT3 ) also</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">showed normal histone H3 hypoacetylation and K4 H3 hypomethylation in spite of</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">the very low levels of DNA methylation in this CpG island region .</td>
</tr>
<tr class="odd">
<td align="left">Foxo3a</td>
<td align="center"><code>phosphorylation</code></td>
<td align="center"><code>translocation</code></td>
<td align="left">In conditions in which the PI3K and Akt survival and growth pathway is</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">activated , Foxo3a is phosphorylated by Akt and exported</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">to the cytoplasm where it is sequestrated by the 14-3-3 protein .</td>
</tr>
<tr class="even">
<td align="left">Ik-B</td>
<td align="center"><code>phosphorylation</code></td>
<td align="center"><code>ubiquitination</code></td>
<td align="left">Upon activation by cytokines , Ik-B is phosphorylated , dissociates from the</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">NF-kB , and is subsequently ubiquitinated and degraded .</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:EvTM]</p>
<p>[h]</p> -->
<table>
<caption>Table 9: Reciprocal Event Inconsistency Examples</caption>
<thead>
<tr class="header">
<th align="left"><strong>Label</strong></th>
<th align="center"><strong>MT1</strong></th>
<th align="center"><strong>MT2</strong></th>
<th align="left"><strong>Sentence</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">Tat</td>
<td align="center"><code>acetylation</code></td>
<td align="center"><code>deacetylation</code></td>
<td align="left">Future efforts will analyze in additional molecular detail the role of Tat</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">acetylation and deacetylation in HIV transcription and replication .</td>
</tr>
<tr class="odd">
<td align="left">AR</td>
<td align="center"><code>acetylation</code></td>
<td align="center"><code>deacetylation</code></td>
<td align="left">We have previously shown Tip60 co-associates with HDAC1 upon the</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">active PSA promoter directly acetylates the AR and attenuates</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">HDAC1 mediated AR deacetylation .</td>
</tr>
<tr class="even">
<td align="left">IRS-1</td>
<td align="center"><code>acetylation</code></td>
<td align="center"><code>deacetylation</code></td>
<td align="left">Indeed , the acetyl transferase Tip60 has been reported to bind to the</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">PH domain of IRS-1 , suggesting the IRS-1 could be acetylated and</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">deacetylated under different conditions .</td>
</tr>
<tr class="odd">
<td align="left">MAGEA1</td>
<td align="center"><code>methylation</code></td>
<td align="center"><code>demethylation</code></td>
<td align="left">The MAGEA1 gene was fully hypermethylated in all four cases of the</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">normal liver tissues but significantly demethylated in HCC tissues</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">( 21/28 , 75 % ) .</td>
</tr>
<tr class="even">
<td align="left">apyrase</td>
<td align="center"><code>glycosylation</code></td>
<td align="center"><code>deglycosylation</code></td>
<td align="left">Essentially , glycosylation and deglycosylation of the ecto</td>
</tr>
<tr class="odd">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">apyrase ( HB6 ) monomer and the consequences for homodimer formation</td>
</tr>
<tr class="even">
<td align="left"></td>
<td align="center"></td>
<td align="center"></td>
<td align="left">have been regarded as an on-off switch for ecto nucleotidase activity .</td>
</tr>
</tbody>
</table>
<!-- <p>[Table:Reciprocal]</p> -->