# Welcome Selecta wiki!
## Introduction
The aim of Selecta is to provide a first fast filtering phase into a cascading ranking environment. Modern search engines hugely exploits pruning and tearing to achieve their impressive performance. 

## Background and Related work
Modern search engines's architecture use a cascade of rankers. The Web is inherently enormous and even the largest clusters of computers are not able to handle online queries over the full data set. For this reason we need a certain kind of layering that allows us to filter out the documents that are unlikely to give relevant results to a specific query, in a way that we can process just a small subset of the whole collection and in this way improve our search engine performance.
The concerning thing is how can we build an optimal first predictive first layer inverted index that efficiently keeps the documents that are likely to give us the best results?
In this project we achieve this result using two categories of first layer structures, each one of those will have three different structures. Those categories are:

* Normal predictive structures
* Hits predictive structures 

Each one of those will have those three categories:
* Term-wise predictive inverted index
* Pair-wise predictive inverted index
* Pair-wise-d predictive inverted index


