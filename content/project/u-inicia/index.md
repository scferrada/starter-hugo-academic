---
title: Developing Artificial Intelligence Processes in Graph Databases
summary: Principal Investigator. U-Inicia 2024, funded by the Vice-Rectorate for Research and Development of Universidad de Chile. October 2024 – January 2027.
tags:
  - Machine Learning
  - Graph Databases
date: '2024-10-27T00:00:00Z'

# Optional external URL for project (replaces project detail page).
external_link: ''

image:
  caption: ''
  focal_point: Smart

#links:
url_code: ''
url_pdf: ''
url_slides: ''
url_video: ''

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
---

The goal of this project is to define AI processes as operators of graph databases, both logically and physically. Defining logical operators means adding AI processes to the algebra of query languages, and defining their semantics, their algebraic properties and their interaction with the other operators of the language, for compatibility and optimization. Defining physical operators means designing and analyzing the algorithms that implement the logical operations, so that they run efficiently and effectively over massive data stored in secondary memory (disk).

The following master's and undergraduate thesis topics stem from this project. They come with funding, both a monthly stipend and travel support in case the thesis ends in a conference publication.

- [Master's thesis] **Computing Graph Embeddings inside a Database Management System**: This thesis seeks to define the training process of a graph neural network (GNN) in terms of database operations, with the goal of computing graph embeddings over massive data stored in secondary memory. This computation and training process will let the users of a graph database management system define, simply and declaratively, through a query, how they want to train/compute embeddings over a given graph (or a part of it, to be defined in the query).

- [Undergraduate thesis] **Implementation of a Training Module for Message-Passing Neural Networks in a Graph Database Management System**: To support the previous thesis, an undergraduate thesis is needed that implements an MPNN training module optimized to work on hard disk. This implementation will be done in an open-source graph database management system.

- [Master's thesis] **Definition and Implementation of Similarity Operations in Property Graph Management Systems**: Two sub-topics can be drawn from this topic, each of which can be a separate thesis. The general idea is to extend the GQL standard with similarity operations, as was previously done for SPARQL. The logical operations have to be defined, stating how they behave with the existing operations and any interesting properties from the optimization point of view. Then physical operators have to be implemented that run the logical operation efficiently. The sub-topic that arises here is the combined evaluation of graph pattern matching with similarity search. In this second topic, the student is expected to design and propose algorithms and/or data structures to improve the execution of this kind of query, which is crucial for multimedia graphs (with content embeddings) and for graph-based RAG systems.

- [Undergraduate thesis] **Implementation of Similarity-Operation Algorithms in Database Management Systems**: This undergraduate thesis seeks to extend an open-source database management system (e.g., PostgreSQL) to support similarity search and clustering operations and to evaluate their behavior, detecting potential avenues for optimization.

- [Undergraduate thesis] **Development of a Tensor Store for Apache Jena**: In previous work we defined similarity search and vector clustering operations in Apache Jena. Back then, vectors were generated *on the fly* from data extracted by the query itself. However, there are multimedia knowledge graphs that want to publish pre-computed vectors/embeddings, and there are currently few GDBMS alternatives with tensor stores for RDF. This thesis seeks to extend Apache Jena with a tensor store to natively run queries with similarity criteria and to ease the publication of multimedia graphs.