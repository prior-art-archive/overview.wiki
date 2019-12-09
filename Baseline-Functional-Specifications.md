Over the past year the MIT and Cisco team has been working together to maintain v1 of Prior Art Archive while also working to develop a v2 that improves the functionality and architecture.  That process has had some challenges but more importantly has resulted in a wealth of lessons learned.

This document is an attempt to translate those challenges and lessons into a new "baseline" architecture which is intended to:

1. Minimize ongoing server costs.
2. Support the two primary user types (uploader and searcher) either directly, or via modular components developed outside of our core team.
3. Ensure maintainability by thoroughly documenting each system component and ensuring that logs / debug trails are accessible to current and future developers.

## Functional Components

This section outlines a series of functional components which would be part of a complete product offering.  This document does not make an attempt to prioritize these components but rather to lay out a vision for the complete system in a way that would support iterative development by pursuing each component individually.

* [Identity / Account API](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#identity--account-api)
* [File upload API](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#file-upload-api)
* [File de-duplication](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#file-de-duplication)
* [Metadata extraction](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#metadata-extraction)
* [Bulk upload](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#bulk-upload)
* [Web upload interface](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#web-upload-interface)
* [Upload status / review interface](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#upload-status--review-interface)
* [Centralized logging](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#centralized-logging)
* [Centralized monitoring / alerts](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#centralized-monitoring--alerts)
* [Upload archival](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#upload-archival)
* [CPC Decoration](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#cpc-decoration)
* [Upload indexing (primary)](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#upload-indexing)
* [Search interface (primary)](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#upload-indexing-primary)
* [USPTO query parsing](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#uspto-query-parsing)
* [Upload indexing (third party)](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#upload-indexing-third-party)

### Identity / Account API

A service responsible for authentication, likely using some variant of OAuth.

#### This will support

* Account registration
* Account authentication (logging in)

#### This will be used by

* [File upload API](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#file-upload-api)
* [Web upload interface](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#web-upload-interface)
* [Upload status / review interface](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#upload-status--review-interface)
* [Search interface (primary)](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#search-interface-primary)

### File upload API

A service responsible for receiving and processing individual file uploads.  This service would be primarily responsible for coordinating the upload process, centralizing error handling, and ensuring that each step in the pipeline is followed correctly.

#### This will support

* Upload a single file (via API)
* Look up status for a past upload
* Invoke pipeline components for the upload (e.g. de-duplication, metadata extraction, archival, indexing)

#### This will be coupled to the architecture

* It will read and write from / to the document database.
* It will read and write from / to s3.

#### This will be invoked by

* [Bulk upload mechanism](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#bulk-upload-mechanism)
* [Web upload interface](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#web-upload-interface)

### File de-duplication

This is an upload pipeline component that takes a document identifier and indicates if it is a duplicate in the system.

#### This will support

* Determining all other instances of a specified document.

#### This will be coupled to the architecture

* It will read from the document database.
* It will read from s3.

#### This will be invoked by

* [File upload API](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#file-upload-api)

### Metadata extraction

This is an upload pipeline component that takes a document identifier and extracts core metadata

#### This will support

* Extracting any metadata needed by other components of the system (e.g. indexing)

#### This will be coupled to the architecture

* It will read from the upload database.
* It will access s3.

#### This will be invoked by

* [File upload API](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#file-upload-api)

### Bulk upload

Key stakeholders need a way to upload tens / hundreds / thousands of files in one setting.  Bulk upload would likely take the form of SFTP + a lambda trigger that invokes the upload API, though in theory there are other types of client possible that should be at least briefly considered (e.g. utility scripts, native applications, web interfaces).

#### This will support

* Uploading multiple files to the upload API in one user action.

#### This will be coupled to the architecture

* [Identity / Account API](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#identity--account-api)

#### This will be invoked by

* The user directly

### Web upload interface

The web upload interface would allow a user to upload an individual PDF file into the system.

#### This will support

* Uploading of a single file to the upload API.
* Success / Failure indication that the upload arrived (not necessarily that it was processed)

#### This will be coupled to the architecture

* TBD

#### This will be invoked by

* TBD (possibly the user directly; possibly triggered by an SFTP event)

### Upload status / review interface

A user interface that allows uploaders to see their upload history and upload status / outcomes.

#### This will support

* Presenting a list of past uploads
* Displaying statuses / errors associated with past uploads
* Retrying uploads
* Administrator view of all uploads

#### This will be coupled to the architecture

* Reading from / writing to the upload database
* Reading from S3

#### This will be invoked by

* The end user directly

### Centralized logging

We want all systems to log in a way that can be explored centrally.  This will likely leverage something like [Loki](https://github.com/grafana/loki)

#### This will support

* Debugging by looking at logs across multiple parts of the system

#### This will be coupled to the architecture

* Scraping log files from each system component

#### This will be invoked by

* Developers and system administrators directly

### Centralized monitoring / alerts

We want all systems to report key metrics in a way that can be monitored centrally.  This will likely leverage something like [Prometheus](https://prometheus.io/)

#### This will support

* Alerting when a portion of the system is down
* Alerting when key metrics indicate a system failure
* Providing a system health dashboard

#### This will be coupled to the architecture

* Scraping metrics from each system component

#### This will be invoked by

* Developers and system administrators directly

### Upload archival

When files have been uploaded they need to be put in an accessible archive for use by the system.  This storage should be inexpensive and allow for users to potentially view / download the file.  S3 is a logical choice.

#### This will support

* Storage of uploaded files and associated metadata.
* Organization of uploaded files and associated metadata.

#### This will be coupled to the architecture

* This may not actually be a moving part so much as an S3 instance.

#### This will be invoked by

* [File upload API](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#file-upload-api)

### CPC Decoration

We rely on a third party to decorate uploaded files with CPC data; this cannot be done at the time of metadata extraction as it is a batch process.

#### This will support

* Provision of a list of uploaded content to the third party.
* Download, extraction, and application of CPC data to uploaded documents.

#### This will be coupled to the architecture

* Third party access to S3 data
* Reading from / writing to the Document Database

#### This will be invoked by

* The third party (ingesting a list of files).
* A recurring process (processing CPC results).

### Upload indexing (primary)

Searching and accessing stored files will require indexing.  Given the complexity of the query language for retrieving files (USPTO standard) it will be powered by an ElasticSearch instance.

This will be part of the upload pipeline.

#### This will support

* Indexing a given document in terms of its pre-processed metadata within ElasticSearch.
* Querying the index and providing a list of matching documents.

#### This will be coupled to the architecture

* It will read from / write to ElasticSearch.

#### This will be invoked by

* [Search interface](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#search-interface]

### Search interface (primary)

This interface will allow end users to search the Prior Art Archive index using the USPTO search syntax.

#### This will support

* Searching the index using USPTO syntax
* Filtering results
* Viewing specific documents

#### This will be coupled to the architecture

* Read from ElasticSearch
* Read from S3
* Read from Documents database (?)

#### This will be invoked by

* The end user directly

### USPTO query parsing

USPTO query formats are non-trivial.  The query parser will take a string and convert it into a structured format (e.g. an ElasticSearch query object).

#### This will support

* Parsing a query string and outputting an ElasticSearch query object.

#### This will be coupled to the architecture

* It will not be.  It is a standalone utility package

#### This will be invoked by

* [Search interface (primary)](https://github.com/prior-art-archive/overview/wiki/Baseline-Functional-Specifications#search-interface-primary)

### Upload indexing (third party)

Third party prior art indexes exist; we will integrate with them so that uploaded files in our system also appear in third party search results (e.g. Google patent search).

This is an upload pipeline component.

#### This will support

* Registering Prior Art Archive content in third party services.

#### This will be coupled to the architecture

* It will read from the document database

#### This will be invoked by

* Upload API