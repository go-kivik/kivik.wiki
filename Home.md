Welcome to the Kivik wiki, a collection of documentation about the Kivik CouchDB tool set.

# Overview

This section provides an overview of concepts relevant to the general use of Kivik.  For specific coding examples, consult the [Usage Examples](https://github.com/flimzy/kivik/wiki/Usage-Examples).

## Working with JSON

CouchDB stores JSON, so Kivik translates Go data structures to and from JSON as necessary.  The conversion between Go data types and JSON, and vice versa, is handled automatically by according to the rules and behavior described in the documentation for the [`encoding/json`](https://golang.org/pkg/encoding/json) package.

One would be well-advised to become familiar with using [`json` struct field tags](https://golang.org/pkg/encoding/json/#Marshal) when working with JSON documents.

## Using contexts

Most Kivik methods take `context.Context` as their first argument. This allows the cancellation of blocking operations in the case that the result is no longer needed. A typical use case for a web application would be to cancel a Kivik request if the remote HTTP client has disconnected, rendering the results of the query irrelevant.

```go
func myHandler(w http.ResponseWriter, r *http.Request) {
    ctx : r.Context() // Fetch the context from the request. It will be canceled
                      // if the HTTP client disconnects before it receives a
                      // response.
    row, err := db.Get(r.Context(), "cow")
    if err != nil {
        if ctx.Err() != nil {
            // Context was canceled, nothing to do
            return
        }
        w.WriteHeader(http.StatusInternalServerError)
        return
    }
    var cow Animal
    if err = row.Scan(&cow); err != nil {
        w.WriteHeader(http.StatusInternalServerError)
        return
    }
    w.WriteHeader(http.StatusOK)
    return
}
```

To learn more about Contexts, be sure to read the context package [documentation](https://golang.org/pkg/context/) and see see the [Go blog](https://blog.golang.org/context) for example code for a server that uses Contexts.

If in doubt, you can pass `context.TODO()` as the context variable. Think of the `TODO` context as a place-holder for cases when it is unclear which Context to use, or when surrounding functions have not yet been extended to support
a Context parameter.

For example:

```go
client, err := kivik.New(context.TODO(), "couch", "http://localhost:5984/")
```

## Error handling

Kivik returns errors which conform to the `statusCoder` interface. This interface is not exported by the package, but is part of the stable public API.

```go
type statusCoder interface {
    StatusCode() int
}
```

This allows access to Kivik-generated errors which embed the HTTP status code returned by the server (or in some cases, where an HTTP request wasn't actually made, the equivalent meaning).  Access to this status code is possible via the `StatusCode()` method:

```go
row, err := db.Get(context.TODO(), "my_doc_id")
switch kivik.StatusCode(err) {
case kivik.StatusNotFound:
    return
case kivik.StatusUnauthorized:
    panic("Authentication required")
case kivik.StatusForbidden:
    panic("You are not authorized")
default:
    return err
}
```

Driver authors are expected to return errors that conform to the `statusCoder` interface. Any error that does not conform to this interface will be assumed to represent a `kivik.StatusInternalServerError` status code.