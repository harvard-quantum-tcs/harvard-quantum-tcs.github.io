---
layout: page
permalink: /seminar/
title: Seminar
description: 
nav: true
nav_order: 3
---

<html>
    <head>
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link href="https://fonts.googleapis.com/css2?family=Roboto+Serif:ital,opsz,wght@0,8..144,100..900;1,8..144,100..900&display=swap" rel="stylesheet">
        <style>
            body {
                font-family: "Roboto Serif", serif;
                font-optical-sizing: auto;
                font-weight: 200;
                font-size: 0.96rem;
            }
            strong, b {
            font-weight: 500;
            }
            h1 { font-weight: 350; }
            h2 { font-weight: 350; }
            h3 { font-weight: 350; }
            h4, h5, h6 { font-weight: 350; }
        </style>
    </head>
</html>


<style>
.seminar-page {
  max-width: 960px;
  margin: 0 auto;
  padding: 2rem 1.25rem;
}

.seminar-page h1 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.seminar-intro {
  font-size: 1.05rem;
  line-height: 1.7;
  margin-bottom: 0.5rem;
}

.seminar-note {
  color: #666;
  margin-bottom: 2rem;
}

.semester-block {
  border-top: 1px solid #ddd;
  padding: 1rem 0;
}

.semester-block summary {
  cursor: pointer;
  font-size: 1.25rem;
  font-weight: 600;
  list-style: none;
}

.semester-block summary::-webkit-details-marker {
  display: none;
}

.semester-block summary::after {
  content: "+";
  float: right;
  font-weight: 400;
}

.semester-block[open] summary::after {
  content: "−";
}

.seminar-table-wrapper {
  overflow-x: auto;
  margin-top: 1rem;
}

.seminar-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.95rem;
  color: #111;
  background: transparent;
}

.seminar-table th {
  text-align: left;
  padding: 0.75rem;
  border-bottom: 2px solid #222;
  font-weight: 600;
  color: #111;
}

.seminar-table td {
  padding: 0.85rem 0.75rem;
  border-bottom: 1px solid #e5e5e5;
  vertical-align: top;
  color: #111;
}

.seminar-table td:first-child {
  white-space: nowrap;
  width: 120px;
}

.seminar-table td:nth-child(2) {
  white-space: nowrap;
  width: 100px;
}

.seminar-table td a,
.seminar-table th a {
  color: inherit;
}

.seminar-table td a[href],
.seminar-table th a[href] {
  color: var(--global-theme-color, #0066cc);
}

.speaker-affiliation {
  display: block;
  color: #666;
  font-size: 0.9em;
  margin-top: 0.15rem;
}

.empty-row {
  color: #777;
  font-style: italic;
  text-align: center;
}
</style>



We host a weekly seminar on theoretical aspects of quantum science, bringing together researchers with interests in quantum information, quantum computation, quantum complexity theory, and mathematical physics. If you are interested in attending the seminar or giving a talk, please feel free to reach out to one of our <a href="https://harvard-quantum-tcs.github.io/people/">faculty members</a> or the Spring 2027 seminar organizer <a href="https://harris-junseo-lee.github.io/">Junseo Lee</a>.


<details open class="semester-block">
<summary>Fall 2026</summary>

<div class="seminar-table-wrapper">
    <table class="seminar-table">
    <thead>
        <tr>
        <th>Date</th>
        <th>Time</th>
        <th>Place</th>
        <th>Speaker</th>
        <th>Title</th>
        </tr>
    </thead>
    <tbody>
        
        <tr>
        <td>Dec. 1, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://smajidy.github.io/" target="_blank">Shayan Majidy</a>
            <span class="speaker-affiliation">QuEra and Harvard</span>
        </td>
        <td>Achieving the limits of automorphism gates</td>
        </tr>
        
        <tr>
        <td>Nov. 23, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td> - </td>
        <td>Open discussion</td>
        </tr>
        
        <tr>
        <td>Nov. 17, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://www.chaithanyarss.com/" target="_blank">Chaitanya Rayudu</a>
            <span class="speaker-affiliation">University of Cambridge</span>
        </td>
        <td>Spectral gap of Lee-Yang Hamiltonians</td>
        </tr>
        
        <tr>
        <td>Nov. 10, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://hmzhao.me/" target="_blank">Haimeng Zhao</a>
            <span class="speaker-affiliation">Caltech</span>
        </td>
        <td>Exponential quantum advantage in processing massive classical data</td>
        </tr>
        
        <tr>
        <td>Nov. 3, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://angusjlowe.github.io/" target="_blank">Angus Lowe</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td>The power of time reversal in Hamiltonian property testing</td>
        </tr>
        
        <tr>
        <td>Oct. 27, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://hwangy.github.io/" target="_blank">Yeongwoo Hwang</a>
            <span class="speaker-affiliation">Harvard</span>
        </td>
        <td>The power of unentanglement in quantum protocols</td>
        </tr>
        
        
        <tr>
        <td>Oct. 20, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://luongo.pro/" target="_blank">Alessandro Luongo</a>
            <span class="speaker-affiliation">Centre for Quantum Technologies, NUS</span>
        </td>
        <td>Shallow Circuits, Broad Implications</td>
        </tr>
        
        <tr>
        <td>Oct. 13, 2026</td>
        <td>2:00 PM</td>
        <td>Ory Forum</td>
        <td>
            <a href="#" target="_blank">Louis Schatzki</a>
            <span class="speaker-affiliation">IBM</span>
        </td>
        <td>Optimal Stabilizer Testing and Learning with Limited Quantum Memory</td>
        </tr>
        
        <tr>
        <td>Oct. 13, 2026</td>
        <td>1:00 PM</td>
        <td>Ory Forum</td>
        <td>
            <a href="#" target="_blank">Armando Bellante</a>
            <span class="speaker-affiliation">Max Planck Institute</span>
        </td>
        <td>The power of oracle access: Optimal sample and query complexity of the abelian state hidden subgroup problem</td>
        </tr>
        
        <tr>
        <td>Oct. 6, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://quantumsteampunk.umiacs.io/people/twesh-upadhyaya/" target="_blank">Twesh Upadhyay</a>
            <span class="speaker-affiliation">University of Maryland</span>
        </td>
        <td>Robustness-Runtime Tradeoff for Quantum State Transfer</td>
        </tr>
        
        <tr>
        <td>Sep. 29, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="#" target="_blank">Oren Renard</a>
            <span class="speaker-affiliation">Cornell</span>
        </td>
        <td>Frustration Free Stoquastic Local Hamiltonian with subconstant gap is in NP</td>
        </tr>
        
        <tr>
        <td>Sep. 22, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://www.mit.edu/~ladmon/" target="_blank">Zhaoyi Li</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td>Coherent Quantum Inference and Sample-Complexity Advantages from Quantum Purity Amplification</td>
        </tr>
        
        <tr>
        <td>Sep. 15, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 418</td>
        <td>
            <a href="https://scholar.google.com/citations?user=2cu_VL4AAAAJ&hl=en" target="_blank">Varun Upreti</a>
            <span class="speaker-affiliation">École Normale Supérieure</span>
        </td>
        <td>Bounding the computational power of bosonic systems</td>
        </tr>

        <tr>
        <td>Sep. 8, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://norahtan.github.io/" target="_blank">Xinyu (Norah) Tan</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td>Random dimension reduction and learning symmetric properties of quantum states</td>
        </tr>

        <tr>
        <td>Aug. 28, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://www.jacobbeckey.com/" target="_blank">Jacob Beckey</a>
            <span class="speaker-affiliation">UIUC</span>
        </td>
        <td>Beyond Approximate Orthogonality: Tight Bounds for Data Hiding and Property Testing under PPT Measurements</td>
        </tr>
        
        <tr>
        <td>Aug. 18, 2026</td>
        <td>3:30 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://sites.google.com/site/nengkunyu/" target="_blank">Nengkun Yu</a>
            <span class="speaker-affiliation">Stony Brook University</span>
        </td>
        <td>A The world of Pauli tomography is at your fingertips</td>
        </tr>
        
        <tr>
        <td>Aug. 18, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://www.cst.cam.ac.uk/people/tg508" target="_blank">Tom Gur</a>
            <span class="speaker-affiliation">University of Cambridge</span>
        </td>
        <td>A Quantum Polynomial Freiman-Ruzsa Theorem</td>
        </tr>

        <tr>
        <td>Jul. 28, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://sites.google.com/view/jonas-haferkamp/home" target="_blank">Jonas Haferkamp</a>
            <span class="speaker-affiliation">Ruhr-University Bochum</span>
        </td>
        <td>Random quantum circuits</td>
        </tr>
    </tbody>
    </table>
</div>
</details>

<details class="semester-block">
<summary>Spring 2026</summary>

<div class="seminar-table-wrapper">
    <table class="seminar-table">
    <thead>
        <tr>
        <th>Date</th>
        <th>Time</th>
        <th>Place</th>
        <th>Speaker</th>
        <th>Title</th>
        </tr>
    </thead>
    <tbody>
        <tr>
        <td>May 26, 2026</td>
        <td>2:00 PM</td>
        <td>Online</td>
        <td>
            <a href="https://scholar.google.com/citations?user=38YTpfkAAAAJ&hl=en" target="_blank">Shankar Balasubramanian</a>
            <span class="speaker-affiliation">Caltech</span>
        </td>
        <td>A passive self-correcting quantum memory in three dimensions</td>
        </tr>

        <tr>
        <td>Apr. 28, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="#">Jake Tan</a>
            <span class="speaker-affiliation">Harvard</span>
        </td>
        <td>1 Qubit</td>
        </tr>

        <tr>
        <td>Apr. 21, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://scholar.google.com/citations?user=-1jcoYAAAAAJ&hl=en" target="_blank">Wenjie Gong</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td>Robust multiparameter estimation using quantum scrambling</td>
        </tr>

        <tr>
        <td>Apr. 14, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 418</td>
        <td>
            <a href="https://scholar.google.com/citations?user=2-HjK9IAAAAJ&hl=en" target="_blank">Andrew Huang</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td>Separating quantum and classical advice with good codes</td>
        </tr>

        <tr>
        <td>Apr. 7, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://lukecoffman.github.io/" target="_blank">Luke Coffman</a>
            <span class="speaker-affiliation">Harvard</span>
        </td>
        <td> - </td>
        </tr>

        <tr>
        <td>Mar. 31, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://www.physics.harvard.edu/people/facpages/cotler" target="_blank">Jordan Cotler</a>
            <span class="speaker-affiliation">Harvard</span>
        </td>
        <td> - </td>
        </tr>

        <tr>
        <td>Mar. 24, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://scholar.google.com/citations?user=paH03m0AAAAJ&hl=en" target="_blank">Ishaan Kannan</a>
            <span class="speaker-affiliation">Harvard</span>
        </td>
        <td> Foundations for quantum speedups in noisy quantum experiments </td>
        </tr>

        <tr>
        <td>Mar. 10, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://scholar.google.com/citations?user=TxrGh_0AAAAJ" target="_blank">Chi-Fang (Anthony) Chen</a>
            <span class="speaker-affiliation">UC Berkeley</span>
        </td>
        <td> Tomography when you know the Hamiltonian </td>
        </tr>

        <tr>
        <td>Mar. 3, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://scholar.google.com/citations?user=lMmwI0cAAAAJ&hl=en" target="_blank">Jonathan Lu</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td> Average-case complexity of quantum stabilizer decoding </td>
        </tr>

        <tr>
        <td>Feb. 24, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://antonioannamele.com/" target="_blank">Antonio Anna Mele</a>
            <span class="speaker-affiliation">FU Berlin</span>
        </td>
        <td> Optimal learning of quantum channels in diamond distance </td>
        </tr>

        <tr>
        <td>Feb. 17, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://www.mit.edu/~azlokapa/index.html" target="_blank">Alexander Zlokapa</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td> - </td>
        </tr>

        <tr>
        <td>Feb. 10, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://www.mit.edu/~alexsc/" target="_blank">Alexander (Sascha) Schmidhuber</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td> - </td>
        </tr>

        <tr>
        <td>Feb. 3, 2026</td>
        <td>2:00 PM</td>
        <td>Goel 132</td>
        <td>
            <a href="https://antonioannamele.com/" target="_blank">Anirudh Krishna</a>
            <span class="speaker-affiliation">IBM Quantum</span>
        </td>
        <td> - </td>
        </tr>

    </tbody>
    </table>
</div>
</details>

<details class="semester-block">
<summary>Fall 2025</summary>
<div class="seminar-table-wrapper">
    <table class="seminar-table">
    <thead>
        <tr>
        <th>Date</th>
        <th>Speaker</th>
        </tr>
    </thead>
    <tbody>
        <tr>
        <td>Nov. 25, 2025</td>
        <td>
            <a href="https://scholar.google.com/citations?user=W5RQsVIAAAAJ&hl=en" target="_blank">Arkopal Dutt</a>
            <span class="speaker-affiliation">IBM Research</span>
        </td>
        </tr>

        <tr>
        <td>Nov. 18, 2025</td>
        <td>
            <a href="https://socfell.fas.harvard.edu/people/zixia-wei" target="_blank">Zixia Wei</a>
            <span class="speaker-affiliation">Harvard</span>
        </td>
        </tr>

        <tr>
        <td>Nov. 11, 2025</td>
        <td>
            <a href="https://www.physics.harvard.edu/people/facpages/cotler" target="_blank">Jordan Cotler</a>
            <span class="speaker-affiliation">Harvard</span>
        </td>
        </tr>

        <tr>
        <td>Nov. 4, 2025</td>
        <td>
            <a href="https://scholar.google.com/citations?user=Rtm5ZL8AAAAJ&hl=en" target="_blank">Alan Bidart</a>
            <span class="speaker-affiliation">QuEra Computing</span>
        </td>
        </tr>

        <tr>
        <td>Oct. 28, 2025</td>
        <td>
            <a href="https://scholar.google.com/citations?user=TxrGh_0AAAAJ" target="_blank">Chi-Fang (Anthony) Chen</a>
            <span class="speaker-affiliation">UC Berkeley</span>
        </td>
        </tr>

        <tr>
        <td>Oct. 21, 2025</td>
        <td>
            <a href="https://scholar.google.com/citations?user=rKbMdkQAAAAJ&hl=en" target="_blank">Joonho Lee</a>
            <span class="speaker-affiliation">Harvard</span>
        </td>
        </tr>

        <tr>
        <td>Oct. 14, 2025</td>
        <td>
            <a href="https://www.atulmantri.com/" target="_blank">Atul Mantri</a>
            <span class="speaker-affiliation">Virginia Tech</span>
        </td>
        </tr>

        <tr>
        <td>Oct. 14, 2025</td>
        <td>
            <a href="https://www.natalieparham.com/" target="_blank">Natalie Parham</a>
            <span class="speaker-affiliation">Columbia</span>
        </td>
        </tr>

    </tbody>
    </table>
</div>
</details>


<details class="semester-block">
<summary>Fall 2024</summary>
<div class="seminar-table-wrapper">
    <table class="seminar-table">
    <thead>
        <tr>
        <th>Date</th>
        <th>Time</th>
        <th>Place</th>
        <th>Speaker</th>
        <th>Title</th>
        </tr>
    </thead>
    <tbody>
        <tr>
        <td>Nov. 7, 2024</td>
        <td>4:00 PM</td>
        <td>Ory Forum</td>
        <td>
            <a href="https://scholar.google.com/citations?user=j_GVklEAAAAJ&hl=en" target="_blank">Ting-Chun Lin</a>
            <span class="speaker-affiliation">UC San Diego</span>
        </td>
        <td> - </td>
        </tr>

        <tr>
        <td>Oct. 31, 2024</td>
        <td>4:00 PM</td>
        <td>Ory Forum</td>
        <td>
            <a href="https://lgolowich.github.io/" target="_blank">Louis Golowich</a>
            <span class="speaker-affiliation">UC Berkeley</span>
        </td>
        <td> - </td>
        </tr>

        <tr>
        <td>Oct. 17, 2024</td>
        <td>4:00 PM</td>
        <td>Ory Forum</td>
        <td>
            <a href="https://www.aineshbakshi.com/" target="_blank">Ainesh Bakshi</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td> - </td>
        </tr>

        <tr>
        <td>Oct. 10, 2024</td>
        <td>4:00 PM</td>
        <td>Ory Forum</td>
        <td>
            <a href="https://sisi-zhou.github.io/" target="_blank">Sisi Zhou</a>
            <span class="speaker-affiliation">Perimeter</span>
        </td>
        <td> - </td>
        </tr>

        <tr>
        <td>Oct. 3, 2024</td>
        <td>4:30 PM</td>
        <td>Jefferson 250</td>
        <td>
            <a href="https://www.mit.edu/~aram/" target="_blank">Aram Harrow</a>
            <span class="speaker-affiliation">MIT</span>
        </td>
        <td> Randomized truncation </td>
        </tr>

        <tr>
        <td>Sep. 26, 2024</td>
        <td>4:00 PM</td>
        <td>Ory Forum</td>
        <td>
            <a href="https://scholar.google.com/citations?user=6QcU96MAAAAJ&hl=en" target="_blank">Jonathan Conrad</a>
            <span class="speaker-affiliation">FU Berlin</span>
        </td>
        <td> Decoding, uncomputing and cryptography from GKP codes </td>
        </tr>

        <tr>
        <td>Aug. 15, 2024</td>
        <td>4:00 PM</td>
        <td>Ory Forum</td>
        <td>
            <a href="https://simons.berkeley.edu/people/thiago-bergamaschi" target="_blank">Thiago Bergamaschi</a>
            <span class="speaker-affiliation">UC Berkeley</span>
        </td>
        <td> Quantum computational advantage with constant-temperature Gibbs sampling </td>
        </tr>
        
    </tbody>
    </table>
</div>
</details>


<details class="semester-block">
<summary>Fall 2023</summary>
<div class="seminar-table-wrapper">
    <table class="seminar-table">
    <thead>
        <tr>
        <th>Date</th>
        <th>Time</th>
        <th>Place</th>
        <th>Speaker</th>
        <th>Title</th>
        </tr>
    </thead>
    <tbody>
        <tr>
        <td>Nov. 30, 2023</td>
        <td>4:00 PM</td>
        <td>Jefferson 250</td>
        <td>
            <a href="https://research-information.bris.ac.uk/en/persons/nikolas-p-breuckmann" target="_blank">Nikolas Breuckmann</a>
            <span class="speaker-affiliation">Bristol</span>
        </td>
        <td> Quantum codes </td>
        </tr>

        <tr>
        <td>Nov. 16, 2023</td>
        <td>4:00 PM</td>
        <td>Jefferson 250</td>
        <td>
            <a href="https://ewintang.com/" target="_blank">Ewin Tang</a>
            <span class="speaker-affiliation">UC Berkeley</span>
        </td>
        <td> Learning quantum Hamiltonians at any temperature in polynomial time </td>
        </tr>

        <tr>
        <td>Oct. 26, 2023</td>
        <td>4:00 PM</td>
        <td>Jefferson 250</td>
        <td>
            <a href="https://pme.uchicago.edu/directory/liang-jiang" target="_blank">Liang Jiang</a>
            <span class="speaker-affiliation">Chicago</span>
        </td>
        <td> Co-designed quantum error correction </td>
        </tr>

        <tr>
        <td>Sep. 14, 2023</td>
        <td>4:00 PM</td>
        <td>Jefferson 250</td>
        <td>
            <a href="https://physics.dartmouth.edu/people/james-daniel-whitfield" target="_blank">James Daniel Whitfield</a>
            <span class="speaker-affiliation">Dartmouth</span>
        </td>
        <td> At the intersection of quantum computing and quantum chemistry </td>
        </tr>
    </tbody>
    </table>
</div>
</details>

