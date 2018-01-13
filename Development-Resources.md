## General Concepts

* [Actors](https://en.wikipedia.org/wiki/Actor_model) are used extensively throughout the application, even though they are not employed to the extend they are used in Erlang (e.g. with actor networks, monitoring processes etc.)
* [Reader/Writer/State Monads](http://tomasp.net/blog/2014/update-monads/) are relevant to some of the ideas behind the [RaftMonad](https://github.com/dis-co/disco/blob/master/src/Disco/Disco/Raft/Types.fs#L695) at the heart of Raft subsystem 
* [QuickCheck](https://en.wikipedia.org/wiki/QuickCheck) (and its [FSharp cousin FsCheck](https://github.com/fscheck/FsCheck)) is one of the main ways testing is approached in DiSCo, especially with respect to serialization code

## FSharp

* [FSharp For Fun And Profit](https://fsharpforfunandprofit.com/) is a great site for learning about the language and idiomatic coding in F#. In particular, the following series are useful to get started:
  * [Thinking Functionally](https://fsharpforfunandprofit.com/series/thinking-functionally.html) 
  * [Railway Oriented Programming](https://fsharpforfunandprofit.com/rop/)
  * [Concurrency](https://fsharpforfunandprofit.com/posts/concurrency-intro/)
  * [Actors in FSharp](https://fsharpforfunandprofit.com/posts/concurrency-actor-model/)
  * [Asynchronous Programming](https://fsharpforfunandprofit.com/posts/concurrency-async-and-parallel/)
* The FSharp [WikiBook](https://en.wikibooks.org/wiki/F_Sharp_Programming) also has some useful information

## Fable & Elmish

* [Fable Elmish](https://fable-elmish.github.io/elmish/) is the framework the DiSCo front end is written in 

## Serialization

* [Flatbuffers](google.github.io/flatbuffers/) are the binary serialization format used for communication between browser, service and clients
* [Yaml](http://yaml.org/) is used for persisting data to disk in a human-friendly format

## Raft

* [Raft](https://raft.github.io/) is the consensus algorithm at the heart of DiSCo. 

## Disruptor

* [LMAX Disruptor](https://lmax-exchange.github.io/disruptor/) describes the approach taken to the central event processing pipeline inside of DiSCo. 
* [Disruptor .NET](https://github.com/disruptor-net/Disruptor-net) is the port of the Java library used in DiSCo

 