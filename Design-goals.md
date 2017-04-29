Goals for Kivik. Heavily inspired by the [sql design goals](https://golang.org/src/database/sql/doc.txt)

- Provide a generic database API for a variety of CouchDB-like databases. There currently exist multiple drivers for CouchDB with different subsets of functionality, different compatibility issues (some only work with CouchDB 1.6) and a minimal PouchDB driver. They are very inconsistent in their feel, and often don't feel like Go.

- Work equally well with CouchDB 1.6, CouchDB 2.0, and any future versions, as well as PouchDB.

- Be as Go-idiomatic as possible.

- Be unambiguously open-source. Kivik is released under the Apache license, same as CouchDB and PouchDB.

- Separate out the basic implementation of a database driver (implementing the kivik/driver interfaces) vs the implementation of all the user-level types and convenience methods. It ought to be reasonably easy to create a new driver, for testing, mocking, implementing a new backend data storage system, or talking to other CouchDB-like databases.

Longer-term goals include:

- Provide a 'memory' backend, for testing CouchDB apps against, so that unit tests don't need a running CouchDB server.

- Provide a simple server (by way of the `kivik` command) for the ease of testing non-Go apps without installing a full-fledged CouchDB server.

- Provide a useful `kivik` command-line tool, to query CouchDB databases, perform tests, and aide in administration and deployment of CouchDB documents, including CouchApps.

- Make the various kivik components as modular as possible, to facilitate the building of custom CouchDB apps. For example, hooking into the `kivik/serve` package should make it simple to build a custom proxy to place in front of a CouchDB server to perform custom authentication or other functions.