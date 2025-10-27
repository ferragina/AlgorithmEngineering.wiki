This is the material for the course "Algorithms Engineering" taught (since 2009, see the historical [Algorithm Engineering's original page](http://didawiki.di.unipi.it/doku.php/magistraleinformaticanetworking/ae/start)) in the master's programme in [Computer Science and Networking](https://didattica.di.unipi.it/en/laurea-magistrale-in-informatica-e-networking/), held at the Department of Computer Science of the University of Pisa

## General infos

**Teacher**: <a href="https://www.santannapisa.it/en/paolo-ferragina">Paolo Ferragina</a>

**CFU:** 9 (first semester). 

**Course ID:** 531AA.

**Language:** English.    

**Question time:** Monday: 15-17, or by appointment (also in video-conferencing through the <a href="https://teams.microsoft.com/l/team/19%3Acugd-09QhcpWC8IYn49bgiEOgDvN8fHckev5hfM3nl41%40thread.tacv2/conversations?groupId=53bad018-95d5-408a-a122-1753a9bebce6&tenantId=c7456b31-a220-47f5-be52-473828670aa1">virtual room</a> of the course)

**News:** about this course will be distributed via a <a href="https://t.me/+0V9X3KAqx6MxZmI0">Telegram channel</a>.

**Official lectures schedule:** The schedule and content of the lectures are available below and with the <a href="https://unimap.unipi.it/registri/dettregistriNEW.php?re=11078475::::&ri=9142">official registro</a>.

## Goals

In this course, we will study, design, and analyze advanced algorithms and data structures for the efficient solution of combinatorial problems involving all basic data types, such as integers, strings, (geometric) points, trees, and graphs. The design and analysis will involve several models of computation— such as RAM, 2-level memory, cache-oblivious, and streaming— in order to take into account the architectural features and the memory hierarchy of modern PCs and the availability of Big Data upon which those algorithms could work. We will add to such theoretical analysis several other engineering considerations spurring from the implementation of the proposed algorithms and from experiments published in the literature.

Every lecture will follow a problem-driven approach that starts from a real software-design problem, abstracts it in a combinatorial way (suitable for an algorithmic investigation), and then introduces algorithms aimed at minimizing the use of some computational resources like time, space, communication, I/O, energy, etc. Some of these solutions will also be discussed at an experimental level, in order to introduce proper engineering and tuning tools for algorithmic development.

## Week Schedule of the Lectures
The course consists of 2 hours of lectures in the first three days of the week, from 9 AM to 11 AM.

- Monday:  9:00 - 11:00, Room Fib C 
- Tuesday: 9:00 - 11:00, Room Fib C 
- Wednesday:  9:00 - 11:00, Room Fib C

## Exam  

The exam will consist of a written test including two parts: **exercises and theory questions**. The exam is passed if in both parts the student gets a sufficient score (expressed in 30), which is then averaged.

The first (exercises) and the second (theory questions) parts of the exam can be split into different exam dates, even of different exam sessions. The exam dates are indicated in the calendar on ESAMI. If the second part is not passed or the student abandons the exam, (s)he can keep the rank of the first exam, but this may occur just once. The second time this happens, the rank of the first part is dropped, and the student has to do both parts again.

The schedule of the next exams follows, but the official dates/hours of the exams are in the <a href="https://esami.unipi.it/calendario.php"> website </a> of the University of Pisa, where you have to register to participate in the exam.

- **/11/2025, start at ****, rooms ****, MIDTERM: <a href="">text</a>, <a href="">solution</a>, <a href="">results</a>.
- **/12/2025, start at ****, rooms ****, FINAL TERM: <a href="">text</a>, <a href="">solution</a>, <a href="">results</a>.


## Background and Notes of the Course

I strongly suggest refreshing your knowledge about basic Algorithms and Data Structures by looking at the well-known book <a href="https://mitpress.mit.edu/books/introduction-algorithms-third-edition">Introduction to Algorithms, Cormen-Leiserson-Rivest-Stein (third edition)</a>. Specifically, I suggest you look at chapters 2, 3, 4, 6, 7, 8, 10, 11 (no perfect hash), 12 (no randomly built), 15 (no optimal BST), 18, 22 (no strongly connected components). Also, you could look at the <a href="http://videolectures.net/mit6046jf05_introduction_algorithms/">Video Lectures, by Erik Demaine and Charles Leiserson</a>, specifically Lectures 1-7, 9-10, and 15-17.

The content of the course will be covered mostly by the book published by *Cambridge University Press* as <a href="https://www.cambridge.org/core/books/pearls-of-algorithm-engineering/95061352D7263CCCBD4F243018236EB2">Pearls of Algorithm Engineering</a> (with its [errata corrige](https://docs.google.com/document/d/1FhZ6HbhOxulCDzuAaGdUN8zEkTQbeCO3jJlOFklB6gM)).

If you wish to practice on the exercise part of the exam, here is a <a href="https://www.dropbox.com/scl/fi/taudqp5f850zkbzy5eob3/esami-ALE.zip?rlkey=0n15lvibio1cduhfvbprybhl1&dl=0">zipped file</a> containing previous exercises.

## Lectures 

The lectures below also include some **EXTRA** material, which is suggested to be read for students aiming for high rankings.

<table class="table">
  <thead>
    <tr>
      <th scope="col">Date</th>
      <th scope="col">Topic</th>
      <th scope="col">Notes and Refs</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">15/09/25</th>
      <td>Refreshing some basic concepts on the analysis of algorithms: RAM model, time and space complexity, asymptotic analysis, polynomial versus exponential algorithms. Key issues about I/Os and hierarchical memory in managing massive datasets. The two-level memory model and I/O-costs. </td>
      <td>Chap. 1, and <a href="https://www.dropbox.com/scl/fi/t90hcxin9sle3jx3alq78/Why-Algorithm-Engineering.ppsx?rlkey=7syxv72lcxkqpt9u28mr2s0p0&dl=0">Introductory slides</a>.</td>
    </tr>

<tr>
      <th scope="row">16/09/25</th>
      <td>An example of I/O-analysis on the simple problem of summing items stored in an array. Other examples of I/O-analysis: binary search versus B-tree search. The role of the Virtual Memory system: a probabilistic analysis. </td>
      <td>Read B-tree <a href="https://en.wikipedia.org/wiki/B-tree"> note1 </a> and <a href="https://www.cs.cmu.edu/~ckingsf/bioinfo-lectures/btrees.pdf">note2</a></td>
    </tr>
<tr>
      <th scope="row">17/09/25</th>
      <td>Sorting versus Permuting, RAM versus two-level memory model. Permuting algorithm via sorting and scanning, and its I/O-bound.  Comments on the I/O complexity of sorting and permuting. Binary MergeSort: I/O-analysis. The multi-way mergesort, with I/O analysis. Comments on impact of data compression. </td>
      <td>Sect. 5.1.</td>
</tr>
<tr>
      <th scope="row"></th>
      <td><i>Students are warmly invited to refresh their know-how about the divide-and-conquer technique for algorithm design and Master Theorem for solving recurrent relations; and Binary Search Trees.</i> </td>
      <td>Lectures 2, 9, and 10 of <a href="http://videolectures.net/mit6046jf05_introduction_algorithms/">Demaine's course</a></td>
</tr>
<tr>
      <th scope="row">22/09/25</th>
      <td>Not given because the lecture rooms were not accessible.
      </td>
      <td></td>
</tr>
<tr>
      <th scope="row">23/09/25</th>
      <td>Snow Plow, with complexity proof and an example. The case of D disks, and the disk striping technique with I/O evaluation. Lower bound for sorting: comparisons and I/Os.
      <br><br><b>EXTRA</b> is the lower bound on permuting (sect. 5.2.2).
      </td>
      <td>Sect. 5.1.2 (snow plow), 5.2 and 5.2.1 (lower bound), and 5.4 (but no Greed Sort).</td>
</tr>
<tr>
      <th scope="row">24/09/25</th>
      <td>Quicksort: recap on best-case, worst-case, and average-case with analysis. 2-way, 3-way, and double-pivot partition for better in-memory quicksort. Bounded Quicksort with space analysis. Selection of kth-ranked item in O(n log n) time, O(n log k) time, and in linear average time (with proof). </td>
      <td>Sect. 5.3, 5.3.1 (2- and 3-way QS), 5.3.2 (pivot selection), 5.3.3 (bounded QS)</td>
</tr>
<tr>
      <th scope="row">29/09/25</th>
      <td> Multi-way Quicksort: definition, design, and I/O-complexity. Selection of k-1 "good pivot" via Oversampling. Proof of the expected time complexity of Multi-way Quicksort. </td>
      <td>Sect. 5.3.4</td>
</tr>
<tr>
      <th scope="row">30/09/25</th>
      <td>Random sampling: disk model, known length (algorithms and proofs). Random sampling on the streaming model: known length. Reservoir sampling on unknown length streams: Algorithm and proofs.</td>
      <td>Chap. 3</td>
</tr>
<tr>
      <th scope="row">01/10/25</th>
      <td>On the intersection problem: merge-based solution, binarySearch-based solution, mutual partitioning, doubling, two-level scan. Their analysis. Lower bound. Interpolation search, with its time and space analysis. </td>
      <td>Chap. 6 and sect. 9.3.</td>
</tr>
<tr>
      <th scope="row">06/10/25</th>
      <td>Lab: The new wave of privacy-preserving data structures.</td>
      <td><a href="https://www.dropbox.com/scl/fi/yy3dh6nhdw7z6mqk93nsz/Ring-ORAM.pdf?rlkey=66rzjfxwytxpxwnyrcw8im28b&dl=0">Slides</a> and talk by Mariagiovanna Rotundo.</td>
</tr>
<tr>
      <th scope="row">07/10/25</th>
      <td>Lab: The SDSL library.</td>
      <td><a href="https://www.dropbox.com/scl/fi/a97nylasb90x3xtq9f0dc/sdsl_a_gentle_introduction_finale.pdf?rlkey=mwrwrhz7ff25mdj0en4526olf&dl=0">Slides</a> and talk by Lorenzo Bellomo.</td>
</tr>
<tr>
      <th scope="row">08/10/25</th>
      <td>Lab: The SDSL library (contd).</td>
      <td>Slides of the previous lecture and talk by Lorenzo Bellomo.</td>
</tr>
<tr>
      <th scope="row">13/10/25</th>
      <td>Randomized data structures: skip list with time/space analysis and comments on I/Os. Randomized data structures: Treaps with their various types of operations: search a key, 3-sided range query.</td>
      <td><a href="http://didawiki.di.unipi.it/lib/exe/fetch.php/magistraleinformaticanetworking/ae/ae2011/04_ericksonnotes-treap-sl.pdf">Notes</a>, and see Demaine's lecture <a href="http://videolectures.net/mit6046jf05_demaine_lec12/">num. 12</a> on skip lists.</a></td>
</tr>
<tr>
      <th scope="row">14/10/25</th>
      <td>More on TREAPS: 3-sided range query, insert, delete, split, merge, and proof of their time complexity. Proof of the average depth of a Random Binary Search Tree (i.e., TREAP with random priorities). </td>
      <td>See notes previous lecture</td>
</tr>
<tr>
      <th scope="row">15/10/25</th>
      <td>String sorting: comments on the difficulty of the problem on disk, the lower bound. Multi-key Quicksort: algorithm and analysis. Ternary search tree. LSD-radix sort: asymptotic analysis in time and space, and proof of correctness.</td>
      <td>Chap. 7</td>
</tr>
<tr>
      <th scope="row">20/10/25</th>
      <td>String sorting: MSD-radix sort, uncompacted tries, and their implementation with arrays and hash tables. Prefix search: definition of the problem, reduction to lexicographic search of two types of pattern. Solution based on arrays, Front-coding, two-level indexing based on compacted tries. Analysis of space, I/Os, and time of all described solutions.<br><br><b>EXTRA</b> is the asymptotic analysis in time and space of MSD-radix sort (Sect. 7.2.1). </td>
      <td>Sect. 9.1 (array + FC), 9.4 (CT), 9.5 (PT).</td>
</tr>
<tr>
      <th scope="row">21/10/25</th>
      <td> Array-based string search. Two-level indexing based on Patricia Tries. Analysis of space, I/Os, and time of all described solutions. </td>
      <td></td>
</tr>
<tr>
      <th scope="row">27/10/25</th>
      <td>Substring search: definition, properties, reduction to prefix search. The Suffix Array. Binary searching the Suffix Array: p log n. Suffix Array construction via qsort and its asymptotic analysis. Array LCP and its construction in linear time, with example. Suffix trees: properties, construction from Suffix Arrays and LCP array. Search and mining algorithms over suffix arrays and suffix trees. </td>
      <td> All Chap. 10, but NO pages 156-158 for the use of LCP to get p + log n search (lemma 10.2). NO Skew and scan-based algorithms. NO sect 10.3.3. In sect 10.4 do only 10.4.4 (text mining). </td>
</tr>
<tr>
      <th scope="row">28/10/25</th>
      <td>Array LCP and its construction in linear time, with example. Suffix trees: properties, construction from Suffix Arrays and LCP array. Search and mining algorithms over suffix arrays and suffix trees. </td>
      <td> All Chap. 10, but NO pages 156-158 for the use of LCP to get p + log n search (lemma 10.2). NO Skew and scan-based algorithms. NO sect 10.3.3. In sect 10.4 do only 10.4.4 (text mining). </td>
</tr>
<tr>
      <th scope="row">10/11/25</th>
      <td> MIDTERM EXAM in Room D3 (Polo Fibonacci) </td>
      <td><a href="">Text</a> and <a href="">solution</a></td>
</tr><tr>
      <th scope="row">22/10/25</th>
      <td>Exercises. </td>
      <td></td>
</tr>
<tr>
      <th scope="row">**/10/25</th>
      <td>Hashing and hash tables: the dictionary problem, direct addressing, hashing with chaining, global rebuilding technique, time and space complexity. Computational unfeasibility of simple uniform hashing.</td>
      <td>Chap. 8 (i.e. 8.1 and 8.2) </td>
</tr>
<tr>
      <th scope="row">**/10/25</th>
      <td>Universal hashing (definition and properties). Three examples of Universal Hash functions, one with correctness proof. The "power of two choices" result. </td>
      <td>Sect. 8.3, study all theorems with proof, except Theo 8.3 without proof (only the statement).</td>
</tr>
<tr>
      <th scope="row">**/10/25</th>
      <td>Cuckoo hashing (with all proofs).</td>
      <td>Sect 8.5.</td>
</tr>
<tr>
      <th scope="row">**/10/25</th>
      <td>Minimal ordered perfect hashing: definition, properties, construction, space, and time complexity. Bloom Filter: properties, construction, query and insertion operations, error estimation (with proofs).</td>
      <td>Sect. 8.6 and 8.7 (extra is 8.7.1, Lower bound on BF space; don't do compressed BF)</td>
</tr>
<tr>
      <th scope="row">**/10/25</th>
      <td>Exercises on midterm topics.</td>
      <td> </td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Discussion on the probability of error in BF. Application of Bloom Filters to DBs, search engines and P2P. Spectral Bloom Filter and its probability of error. Exercises. </td>
      <td> </td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Exercises on the topics of the midterm exam</td>
      <td> </td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Exercises on the topics of the midterm exam</td>
      <td> </td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td> Prefix-free codes, the notion of entropy. Integer coding: the problem and some considerations. Shannon Theorem and optimal codes. The codes Gamma and Delta, space/time performance, and consideration on optimal distributions. Parameterized codes: Rice. </td>
      <td>Chap. 11</td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Another parameterized code: PForDelta. Elias-Fano code: definition, properties, and time/space complexity. Definition of Rank/Select operations and comments. Access and NextGEQ operations. Examples on Elias-Fano.</td>
      <td></td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Variable-byte code and (s,c)-dense code, with examples. </td>
      <td><a href="https://www.dropbox.com/scl/fi/kvsu8xgimzviprwqz8ily/byteCodes.py?rlkey=819i0rxoxu7rotm5t21md4jl4&dl=0">Python code</a> and <a href="https://www.dropbox.com/scl/fi/4or7migdiw2vrtp8d5o1d/VBcodes.pdf?rlkey=whmsv05dd5uforzrbw3zj4m7y&dl=0">slide</a></td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Lab activity with student's laptops on the <a href="https://github.com/simongog/sdsl-lite">SDSL library</a>: SDSL installation, the int_vector, vlc_vector, enc_vector, and a sketch of bit-vectors and rank/select ops.</td>
      <td><a href="https://www.dropbox.com/scl/fi/78oit8hp9z1vw34asqcvo/sdsl_a_gentle_introduction_finale.pdf?rlkey=39ntx2canyk34lone75bm3cdi&dl=0">slides 1-24</a></td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td> Computing the optimal setting of the parameters in (s,c)-dense codes. Interpolative code. Python code of the algorithms.</td>
      <td><a href="https://www.dropbox.com/scl/fi/mxid56u6r3cfof0wdp717/intCodes.py?rlkey=mfia066wa7pd8y1nf8ner7t73&dl=0">Python code</a></td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Rank and Select: definition and succinct solution for Rank in read-only mode and o(m) space and O(1) time. Succinctly encoding of binary trees. </td>
      <td>Chap. 15: 15.1.1 (no Select implementation); 15.1.2 and 15.2.1</td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Exercises on integer codes: gamma, delta, Rice, Interpolation, (s,c)-dense codes, Elias-Fano. </td>
      <td></td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>How to implement Rank-Select with Elias-Fano and get compressed space. Data Compression. Static, semistatic, and dynamic models for frequency estimation. Huffman (no proof of optimality) and relation to Entropy. Huffman coding: definition, properties and implementation.</td>
      <td>Chap. 12: 12.1 (no Lemmas 12.1-12.2, and their proofs).</td>
</tr>
<tr>
      <th scope="row">**/11/25</th>
      <td>Canonical Huffman: definition, properties and implementation. Arithmetic coding: definition, properties and implementation, with proofs of performance.</td>
      <td>Sect. 12.1.1, 12.2 all (no 12.5) </td>
</tr>
<tr>
      <th scope="row">**/12/25</th>
      <td>Arithmetic coding: the converter tool and entropy bounds. Dictionary-based compressors: properties and algorithmic structure. LZ77 and LZSS: algorithm, implementation, the issue of the finite window. Exercises</td>
      <td>Chap. 13 of the book. gzip and LZ77 and LZSS (13.1) but no LZ78 and LZW.</td>
</tr>
<tr>
      <th scope="row">**/12/25</th>
      <td>Exercises</td>
      <td></td>
</tr>
<tr>
      <th scope="row">0**/12/25, at **:00, room ***</th>
      <td>Final term exam</td>
      <td></td>
</tr>

</tbody>
</table>
