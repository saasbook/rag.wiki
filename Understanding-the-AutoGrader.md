AutoGrader
==========

So I just reviewed the ruby-intro homework and wrote a walkthrough.  Now I want to look at how the autograder is grading it and check that everything is working okay on Azure ...

Currently we have the live graders using the 8_expose_feature_grader_exceptions branch, on which all the tests pass locally for me, and they also pass on the EC2 production grader.  They don't all pass on the Azure grader, but the Azure grader does seem to grade all the assignments correctly - at least the ones that I've tried ...

We don't seem to have a PR for that into master ... I have opened one to clearly expose the changes ...

Trying to head into the grader to look at how testing works so we can start understanding all this better.  The RSpec tests all involve using FakeWeb to stub the reach out via Xqueue to pull specs off a remote connection.  This refactoring to the XQueue gem was where we lost the ability to run the graders from the command line - something else it would be good to have back, but priorities, priorities ...

Running the specs leaves a lot of output - my logging statements - start by removing those? Actually my logging statements in this branch only affect the feature grader - looks like there is set up here to adjust logging levels - should be turned off for test by default I think (would be huge if the logs included line numbers ...)

We have a custom logger in lib/rag_logger.rb which builds on the basic ruby logger that will either write to logs, or print to STDOUT if not set.  Looks like there are some hacks to add line numbers:

https://www.google.co.jp/search?q=ruby+logger+log+line+numbers

Look into them later I guess ...

```
RagLogger.configure_logger(false, Logger::ERROR)
```

in the spec helper reduces the test logging, but does not adjust the level of logging in the separate process run by the grader ...

I can further reduce the level of logging by adding `  log_level: 3` to the spec/fixtures/x_queue_config.yml

However the rspec grader test appears to dump some stuff to stdout after calling the grade method, and ramping up the logging level does not allow me to see where it's coming from - I assume it's part of the other process ...

So it looks to me like the `lib/graders/rspec_grader/rspec_grader.rb` is outputting to STDOUT as part of running the RSpec core runner.  If I add any logging there I seem to break the test as maybe I interferes with the rspec output that is processed in order to determine the result of the grading activity ...

We're using RSpec::Core::Runner with a StringIO passed in as the output - I can remove that and the output goes to stdout and gets coloured correctly (and the test passes), but what's strange is us getting the black and white only output when we have the StringIO object being passed in ...

https://stackoverflow.com/questions/43553798/how-to-programmatically-run-rspec-test-and-capture-output

Looks to me like I'd have to dive into RSpec to get to the bottom of that issue ... and really this is a side show compared to trying to do what I really want to do which is just run the cuke for the ruby intro assignment and move on to checking the variations on Azure ...

Although this issue also affects all the cuke outputs ...

Action Plan:

1. [ ] merge  8_expose_feature_grader_exceptions into master ...

