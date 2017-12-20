Golnag's standard logging library, `log` package, does not provide `Logger` interface. The absence of common interface and its minimal implementation lead some developers to a search for alternate logging library or for a better logging architecture. Many logging libraries are introduced, but none is yet considered as De-facto.

This project, instead of choosing one such logging library, has a `log.Logger` interface and its default implementation that simply wraps standard `log` library. A developer may use preferred logging library by wrapping one to satisfy `log.Logger` interface.

TODO: Add some details.