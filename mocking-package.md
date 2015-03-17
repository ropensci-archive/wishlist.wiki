##Description

A lot of the most recent interesting R packages are R client libraries for interfacing with various datasources - thanks for httr, Hadley!

Most of the time you can just query the API as part of your unit tests...iff the API doesn't require authentication. But some APIs are shifting to be OAuth-only and that makes unit testing a pain, because storing your token and secret inside a package is a Really Bad Idea.

It would be good to have a mocking package one could use to test API functionality as part of testthat tests without running into authentication/security problems. Instead of actively pinging the API, you'd ping an artificial shim designed to spit back out a specific blob of JSON or XML.

The downside of this is that it doesn't offer any protection against the API structure changing - it's mostly useful for testing the internal data parsing/interpretation elements of any client library.

##Necessary features

1. Conveniently design various shims that respond to queries in a particular format by spitting out a known, httr-like blob of JSON or XML.
2. ??

##Endorsements and additional suggestions

1. [Oliver](https://github.com/Ironholds) wrote this and endorses all of it, but that includes the "the downside..."
2. [Scott](https://github.com/sckott) enorses

##Volunteers and work

- Scott Wilson (@scottcwilson) - Guys, I'd be happy to work on this but I'd need someone to help get me started. 
- the other Scott ([@sckott](https://github.com/sckott)) here: I've been working on [vcr](https://github.com/ropensci/vcr) - a port of the Ruby gem of the same name (still half Ruby, half R, i.e., not useable yet). The idea being that `vcr` can be the storage engine, while we build another library on top of that that the user actually interacts with. e.g., i think the ruby gem [webmock](https://github.com/bblimke/webmock) is a good candidate, - you can stub requests, matching on all request parameters/headers/etc., just url + query params, match URI's via regex, etc. 
