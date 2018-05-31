```
#provide an interface with the method Report(report string)
#this would allow users to implement it however they want. 
#They could implement it so span reports are written to http.Headers, loggers, etc.

spanFactory = money.NewSpanFactory(UserDefinedReporter())

var parentTraceCtx

#Case 1: First span in this system
rawMoneyTraceCtx = incomingRequest.Header.Get("X-Money-Trace")
parentTraceCtx = money.DecodeMoneyTraceContext(rawMoneyTraceCtx) #Use case 2
#Case 2: Child of an existing span
parentTraceCtx = existingSpan.ChildMoneyTraceContext()


span = spanFactory.NewSpan(parentTraceCtx)
end = span.Start()
anyProcessToMonitor()  #Use case 1
end(SpanResults)


# We want to make a remote call and pass money trace information in the outgoing request
# We identify what the parent span should be for such remote call and encode it 

#Use case 2
outgoingRequest.Header.Add("X-Money-Trace", money.EncodeContext(span.ChildMoneyTraceTxt()))

```
