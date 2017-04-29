# Introduction

The `kivik` package provides a generic interface around CouchDB or CouchDB-like databases. See the [official documentation](https://godoc.org/github.com/flimzy/kivik) for details.

This page provides example usage patterns.

# Database driver

The `kivik` package must be used in conjunction with a driver. See [the complete list of drivers](https://github.com/flimzy/kivik/wiki/Kivik-database-drivers).

The documentation below assumes a driver has been imported.

# Working with JSON

CouchDB stores JSON, so Kivik translates Go data structures to and from JSON as necessary.  The conversion between Go data types and JSON, and vice versa, is handled automatically by according to the rules and behavior described in the documentation for the [`encoding/json`](https://golang.org/pkg/encoding/json) package.

One would be well-advised to become familiar with using [`json` struct field tags](https://golang.org/pkg/encoding/json/#Marshal) when working with JSON documents.

# Connecting to a database

`New` is used to create a database handle:

```go
client, err := kivik.New(driver, dataSourceName
```

Where `driver` specifies a database driver, and `dataSourceName` specifies database-specific connection information, such as a URL.

Note that open may or may not verify the existence of the database, permissions, etc. Depending on the driver, such checks may be deferred until a request is made.

# Storing a single document

Storing a document is done with `Put` or `Create` which correspond to [`PUT /{db}/{doc}`](http://docs.couchdb.org/en/2.0.0/api/database/common.html#put--db), [`POST /{db}`](http://docs.couchdb.org/en/2.0.0/api/database/common.html#post--db) respectively.  In most cases, you should use `Put`:

```go
type Animal struct {
    ID       string `json:"_id"`
    Rev      string `json:"_rev,omitempty"`
    Feet     int    `json:"feet"`
    Greeting string `json:"greeting"`
}

cow := Animal{ID: "cow", Feet: 4, Greeting: "moo"}
rev, err := db.Put(context.TODO(), "cow", cow)
if err != nil {
    panic(err)
}
cow.Rev = rev
```

# Updating a document

Updating a document is the same as storing one, except that the `_rev` parameter must match that stored on the server.

```go
cow.Rev = rev // Must be set
cow.Greeting = "Moo!"
newRev, err := db.Put(context.TODO(), "cow", cow)
if err != nil {
    panic(err)
}
cow.Rev = newRev
```

# Deleting a document

As with updating a document, deletion depends on the proper `_rev` parameter.

```go
newRev, err := db.Delete(context.TODO(), "cow", "2-9c65296036141e575d32ba9c034dd3ee")
if err != nil {
    panic(err)
}
fmt.Printf("The tombstone document has revision %s\n", newRev)
```

# Fetching a document

```go
row, err := db.Get(context.TODO(), "cow")
if err != nil {
    panic(err)
}
var cow Animal
if err = row.Scan(&cow); err != nil {
    panic(err)
}
fmt.Printf("The cow says '%s'\n", cow.Greeting)
```