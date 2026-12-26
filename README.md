# Branching number of geodesic spanning trees

Zenodo: [doi:10.5281/zenodo.24062423](https://doi.org/10.5281/zenodo.24062423) (all versions).

Paper: *Every geodesic spanning tree of a Cayley graph has branching number equal to the growth rate*, by Yitzchak Shmalo.

A spanning tree T of a graph G, rooted at o, is geodesic if every vertex is at the same distance from o in T as in G. Every geodesic spanning tree of an infinite, connected, locally finite, quasi-transitive graph has branching number equal to the growth rate of the graph. For Cayley graphs this answers a question of Lyons (C. R. Acad. Sci. Paris 1995), repeated as Question 3.12 of Lyons and Peres, Probability on Trees and Networks; it was known for lexicographically constructed trees. It follows that the homesick random walk RW_lambda on such a graph is transient for lambda below the growth rate and recurrent above it.

The proof rests on a theorem on rooted trees due to Lyons: if the number of vertices in the first n levels below every vertex is at most a constant multiple of the number in the ball of radius n about the root, then the branching number equals the growth rate. This contains Furstenberg's theorem on subperiodic trees, as reinterpreted by Lyons. A version for graphs covers rough-geodesic spanning trees of ball quasisubregular graphs.

Files: [`paper.pdf`](paper.pdf), and its source `paper.tex` with `references.bib` (amsart, cleveref; compile with pdflatex and bibtex).
