---
layout: default
permalink: /resources/ua159-strain-notes/
title: "S. mutans UA159 Lab Strain Notes"
---

<div class="wiki-wrap">
  <article class="protocol-doc">
    <div class="protocol-topbar no-print">
      <a class="protocol-back" href="{{ '/resources/' | relative_url }}">&larr; Back to Resources</a>
      <button type="button" class="protocol-print-btn" onclick="window.print()">Print Notes</button>
    </div>

    <header class="protocol-header">
      <div class="protocol-meta">
        <span class="protocol-badge">Strain Caution</span>
        <span class="protocol-updated">Updated Dec 21, 2026</span>
      </div>
      <h1 class="protocol-title"><em>S. mutans</em> UA159 Lab Strain Notes</h1>
      <p class="protocol-summary">Documented SNPs, spontaneous deletions, and mobile-element instability in laboratory-adapted <em>Streptococcus mutans</em> UA159 compared to the NCBI reference (<code>NC_004350</code>).</p>
    </header>

    <div class="protocol-body">
      <div class="callout-important">
        <p><strong>Important Recommendation:</strong> Laboratory stocks of <em>S. mutans</em> UA159 readily accumulate point mutations, homologous-recombination deletions, and mobile-element excisions. <strong>Minimize passaging, whole-genome sequence (WGS) parent and mutant strains before attributing phenotypes, and/or genetically complement key phenotypes.</strong></p>
      </div>

      <h2>Known Altered &amp; Unstable Loci</h2>

      <h3>1. <code>perR</code> (<code>furR</code>, <code>SMU_RS02830</code> / formerly <code>SMU_593</code>) Truncation</h3>
      <p>Our lab UA159 stock carries a <strong>1-bp deletion</strong> inside <code>perR</code> (annotated as <code>furR</code> by <code>breseq</code>: pos <code>552,450</code>, coding <code>395/477 nt</code>; reported at pos <code>393</code> in Kajfasz et al., 2021). This frameshift creates a premature stop codon that removes the second CXXC zinc-coordinating motif required for PerR dimerization and function.</p>
      <ul>
        <li><strong>Phenotypic impact:</strong> Loss of PerR confers a slight growth advantage in air/BHI and markedly increased tolerance to <strong>H₂O₂</strong> and <strong>streptonigrin</strong> (Kajfasz et al., 2021).</li>
        <li><strong>Broader context:</strong> The same frameshift was found in UA159 stocks from multiple labs (while intact in ATCC stock and two other lab stocks), and spontaneous <code>perR</code> mutations were also identified in NG8 and GS-5.</li>
      </ul>

      <h3>2. <code>gtfBC</code> Spontaneous Recombination</h3>
      <p><code>gtfB</code> and <code>gtfC</code> share <strong>88.6% sequence identity</strong> and undergo frequent RecA-dependent homologous recombination, deleting a ~4.6-kb fragment (range <code>3,197–5,485 bp</code>) and generating a hybrid gene that severely impairs sucrose-dependent biofilm formation.</p>
      <ul>
        <li>In our arrayed transposon library screen (Solano Morales et al., 2026), <strong>25% (20/84)</strong> of sequenced biofilm-defective mutants had undergone spontaneous <code>gtfBC</code> recombination.</li>
        <li><strong>Quick PCR check (LongAmp Taq 2× Master Mix):</strong> Amplify the locus with <code>gtfBC_F</code> (<code>tcagttttaagaggacggcac</code>) and <code>gtfBC_R</code> (<code>agcctgagaaatttacagctca</code>) — <code>94°C 5 min</code>; 35× (<code>94°C 10 s</code>, <code>56°C 30 s</code>, <code>65°C 10 min</code>); <code>65°C 10 min</code>. Intact wild-type yields two bands (<strong>~10 kb</strong> and <strong>~4.6 kb</strong>); recombined strains yield a <strong>single ~4.6 kb band</strong>.</li>
      </ul>

      <h3>3. <code>TnSmu1</code> (and <code>TnSmu2</code>) Spontaneous Loss</h3>
      <ul>
        <li><strong><code>TnSmu1</code> (~20 kb ICE):</strong> Autonomous integrative and conjugative element encoding functional excision machinery. Absent in <strong>7.1% (6/84)</strong> of sequenced mutants in our arrayed library (~1,000× higher than the 0.006% planktonic excision rate). Note that a targeted <code>ΔTnSmu1</code> mutant formed biofilms identically to wild-type UA159.</li>
        <li><strong><code>TnSmu2</code>:</strong> Static metabolic island lacking classical excision machinery. Although more stable than <code>TnSmu1</code> in our arrayed screen, we have also observed spontaneous <code>TnSmu2</code> loss in lab stocks.</li>
      </ul>

      <h3>4. <code>aroG–aroH</code> Missing Coverage</h3>
      <p>Our lab UA159 <code>breseq</code> output shows unassigned missing coverage spanning <code>1,733,113–1,734,099</code> (<code>849–987 bp</code>) across <code>[aroG]–[aroH]</code>. We presume this reflects a spontaneous deletion/rearrangement similar to the unstable loci above.</p>

      <div class="callout-note">
        <p><strong>Short-read WGS caveat:</strong> In short-read <code>breseq</code> analyses against <code>NC_004350</code>, missing-coverage calls at <code>ISSmu1</code> elements (<code>SMU_436c</code> and <code>SMU_565c–SMU_566c</code>) are ambiguous artifacts caused by <strong>six repetitive copies of <code>ISSmu1</code></strong> in UA159 (Solano Morales et al., 2026). Confirm repeat-associated calls with PCR or long-read sequencing if relevant to your phenotype.</p>
      </div>

      <h2>Recommended Verification Checklist</h2>
      <ol>
        <li><strong>Keep passages low:</strong> Always streak fresh from master <code>-80°C</code> glycerol stocks (see <a href="/protocols/maintenance-bacterial-strains/">Maintenance of Bacterial Strains</a>).</li>
        <li><strong>Sequence key strains:</strong> Run Illumina WGS (e.g., 200-Mbp bacterial package + <code>breseq</code> against <code>NC_004350</code> / <code>AE014133.2</code>) on both parent stocks and newly constructed mutants.</li>
        <li><strong>Check <code>gtfBC</code> on biofilm hits:</strong> Run the LongAmp PCR check above whenever you observe an unexpected severe biofilm defect.</li>
        <li><strong>Complement phenotypes:</strong> Confirm gene-phenotype links by genetic complementation whenever feasible.</li>
      </ol>

      <h2>Full <code>breseq</code> Variant Summary (Lab UA159 vs. <code>NC_004350</code>)</h2>
      <p>Generated with <code>breseq v0.34.1</code> against <em>S. mutans</em> UA159 (<code>NC_004350</code>).</p>

      <details>
        <summary>View all 22 predicted SNPs/indels &amp; unassigned evidence</summary>

        <h3>Predicted Mutations (22)</h3>
        <table>
          <thead>
            <tr>
              <th>Ev.</th>
              <th>Position</th>
              <th>Mutation</th>
              <th>Annotation</th>
              <th>Gene</th>
              <th>Description</th>
            </tr>
          </thead>
          <tbody>
            <tr><td>RA</td><td>11,066</td><td>G→A</td><td>R75Q (CGA→CAA)</td><td><code>SMU_13</code> →</td><td>cell-cycle protein</td></tr>
            <tr><td>RA</td><td>385,786</td><td>C→T</td><td>S370F (TCT→TTT)</td><td><code>brpA</code> →</td><td>transcriptional regulator</td></tr>
            <tr><td>RA</td><td>418,392</td><td>T→C</td><td>F59S (TTT→TCT)</td><td><code>SMU_448</code> →</td><td>hypothetical protein</td></tr>
            <tr><td>RA</td><td>460,458</td><td>T→C</td><td>S221P (TCG→CCG)</td><td><code>SMU_491</code> →</td><td>DeoR-type transcriptional regulator</td></tr>
            <tr><td>RA</td><td>514,123</td><td>C→T</td><td>A370V (GCA→GTA)</td><td><code>ftsQ</code> →</td><td>cell division protein FtsQ</td></tr>
            <tr><td>RA</td><td>537,862</td><td>T→G</td><td>G154G (GGA→GGC)</td><td><code>SMU_575c</code> ←</td><td>hypothetical protein</td></tr>
            <tr><td>RA</td><td>552,450</td><td>Δ1 bp</td><td>coding (395/477 nt)</td><td><strong><code>furR</code> (<code>perR</code>)</strong> →</td><td>ferric uptake regulator protein FurR</td></tr>
            <tr><td>RA</td><td>808,802</td><td>C→G</td><td>A422A (GCC→GCG)</td><td><code>pyrAB</code> →</td><td>carbamoyl phosphate synthase large subunit</td></tr>
            <tr><td>RA</td><td>826,253</td><td>C→G</td><td>D72H (GAC→CAC)</td><td><code>SMU_875c</code> ←</td><td>transposase, IS150-like</td></tr>
            <tr><td>RA</td><td>842,678</td><td>G→T</td><td>V224V (GTG→GTT)</td><td><code>galE</code> →</td><td>UDP-galactose 4-epimerase GalE</td></tr>
            <tr><td>JC</td><td>848,148</td><td>(TACAG)₃→₄</td><td>coding (1256/1812 nt)</td><td><code>hsdS</code> →</td><td>type I restriction-modification system, specificity determinant</td></tr>
            <tr><td>RA</td><td>988,399</td><td>T→G</td><td>intergenic (−8/+8)</td><td><code>SMU_1039c</code> / <code>SMU_1040c</code></td><td>lipopolysaccharide glycosyltransferase / oxidoreductase</td></tr>
            <tr><td>RA</td><td>1,148,435</td><td>G→T</td><td>A78D (GCC→GAC)</td><td><code>fic</code> ←</td><td>hypothetical protein</td></tr>
            <tr><td>RA</td><td>1,164,137</td><td>C→G</td><td>V48V (GTG→GTC)</td><td><code>pyrF</code> ←</td><td>orotidine 5′-phosphate decarboxylase</td></tr>
            <tr><td>RA</td><td>1,223,786</td><td>T→C</td><td>L219L (TTA→CTA)</td><td><code>SMU_1297</code> →</td><td>hypothetical protein</td></tr>
            <tr><td>RA</td><td>1,380,458</td><td>C→A</td><td>G54G (GGC→GGA)</td><td><code>SMU_1450</code> →</td><td>amino acid permease</td></tr>
            <tr><td>RA</td><td>1,568,890</td><td>C→T</td><td>intergenic (−93/+26)</td><td><code>SMU_1647c</code> / <code>SMU_1648c</code></td><td>transcriptional regulator / hypothetical protein</td></tr>
            <tr><td>RA</td><td>1,576,987</td><td>G→C</td><td>R32G (CGC→GGC)</td><td><code>nrgA</code> ←</td><td>ammonium transporter</td></tr>
            <tr><td>RA</td><td>1,707,201</td><td>C→T</td><td>T8T (ACG→ACA)</td><td><code>SMU_1807c</code> ←</td><td>permease</td></tr>
            <tr><td>MC JC</td><td>1,892,336</td><td>(TAA)₄→₂</td><td>coding (806–811/840 nt)</td><td><code>SMU_2167</code> ←</td><td>50S ribosomal protein L2</td></tr>
            <tr><td>MC JC</td><td>1,893,464</td><td>Δ52 bp</td><td>deletion</td><td><code>[SMU_2024c]</code></td><td><code>SMU_2024c</code></td></tr>
            <tr><td>RA</td><td>1,932,168</td><td>(T)₆→₇</td><td>intergenic (−22/−133)</td><td><code>SMU_2057c</code> / <code>SMU_2058</code></td><td>cadmium-transporting ATPase / transcriptional regulator</td></tr>
          </tbody>
        </table>

        <h3>Unassigned Missing Coverage Evidence (3)</h3>
        <table>
          <thead>
            <tr>
              <th>Start</th>
              <th>End</th>
              <th>Size (bp)</th>
              <th>Gene(s)</th>
              <th>Interpretation</th>
            </tr>
          </thead>
          <tbody>
            <tr><td>406,343–407,229</td><td>407,537–407,235</td><td>7–1,195</td><td><code>[SMU_436c]</code></td><td>Ambiguous short-read call (<code>ISSmu1</code> repeat)</td></tr>
            <tr><td>529,100–529,287</td><td>530,293–529,290</td><td>4–1,194</td><td><code>[SMU_565c]–[SMU_566c]</code></td><td>Ambiguous short-read call (<code>ISSmu1</code> repeat)</td></tr>
            <tr><td>1,733,113–1,733,171</td><td>1,734,099–1,734,019</td><td>849–987</td><td><code>[aroG]–[aroH]</code></td><td>Presumed spontaneous deletion/rearrangement</td></tr>
          </tbody>
        </table>

        <h3>Unassigned New Junction Evidence (2)</h3>
        <table>
          <thead>
            <tr>
              <th>Junction Coordinates</th>
              <th>Freq</th>
              <th>Annotation / Genes</th>
            </tr>
          </thead>
          <tbody>
            <tr><td><code>1,260,223</code> = <code>1,307,288</code></td><td>97.9%</td><td><code>bacD</code> (coding 3935/4368 nt) / <code>SMU_1378–SMU_1379</code> (intergenic +101/−55)</td></tr>
            <tr><td><code>1,260,227</code> = <code>1,308,721</code></td><td>99.0%</td><td><code>bacD</code> (coding 3931/4368 nt) / <code>SMU_1379–leuD</code> (intergenic +860/+79)</td></tr>
          </tbody>
        </table>
      </details>

      <h2>References</h2>
      <ul>
        <li><strong>Kajfasz JK, Zuber P, Ganguly T, Abranches J, Lemos JA.</strong> 2021. Increased oxidative stress tolerance of a spontaneously occurring <em>perR</em> gene mutation in <em>Streptococcus mutans</em> UA159. <em>J Bacteriol</em> <strong>203</strong>:e00535-20. <a href="https://doi.org/10.1128/JB.00535-20" target="_blank" rel="noopener">doi:10.1128/JB.00535-20</a></li>
        <li><strong>Solano Morales AK, Cazano E, Pirani C, Jones G, Goode A, Walker AR, Sperduto A, Dwivedi B, Bantha P, Peter SD, McLellan LK, Alam MA, Shields RC.</strong> 2026. Genomic instability and biofilm determinants in <em>Streptococcus mutans</em>: insights from a sequence-defined arrayed transposon library. <em>J Bacteriol</em> <strong>208</strong>(7):e00174-26. <a href="https://doi.org/10.1128/jb.00174-26" target="_blank" rel="noopener">doi:10.1128/jb.00174-26</a></li>
      </ul>
    </div>

    <footer class="protocol-footer no-print">
      <a class="protocol-back" href="{{ '/resources/' | relative_url }}">&larr; Back to Resources</a>
      <a class="protocol-edit" href="https://github.com/theshieldslab/theshieldslab.github.io/edit/master/{{ page.path }}" target="_blank" rel="noopener">Edit on GitHub</a>
    </footer>

    <div class="protocol-print-footer">
      The Shields Lab &middot; https://theshieldslab.com{{ page.url }}
    </div>
  </article>
</div>
