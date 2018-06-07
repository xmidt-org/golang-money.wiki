Consider central types within the `github.com/Comcast/golang-money/money.v1` package:

```
type Span struct {
    /* whatever money trace requires for a span */
}

// Result models the result fields of a span.  The zero value of this struct
// indicates a successful span execution.
type Result struct {
    // Code is an abstract value which is up to the span code to supply.
    // It is not necessary to enforce that this is an HTTP status code.
    // The translation into an HTTP status code should take place elsewhere.
    Code int

    // Err is just the error reported by the span
    Err error
    /* whatever else money trace needs for a result */
}

// Spanner is the core interface for this package.  It acts as the factory for spans
// for all downstream code.
type Spanner interface {
    Start(context.Context, Span) func(Result)
}

// Span implements the Spanner interface to keep the same semantics
// for all spans, regardless of whether they are parent or child spans.
func (s Span) Start(context.context, Span) func(Result) {
    // start a child span
}
```

Now consider types within the `github.com/Comcast/golang-money/money.v1/moneyhttp` package:

```
type SpanDecoder func(money.Spanner, *http.Request) Span

type Result

// HTTPSpanner implements money.Spanner
type HTTPSpanner struct {
    sd SpanDecoder

    /* other stuff */
}

// New creates an HTTPSpanner based on options.
// See https://dave.cheney.net/2014/10/17/functional-options-for-friendly-apis
type New(options) *HTTPSpanner {
}

// Use produces an Alice-style decorator
func Use(spanner money.Spanner) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        if spanner == nil {
            // This makes things DI friendly, since the runtime environment may have been
            // been configured explicitly not to use money trace.
            return next
        }

        return func(response http.ResponseWriter, request *http.Request) {
            // use the spanner to create a span, then inject the span into the context
            // span implements spanner, so downstream code stays encapsulated from any
            // semantics other than spanner.Start
        }
    }
}

```

The above meets the (2) basic use cases:

(1) Using spans within http.Handler code

```
func MyHandler(_ http.ResponseWriter, request *http.Request) {
    // obtain the span from request.Context() if necessary
}
```

(2) Using spans in code that is unaware of HTTP semantics

```
func MyFunction(ctx context.Context) {
    child := spannerFromCtx.Start(...)
}
```
