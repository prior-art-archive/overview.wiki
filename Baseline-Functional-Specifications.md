Over the past year the MIT and Cisco team has been working together to maintain v1 of Prior Art Archive while also working to develop a v2 that improves the functionality and architecture.  That process has had some challenges but more importantly has resulted in a wealth of lessons learned.

This document is an attempt to translate those challenges and lessons into a new "baseline" architecture which is intended to:

1. Minimize ongoing server costs.
2. Support the two primary user types (uploader and searcher) either directly, or via modular components developed outside of our core team.
3. Ensure maintainability by thoroughly documenting each system component and ensuring that logs / debug trails are accessible to current and future developers.

## Functional Components

This section outlines a series of functional components which would be part of a complete product offering.  This document does not make an attempt to prioritize these components but rather to lay out a vision for the complete system in a way that would support iterative development by pursuing each component individually.

### Identity / Account API

A back end service responsible for authentication, likely using some variant of OAuth.

#### This will support

* Account registration
* Account authentication (logging in)

#### This will be used by

* File upload API
* Web upload interface
* Upload status / review interface
* Search interface (primary)

### File upload API

A back end service responsible for receiving and processing individual file uploads.  This service would be primarily responsible for coordinating the upload process, centralizing error handling, and ensuring that each step in the pipeline is followed correctly.

#### This will support

* Upload a single file (via API)
* Look up status for a past upload
* Invoke pipeline components for the upload (e.g. de-duplication, metadata extraction, archival, indexing)

#### This will coupled to the core architecture

* It will read and write from / to the document database.
* It will read and write from / to s3.

#### This will be invoked by

* Bulk upload mechanism
* Web upload interface

### File de-duplication

This is an upload pipeline component that takes a document identifier and indicates if it is a duplicate in the system.

#### This will support

* Determining all other instances of a specified document.

#### This will coupled to the core architecture

* It will read from the document database.
* It will read from s3.

#### This will be invoked by

* File upload API

### Metadata extraction

This is an upload pipeline component that takes a document identifier and extracts core metadata

#### This will support

* Extracting any metadata needed by other components of the system (e.g. indexing)

#### This will be coupled to the upload architecture

* It will read from the upload database.
* It will access s3.

#### This will be invoked by

* File upload API

### Bulk upload (e.g. SFTP)
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Web upload interface
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Upload status / review interface
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Centralized logging
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Centralized monitoring / alerts
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Upload archival
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Upload indexing (primary)
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Search interface (primary)
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### USPTO query parsing
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Upload indexing (third party)
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by

### Search interface (third party)
#### This will support
#### This will be coupled to the upload architecture
#### This will be invoked by
