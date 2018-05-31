**Child Spans**

This block shows, in pseudocode, the the lifecycle of a span that is a child of an existing one.

```
#provide an interface with the method Report(report string)
#this would allow user to implement it however they want. 
#They could implement it so span reports are written to http.Headers, loggers, etc.
reporter = UserDefinedReporter() 

spanFactory = money.NewSpanFactory(reporter)

span = NewSpan(parentSpan.ChildMoneyTraceContext())

end = span.Start()

# the process we want to monitor would be run here

end(SpanResults)

span.MoneyTraceContext()
```

**Main Span**

This blocks shows, in pseudocode, the lifecycle of a span that represents the first span in a system.
