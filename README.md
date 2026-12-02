# EmailClassification

Spam/ham email classification with **k-nearest neighbours over TF-IDF vectors**, written in Java
as a sequential program and a multicore parallel version, then benchmarked for strong and weak
scaling on up to 12 cores. Built with Nikhil Keswaney for a parallel-computing course at RIT
(fall 2018), using Alan Kaminsky's [Parallel Java 2](https://www.cs.rit.edu/~ark/pj2.shtml) library.

## How it works

Classification runs in two programs:

1. **Document frequencies** ([`MakeIdfScoreSeq`](src/MakeIdfScoreSeq.java) /
   [`MakeIdfScoreSmp`](src/MakeIdfScoreSmp.java)): counts in how many emails each word appears and
   writes the IDF score of every word to a CSV. The parallel version is a PJ2 map-reduce job.
2. **Classification** ([`EmailClassifierSeq`](src/EmailClassifierSeq.java) /
   [`EmailClassifierSmp`](src/EmailClassifierSmp.java)):
   - computes TF-IDF for every email (in parallel, [`MakeScoresSmp`](src/MakeScoresSmp.java)),
   - picks the highest-scoring words as the feature set (sequential),
   - for each unclassified email, in parallel: cosine similarity against every labelled email,
     keep the *k* nearest ([`NeighbourVbl`](src/NeighbourVbl.java)), and label it by majority vote.

Cosine similarity was chosen over Spearman correlation after trying both: similar accuracy, faster.

## Results

Strong scaling of the classification program, 50 to 800 unclassified emails on 1 to 12 cores:

![Running time, speedup, efficiency and running-time model vs cores](docs/strong-scaling.png)

- Close to ideal: about **11× speedup on 12 cores** for the 500- and 800-email sets (efficiency ~0.9).
- Smaller sets drop to ~0.8 efficiency at 12 cores: the parallel share of the work shrinks while
  file I/O and sorting stay fixed.
- The map-reduce IDF program scaled badly on these small inputs: cluster start-up and
  communication cost more than the work itself.

Weak scaling, the scaling model and the per-section analysis are in the
[report](docs/report.pdf) (22 pages); more charts are in [`docs/charts/`](docs/charts) and the
slides in [`docs/presentation.pptx`](docs/presentation.pptx). The report does not measure
classification accuracy.

## Data

Labelled spam and ham came from the public SpamAssassin corpus and an Enron-derived spam collection;
the unlabelled emails to classify came from the [Enron email corpus](https://www.cs.cmu.edu/~./enron/).
All were preprocessed to lower-case CSV rows of `index,label,text` (label `0` = ham, `1` = spam,
`2` = unclassified). [`dataFiles/`](dataFiles) holds the labelled sets and unclassified sets of 10 to
about 2,500 emails; the larger inputs used in the report's benchmarks are not included. The IDF
outputs and small test sets used during development are in [`sampleFiles/`](sampleFiles). The Python helpers
in [`scripts/`](scripts) cleaned the data and drove the benchmark runs.

## Build and run

Requires Java and the Parallel Java 2 library (`pj2.jar`). The report targets Java 7; the code has not
been rebuilt since 2018.

```bash
export CLASSPATH=.:/path/to/pj2.jar
cd src && javac *.java && jar -cf project.jar *.class

# 1. IDF scores (sequential, or MakeIdfScoreSmp with threads=<n>)
java pj2 jar=project.jar MakeIdfScoreSeq ham.csv spam.csv unclassified.csv idf.csv

# 2. Classify with k nearest neighbours (parallel; EmailClassifierSeq for the sequential version)
java pj2 jar=project.jar cores=12 EmailClassifierSmp <k> ham.csv spam.csv unclassified.csv idf.csv
```

The benchmark runs used `k` = 100.

## Contributors

- Cliffton Fernandes ([@cliffton](https://github.com/cliffton)): classification (program 2), sequential and parallel
- Nikhil Keswaney ([@nikhilkeswaney](https://github.com/nikhilkeswaney)): TF-IDF scoring (program 1), sequential and parallel
