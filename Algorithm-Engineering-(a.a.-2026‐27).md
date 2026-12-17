This is the material for the course "Algorithms Engineering" taught (since 2009, see the historical [Algorithm Engineering's original page](http://didawiki.di.unipi.it/doku.php/magistraleinformaticanetworking/ae/start)) in the master's programme in [Computer Science and Networking](https://didattica.di.unipi.it/en/laurea-magistrale-in-informatica-e-networking/), held at the Department of Computer Science of the University of Pisa

## General infos

**Teacher**: <a href="https://www.santannapisa.it/en/paolo-ferragina">Paolo Ferragina</a>

**CFU:** 9 (first semester). 

**Course ID:** 531AA.

**Language:** English.    

**Question time:** Monday: 15-17, or by appointment (also via video conferencing through the <a href="https://teams.microsoft.com/l/team/19%3AqcL7SRIi6jP-4hakir9uZ0ISFkjN2P-FQsp8AkBPw_I1%40thread.tacv2/conversations?groupId=d59dcea1-a3f0-4480-ac4f-02e965c0221a&tenantId=c7456b31-a220-47f5-be52-473828670aa1">virtual room</a> of the course)

**News:** about this course will be distributed via a <a href="https://t.me/+w7aqNAW_wkgwZDVk">Telegram channel</a>.

**Official lecture schedule:** The schedule and content of the lectures are available below and with the <a href="https://unimap.unipi.it/registri/dettregistriNEW.php?re=11126547::::&ri=9142">official registro</a>.

## Goals

In this course, we will study, design, and analyze advanced algorithms and data structures for the efficient solution of combinatorial problems involving all basic data types, such as integers, strings, (geometric) points, trees, and graphs. The design and analysis will involve several models of computation— such as RAM, 2-level memory, cache-oblivious, and streaming— in order to take into account the architectural features and the memory hierarchy of modern PCs and the availability of Big Data upon which those algorithms could work. We will add to such theoretical analysis several other engineering considerations arising from the implementation of the proposed algorithms and from experiments published in the literature.

Every lecture will follow a problem-driven approach that starts from a real software-design problem, abstracts it in a combinatorial way (suitable for an algorithmic investigation), and then introduces algorithms aimed at minimizing the use of some computational resources like time, space, communication, I/O, energy, etc. Some of these solutions will also be discussed at an experimental level, in order to introduce proper engineering and tuning tools for algorithmic development.

## Week Schedule of the Lectures
The course consists of 2 hours of lectures in the first three days of the week, from 9 AM to 11 AM.

- Monday:  9:00 - 11:00, Room Fib C 
- Tuesday: 9:00 - 11:00, Room Fib E 
- Wednesday:  9:00 - 11:00, Room Fib C1

## Exam  

The exam will consist of a written test including two parts: **exercises and theory questions**. The exam is passed if, in both parts, the student gets a sufficient score (out of 30), which is then averaged.

The first (exercises) and the second (theory questions) parts of the exam can be split into different exam dates, even in different exam sessions. The exam dates are indicated in the calendar on ESAMI. If the second part is not passed or the student abandons the exam, (s)he can keep the rank of the first exam as long as (s)he wishes. But if the student decides to improve her grade and takes that part of the exam again, (s)he loses the previous grade.

The schedule of the next exams follows, but the official dates/hours of the exams are in the <a href="https://esami.unipi.it/calendario.php"> website </a> of the University of Pisa, where you have to register to participate in the exam.

- 09/11/2026, room D3 (Polo Fibonacci):  MidTerm <a href="https://www.dropbox.com/scl/fi/mz07i9l9rj6mej5rmbj22/AE_261109-Midterm.pdf?rlkey=tqjzqu4e4nwi04t8bsn484hca&dl=0">text</a>.
- 15/12/2026, room E (9-11):  FinalTerm <a href="">text</a>.
- **/01/2027, start at 9:00: <a href="https://www.dropbox.com/scl/fi/4k5ta23ssmgce4p0hqfap/AE_261215-Finalterm.pdf?rlkey=29db2p4ze3lvaxvjzwcellgdd&dl=0">text</a>, <a href="https://www.dropbox.com/scl/fi/ubjq6xerernopphhl7ly5/AE_261215-Finalterm-sol.pdf?rlkey=yaxjzo6oqemyjf2229rz75ddc&dl=0">solution</a>.


## Background and Notes of the Course

I strongly suggest refreshing your knowledge about basic Algorithms and Data Structures by looking at the well-known book <a href="https://mitpress.mit.edu/books/introduction-algorithms-third-edition">Introduction to Algorithms, Cormen-Leiserson-Rivest-Stein (third edition)</a>. Specifically, I suggest you look at chapters 2, 3, 4, 6, 7, 8, 10, 11 (no perfect hash), 12 (no randomly built), 15 (no optimal BST), 18, 22 (no strongly connected components). Also, you could look at the <a href="http://videolectures.net/mit6046jf05_introduction_algorithms/">Video Lectures, by Erik Demaine and Charles Leiserson</a>, specifically Lectures 1-7, 9-10, and 15-17.

The content of the course will be covered mostly by the book published by *Cambridge University Press* as <a href="https://www.cambridge.org/core/books/pearls-of-algorithm-engineering/95061352D7263CCCBD4F243018236EB2">Pearls of Algorithm Engineering</a> (with its [errata corrige](https://docs.google.com/document/d/1JZBTZ7gLHpPodrTtI-jONQ8RKviA40dz/edit?usp=sharing&ouid=109182877424118031348&rtpof=true&sd=true)).

If you wish to practice on the exercise part of the exam, here is a <a href="https://www.dropbox.com/scl/fi/taudqp5f850zkbzy5eob3/esami-ALE.zip?rlkey=0n15lvibio1cduhfvbprybhl1&dl=0">zipped file</a> containing previous exercises.

If you missed some lectures, you can watch <a href="https://www.dropbox.com/scl/fi/80nbggv66999ifrdb3u1x/VideoLectures-AlgEng.zip?rlkey=vhhlior72glg4wy9qf5baai13&dl=0">these videos</a> that were taken from the course offered during the COVID period. Please, note that not all content of those videos has been offered this year, too.

## Lectures

The lectures below also include some additional material; we recommend it for students aiming for high rankings.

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
      <th scope="row">15/09/26</th>
      <td>Refreshing some basic concepts on the analysis of algorithms: RAM model, time and space complexity, asymptotic analysis, polynomial versus exponential algorithms. Key issues about I/Os and hierarchical memory in managing massive datasets. The two-level memory model and I/O-costs. An example of I/O-analysis on the simple problem of summing items stored in an array. </td>
      <td>Chap. 1 and <a href="https://www.dropbox.com/scl/fi/o2hrq2j4gs6zw3w33m76l/Why-Algorithm-Engineering.pptx?rlkey=xvhcd0e5paxejo7yam5j9uy61&dl=0">slide. </td>
    </tr>
<tr>
      <th scope="row">16/09/26</th>
      <td>Other examples of I/O-analysis: binary search versus B-tree search. The role of the Virtual Memory system: a probabilistic analysis. </td>
      <td>Read B-tree <a href="https://en.wikipedia.org/wiki/B-tree"> note1 </a> and <a href="https://www.cs.cmu.edu/~ckingsf/bioinfo-lectures/btrees.pdf">note2</a>.</td>
    </tr>
<tr>
      <th scope="row"></th>
      <td><i>Students are warmly invited to refresh their know-how about the divide-and-conquer technique for algorithm design, the Master Theorem for solving recurrence relations, and Binary Search Trees.</i> </td>
      <td>Lectures 2, 9, and 10 of <a href="http://videolectures.net/mit6046jf05_introduction_algorithms/">Demaine's course</a></td>
</tr>
<tr>
      <th scope="row">21/09/26</th>
      <td>Sorting versus Permuting, RAM versus two-level memory model. Permuting algorithm via sorting and scanning, and its I/O-bound.  Comments on the I/O complexity of sorting and permuting. Binary MergeSort: I/O-analysis.</td>
      <td>Sect. 5.1.</td>
</tr>
<tr>
      <th scope="row">22/09/26</th>
      <td>NO LECTURE</td>
      <td></td>
</tr>
<tr>
      <th scope="row">23/09/26</th>
      <td>The multi-way mergesort, with I/O analysis. Comments on the impact of data compression. Snow Plow, with complexity proof and an example. The case of D disks and the disk striping technique with I/O evaluation. 
      </td>
      <td>Sect. 5.1.2 (snow plow), and 5.4 (but no Greed Sort).</td>
</tr>
<tr>
      <th scope="row">28/09/26</th>
      <td>Lower bound for sorting: comparisons and I/Os. Quicksort: recap on best-case, worst-case, and average-case with analysis. 2-way, 3-way, and double-pivot partition for better in-memory quicksort. Bounded Quicksort with space analysis. 
      <br><br><b>EXTRA</b> is the lower bound on permuting (sect. 5.2.2).
      </td>
      <td>Sect. 5.2 and 5.2.1 (lower bound). Sect. 5.3, 5.3.1 (2- and 3-way QS), 5.3.3 (bounded QS)</td>
</tr>
<tr>
      <th scope="row">29/09/26</th>
      <td>How to choose a good pivot. Selection of kth-ranked item in O(n log n) time, O(n log k) time, and in linear average time (with proof). Multi-way Quicksort: definition, design, and I/O-complexity. </td>
      <td>Sect. 5.3.2 (pivot selection), Sect. 5.3.4 (multi-way QS).</td>
</tr>
<tr>
      <th scope="row">30/09/26</th>
      <td>Selection of k-1 "good pivots" via Oversampling. Proof of the expected time complexity of Multi-way Quicksort. Random sampling: definition, a simple algorithm with its time complexity cost and cons.</td>
      <td>Chap. 3 (random sampling)</td>
</tr>
<tr>
      <th scope="row">05/10/26</th>
      <td>NO LECTURE</td>
      <td></td>
</tr>
<tr>
      <th scope="row">06/10/26</th>
      <td>Random sampling: disk model, known length (algorithms and proofs). Random sampling on the streaming model: known length. Reservoir sampling on unknown-length streams: Algorithm and proofs.</td>
      <td>Chap. 3</td>
</tr>
<tr>
      <th scope="row">07/10/26</th>
      <td>NO LECTURE</td>
      <td></td>
</tr>
<tr>
      <th scope="row">12/10/26</th>
      <td>Randomized data structures: skip list with time/space analysis and comments on I/Os. What is a TREAP: construction and geometric interpretation. 3-sided range queries and their solution, with its output-sensitive time complexity.</td>
      <td>see Demaine's lecture <a href="http://videolectures.net/mit6046jf05_demaine_lec12/">num. 12</a> on skip lists.</a>, Notes on <a href="https://www.dropbox.com/scl/fi/uq078umwm0sntfe0awpe2/04__EricksonNotes-Treap-SL.pdf?rlkey=u00drniv8szrlea7efnzeaq4h&dl=0">Treaps</a>.</td>
</tr>
<tr>
      <th scope="row">13/10/26</th>
      <td>More on TREAPS: 3-sided range query, insert, delete, split, merge, and proof of their time complexity. Proof of the average depth of a Random Binary Search Tree (i.e., TREAP with random priorities). </td>
      <td>See notes previous lecture</td>
</tr>
<tr>
      <th scope="row">14/10/26</th>
      <td>On the intersection problem: brute-force solution, merge-based solution, binarySearch-based solution, mutual partitioning, doubling, two-level scan. Their time analysis. Lower bound and optimality. </td>
      <td>Chap. 6. </td>
</tr>
<tr>
      <th scope="row">19/10/26</th>
      <td>Interpolation search, with its time and space analysis. String sorting: comments on the difficulty of the problem on disk, the lower bound. Multi-key Quicksort: algorithm and analysis. </td>
      <td>Sect. 9.3 (interpolation search). Chap. 7.</td>
</tr>
<tr>
      <th scope="row">20/10/26</th>
      <td>Ternary search tree. LSD-radix sort: asymptotic analysis in time and space, and proof of correctness.</td>
      <td></td>
</tr>
<tr>
      <th scope="row">21/10/26</th>
      <td>String sorting: MSD-radix sort, uncompacted tries, and their implementation with arrays and hash tables. Prefix search: definition of the problem, reduction to lexicographic search of two types of patterns.<br><br><b>EXTRA</b> is the asymptotic analysis in time and space of MSD-radix sort (Sect. 7.2.1). </td>
      <td>Sect. 9.4 (CT).</td>
</tr>
<tr>
      <th scope="row">26/10/26</th>
      <td>Front-coding, two-level indexing based on compacted tries. Analysis of space, I/Os, and time. Two-level indexing based on Patricia Tries. Analysis of space, I/Os, and time.</td>
      <td>Sect. 9.1 (array + FC), 9.5 (PT).</td>
</tr>
<tr>
      <th scope="row">27/10/26</th>
      <td>Substring search: definition, properties, reduction to prefix search. The Suffix Array. Binary searching the Suffix Array: p log n. Suffix Array construction via qsort and its asymptotic analysis. Suffix trees: properties, construction from Suffix Arrays and LCP array, search operations. Array LCP and its construction in quadratic time. </td>
      <td> All Chap. 10, but NO pages 156-158 for the use of LCP to get p + log n search (lemma 10.2). NO Skew and scan-based algorithms. NO sect 10.3.3. In sect 10.4 do only 10.4.4 (text mining). </td>
</tr
<tr>
      <th scope="row">28/10/26</th>
      <td>Array LCP and its construction in linear time, with an example.</td>
      <td> </td>
</tr>
<tr>
      <th scope="row">02/11/26</th>
      <td>Data Compression. Static, semistatic, and dynamic models for frequency estimation. Entropy. Huffman coding: definition, properties, relation to Entropy, and implementation.  <br><b>EXTRA:</b> Proof of Huffman's optimality and cost</td>
      <td>Chap. 12.</td>
</tr>
<tr>
      <th scope="row">02/11/26 (afternoon)</th>
      <td>Exercises on midterm exam topics. <td> </td>
</tr>
<tr>
      <th scope="row">03/11/26</th>
      <td>Canonical Huffman: definition, properties and implementation.  <td> </td>
</tr>
<tr>
      <th scope="row">04/11/26</th>
      <td>Arithmetic coding: algorithm, properties, the converter tool, correctness, and entropy bounds. Comparison against Huffman's coding. <td> </td>
</tr>
<tr>
      <th scope="row">09/11/26</th>
      <td>MidTerm exam <td> </td>
</tr>
<tr>
      <th scope="row">10/11/26</th>
      <td>Exercises on (canonical) Huffman and Arithmetic coding and decoding.<td> </td>
</tr>
<tr>
      <th scope="row">11/11/26</th>
      <td>More exercises on statistical coding.<td> <a href="https://unipiit-my.sharepoint.com/shared?listurl=https%3A%2F%2Funipiit%2Dmy%2Esharepoint%2Ecom%2Fpersonal%2Fm%5Fodorisio%5Fstudenti%5Funipi%5Fit%2FDocuments&id=%2Fpersonal%2Fm%5Fodorisio%5Fstudenti%5Funipi%5Fit%2FDocuments%2FPublic%2FAE26%20Huffman%20and%20arithmetic%20con%20esercizi%20extra%2Epdf&parent=%2Fpersonal%2Fm%5Fodorisio%5Fstudenti%5Funipi%5Fit%2FDocuments%2FPublic&share=cQqh%2Df%5FlaIiRQ4zQozTuHBQ9EgUC1bLS1GQseYNi3pxeo4C0lA&isSPOFile=1&ovuser=d97360e3%2D138d%2D4b5f%2D956f%2Da646c364a01e%2Cpaolo%2Eferragina%40santannapisa%2Eit&TeamsCID=bab2bd4e%2De31c%2D47cf%2D9d95%2D3ec1b1c64597&OR=Teams%2DHL&CT=1795435123175&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiI1MC8yNjExMDEwMDcxNiIsIkhhc0ZlZGVyYXRlZFVzZXIiOnRydWV9&linkOpenTime=1795435123177&CID=2aa751a2%2D40b4%2D4001%2D31df%2Dba08ced285f5&cidOR=SPO">exercises</a></td>
</tr>
<tr>
      <th scope="row">16/11/26</th>
      <td>Research seminar on Machine Learning for Data Indexing and Compression.<td> </td>
</tr>
<tr>
      <th scope="row">17/11/26</th>
      <td>Lempel-Ziv family of compressors: LZ77 (also with bounded window), LZ78 and LZW, with examples.<td> Chap. 13 (no 13.4)</td>
</tr>
<tr> 
<th scope="row">18/11/26</th>
<td>Integer coding: the problem and some considerations. The codes Unary, Gamma, Delta, Variable-byte. Parameterised codes: Rice, PForDelta. Considerations on their space/time performance, and optimality. </td>
      <td>Chap. 11 of the book. No (s,c)-dense code. </td>
</tr>
<tr>
      <th scope="row">23/11/26 (mattina)</th>
      <td> Exercises on integer codes and LZ-based compression. </td>
      <td> Some exercises on LZ-compression taken from <a href="https://www.dropbox.com/scl/fi/0jkvp0wiyvwhbdzmhn6x2/ALE-Esercizi-su-LZ-et-alii.pdf?rlkey=crznb5burjmjs74s7y6tkuq6t&st=3ylxeo5r&dl=0">here</a>. Some exercises on integer's compression taken from <a href="https://unipiit-my.sharepoint.com/shared?listurl=https%3A%2F%2Funipiit%2Dmy%2Esharepoint%2Ecom%2Fpersonal%2Fm%5Fodorisio%5Fstudenti%5Funipi%5Fit%2FDocuments&id=%2Fpersonal%2Fm%5Fodorisio%5Fstudenti%5Funipi%5Fit%2FDocuments%2FPublic%2FAE26%20integer%20coding%2Epdf&parent=%2Fpersonal%2Fm%5Fodorisio%5Fstudenti%5Funipi%5Fit%2FDocuments%2FPublic&shareLink=1&ga=1&share=cQpAzzCp2lgdSqXK5ot1gc7MEgUDKb5TatyIxX%5FFop4EEm%5F3Gg">here</a>
 </td>
</tr>
<tr>
      <th scope="row">23/11/26 (pomeriggio)</th>
      <td> Interpolative code, with examples. </td>
      <td></td>
</tr>
<tr>
      <th scope="row">24/11/26</th>
      <td>Elias-Fano code: definition, properties, access, and NextGEQ operations with their time/space complexity.  </td>
      <td></td>
</tr>
<tr>
      <th scope="row">25/11/26</th>
      <td>The case of Columnar and Graph DBs: algorithm engineering at an Italian company.  </td>
      <td><a href="https://www.dropbox.com/scl/fi/aafvleddfwwlo4t0tmgj7/Seminario_UNIPI_25-11-2026_EN.pdf?rlkey=i1myygg2hnbbvt9za59d76apn&dl=0">Slides</a></td>
</tr>
<tr>
      <th scope="row">30/11/26</th>
      <td>Hashing and hash tables: the dictionary problem, direct addressing, hashing with chaining, time and space complexity. Computational infeasibility of simple uniform hashing. Universal hashing (definition and properties). One example of universal hash functions, with correctness proof. Other two examples of universal hash functions, without correctness proof. The "power of two choices" result. </td>
      <td>Sez. 8.1, 8.2, and 8.3, study all theorems with proof, except Theo 8.3 without proof (only the statement).</td>
</tr>
<tr>
      <th scope="row">01/12/26</th>
      <td> Cuckoo hashing: definition, operations, time/space complexity and an example.</td>
      <td>Sect 8.5.</td>
</tr>
<tr>
      <th scope="row">02/12/26</th>
      <td>Bloom Filter: properties, construction, query and insertion operations, error estimation (with proofs). Discussion on the probability of error in BF. Application of Bloom Filters to DBs, search engines, and P2P. Spectral Bloom Filter and its probability of error.</td>
      <td>Sect. 8.6 and 8.7 (extra is 8.7.1, Lower bound on BF space; don't do compressed BF)</td>
</tr>
<tr>
      <th scope="row">07/12/26</th>
      <td>Exercises</td>
      <td><a href="https://teams.microsoft.com/l/meetingrecap?driveId=b%21WgdwIj1ERUy-X4CChcU8a3YfTRlOOrVNi6wrno9aS2zUBYAa5JFYQ5LFxCm967Op&driveItemId=01VEJ5RKBWMPHLRT7K35AZQ34WY6FQDNSC&sitePath=https%3A%2F%2Funipiit.sharepoint.com%2Fsites%2Fa__td_71303%2FShared+Documents%2FGeneral%2FRecordings%2FLezione+del+7-12-2026-20261207_090632-Registrazione+della+riunione.mp4%3Fweb%3D1&fileUrl=https%3A%2F%2Funipiit.sharepoint.com%2Fsites%2Fa__td_71303%2FShared+Documents%2FGeneral%2FRecordings%2FLezione+del+7-12-2026-20261207_090632-Registrazione+della+riunione.mp4%3Fweb%3D1&threadId=19%3AqcL7SRIi6jP-4hakir9uZ0ISFkjN2P-FQsp8AkBPw_I1%40thread.tacv2&organizerId=ed844c80-4788-4df8-9c12-8134bcd3e48c&tenantId=c7456b31-a220-47f5-be52-473828670aa1&callId=756efde4-de61-4e2f-aa3a-3ee26ca6ddfe&threadType=space&meetingType=Unknown&channelType=Standard&replyChainId=1796630420137&subType=RecapSharingLink_RecapChiclet&recapType=RecordingAndTranscript">Link to video-lecture</a></td>
</tr>
<tr>
      <th scope="row">09/12/26</th>
      <td>Exercises</td>
      <td></td>
</tr>
<tr>
      <th scope="row">15/12/26, at 09:00, room E (Polo Fibonacci)</th>
      <td>Final term exam</td>
      <td></td>
</tr>

</tbody>
</table>
