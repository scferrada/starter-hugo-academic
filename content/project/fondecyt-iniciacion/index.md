---
title: Knowledge Graph Extraction from Tabular Sources
summary: Principal Investigator. Fondecyt Iniciación No. 11251322, funded by ANID. April 2025 – March 2028.
tags:
  - Graph Databases
  - Database Interoperability
  - Relational Databases
date: "2025-04-01T00:00:00Z"

# Optional external URL for project (replaces project detail page).
#external_link: https://example.org

image:
  caption: ''
  focal_point: Smart
---

This Fondecyt project lays the groundwork for interpreting and exploiting data stored in relational databases as if they were knowledge graphs. The project aims not only to produce a physical and a virtual mapping from a relational database to a knowledge graph, but also to study how to optimize relational database management systems so that they can efficiently run analytical queries natively, such as computing paths, connectivity, communities and centrality.

The project runs until March 2028 and includes the following master's theses, which come with funding to be agreed with each student. Every thesis can lead to one or more publications, and the student will have financial support to travel and present their own work.

The topics are the following:

- **Definition and Implementation of Similarity Operators over GQL**: This thesis seeks to integrate similarity-based operations into GQL, the new standard graph query language. It requires extending the syntax and semantics of the language to define physical and logical operators for similarity search, similarity join and clustering. It is also expected to develop optimization heuristics for queries that use these operators.

- **Automatic Translation of GQL Queries to SQL**: Given a mapping function from relational databases to property graphs, this thesis topic seeks to develop a correct algorithm that translates GQL queries written for the property graph into equivalent SQL queries that run directly on the relational database. The translation algorithm is expected to recognize every opportunity to optimize the output query, both in execution time and in verbosity. As a first step, it is expected to translate queries containing graph patterns and some relational operators.

- **Efficient Execution of Navigational Queries in SQL**: A crucial component that sets graph databases apart from relational ones is the ability to run navigational queries over the data (RPQs). This thesis seeks to survey the current literature and to implement and evaluate methods for efficiently evaluating this kind of query on an open-source relational database management system.

- **Efficient Execution of Graph Analytics Queries in SQL**: This thesis seeks to design and implement efficient algorithms for evaluating graph analytics queries in relational database management systems. Analytical queries include community detection and the computation of similarity measures, among others.

- **Design of Efficient Algorithms for Evaluating Recursive Queries in SQL and GQL**: The vast majority of graph queries need the physical operators that implement recursion in SQL. Recursion is known to be inefficient in every database management system. This thesis seeks to produce a benchmark of different alternatives for running recursive queries and to determine in which cases each one is preferable. It also seeks to identify the existing bottlenecks and find innovative ways to remove them.