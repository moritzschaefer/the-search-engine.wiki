The search engine - Documentation
=================================

This file contains the documentation for this project. Some more technical docs can be found in the files in the doc folder. These were written throughout the development process and functioned as a guid to the development.

# Framework

We used entirely Python 3 to realize this project and used a bunch of popular python libraries to make our work more effective and professional. Here a list of these libraries:

## Testing

- nose
- mock

## HTTP/HTML

- requests
- lxml
- validators

## Data processing

- pandas
- numpy
- scipy

## Web Server for the App

- flask

# Testing

Our code is comprehensively tested and the tests also demonstrate the behaviour of the different modules and functions

# Run

To install and run the code you need a Python 3 environment and simply run

´python setup.py install´

Furthermore a Dockerfile is provided and the run_docker.sh script helps to run the code in a docker environment.
All scripts to run the modules and the server are contained in bin/


As it takes a very long time to crawl, parse, intermediate, pagerank and index the target website, we provide the service for you to test on the following URL:

´http://136.243.16.223:8910/search?query=hallo´

# Architecture/Pipeline

This Crawler/Search-Engine is partitioned in different, independently working, modules which, altogether, form a pipeline from crawling to serving an app, that provides the search engine. In this Section we want to introduce the modules and go into details on their features and implementation.

## Crawler

The crawler module contains the logic to download single webpage as well as traversing though the target website(http://dblp.uni-trier.de/) to hit on every page we care about. To respect the websites crawling policies, and as the crawler got blocked from time to time due to too many subsequent requests, the robots.txt is being parsed and its rules are being enforced. Also a throttle time between to consecutive downloads is ensured. The crawler paginates through all the listing of each category(journals, authors and conferences) and downloads the html for each of these pages to a directory. It is ensured, that the detail pages of the journals and conferences are being found and downloaded.
As there were many authors and the throttle had be at around one second to prevent the server from blocking us, crawling all the pages took more than two weeks.

## Parser

The parser, parses every html-file being found and tokenizes the words. The data being extracted from the html-files are the title, content, url, isbn, type and listingscount.
Providing a type which contains one of 'conference', 'journal' and 'author' allowed for searching explicitly for an author, or for a conference just by typing the keyword into the search bar. The parsed data was then saved to a JSON file, one for each html file. The listingscount field resulted from an analysis of the HTML and reflected how many listings appeared in a given document. For an author it would reflect the number of his publications for example. This number was scaled and used as the quality score in the indexing.

## Intermediate

To make the indexing and ranking easier, we added an intermediate module, which brought the data from the per-document basis (every document is represented by one file and contains the relating terms) to a per-term basis, where every term is represented by one document, containing all the numbers of ocurrences of all the documents.

## Pagerank

TODO

## Indexer

The indexer builds the final dictionary using the data from the intermediate: For each term, it reads the corresponding intermediate file, calculates the corresponding weights for each of the documents, ranks them and adds a line to the dictionary with the processed term, and a concatenated list of documents with weights. This custom file format allows for a fast search.

### Weights calculation

TODO:
...
Qscore, pagerank
Boost title and category

## Ranker

The ranker is, paired with the indexed documents (resulting in the dictionary file), the heart of the search engine. It can be passed a search query, which is first tokenized in the same way as in the Parser module. For each of those resulting tokens a document list is retrieved from the dictionary, along with weights for each document. These document lists are then combined to a final results list, which is then returned. That list, is ordered by the combined weight(score), and contains for each result the document-id and the calculated score for that document.

## Server

TODO
simply calls ranker, paginates results and displays details for each result.

# Issues and Solutions

TODO
