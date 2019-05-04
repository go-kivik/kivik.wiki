The `kivik` and `kivik/driver` packages are designed for using CouchDB-like databases from Go and implementing database drivers, respectively.

See the [design goals](https://github.com/flimzy/kivik/wiki/Design-goals).

# Drivers

Official drivers for Kivik include:

 - **CouchDB** [github.com/go-kivik/couchdb](https://godoc.org/github.com/go-kivik/couchdb)
 - **PouchDB** [github.com/go-kivik/pouchdb](https://godoc.org/github.com/go-kivik/pouchdb) (Requires [GopherJS](http://gopherjs.org))
 - **kivikmock** [github.com/go-kivik/kivikmock](https://godoc.org/github.com/go-kivik/kivikmock) Mock driver for unit testing.
 - **MemoryDB** [github.com/go-kivik/memorydb](https://godoc.org/github.com/go-kivik/memorydb) Memory-only storage, for testing. (Under development)

Other drivers under development.