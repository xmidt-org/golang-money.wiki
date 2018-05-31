**Money trace context from incoming HTTP requests**
```
tc = decodeMoneyTraceContext(string) #the string would come from the incoming request http.Headers
```

**Money r**

**Main Span**

This blocks shows, in pseudocode, the lifecycle of a span that represents the first span in a system.

**Child Spans**

This block shows, in pseudocode, the lifecycle of a span that's a child of an existing one.

```
#provide an interface with the method Report(report string)
#this would allow users to implement it however they want. 
#They could implement it so span reports are written to http.Headers, loggers, etc.
reporter = UserDefinedReporter() 

spanFactory = money.NewSpanFactory(reporter)

span = spanFactory.NewSpan(parentSpan.ChildMoneyTraceContext())

end = span.Start()

processToMonitor()

end(SpanResults)

span.MoneyTraceContext()
```

**Obtain money trace context from incoming header**

