For common usage, authentication should be as simple as including the authentication credentials in the connection DSN.  For example:

    client, err := kivik.New("couch", "http://admin:abc123@localhost:5984/")

This will connect to `localhost` on port 5984, using the username `admin` and the password `abc123`. When connecting to CouchDB (as in the above example), this will use [cookie auth](https://docs.couchdb.org/en/stable/api/server/authn.html?highlight=cookie%20auth#cookie-authentication).

Depending on which driver you use, there may be other ways to authenticate, as well. As of this writing, the CouchDB driver is the only official driver with additional authentication mechanisms. For official, up-to-date documentation on all available authentication options, please read [the package documentation](https://godoc.org/github.com/go-kivik/couchdb).

# HTTP Basic Auth

CouchDB also supports [HTTP Basic Auth](https://docs.couchdb.org/en/stable/api/server/authn.html?highlight=cookie%20auth#basic-authentication), which may be useful to avoid session timeouts.  To use this authentication mode, omit the credentials from the DSN during connection, and call the `Authenticate()` method later.  For example:

    client, err := kivik.New("couch", "http://localhost:5984")
    if err != nil {
        panic(err)
    }
    err := client.Authenticate(couchdb.BasicAuth("admin", "abc123"))

This will include the standard HTTP Basic Auth header on every client request.

# Raw Cookie Auth (Kivik 2.0 only)

In some more advanced configurations, such as when building a CouchDB proxy or middleware layer, you may have a CouchDB cookie value that you've received from another HTTP request, or [calculated on your own](https://stackoverflow.com/a/32292822/13860). You can use this value to authenticate, too.

    client, err := kivik.New("couch", "http://localhost:5984")
    if err != nil {
        panic(err)
    }
    err := client.Authenticate(couchdb.SetCookie(&http.Cookie{
        Name:  kivik.SessionCookieName,
        Value: cookieValue,
    }))

# Custom Transport

The CouchDB driver allows setting of a custom HTTP transport, as well, which can be used for arbitrary manipulation of HTTP requests sent to the CouchDB server, and the response received. This mechanism is not strictly limited to authentication methods. It can also be used to control HTTP proxies, TLS configuration, compression, or just about anything.

    client, err := kivik.New("couch", "http://localhost:5984")
    if err != nil {
        panic(err)
    }
    err := client.Authenticate(couchdb.SetTransport(&http.Transport{
        // Custom configuration
    }))
