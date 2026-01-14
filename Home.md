# Rewrite

## Features

### Core gameplay

-   **4 player mahjong game based on Tenhou/MajSoul rules**

### Player management:

-   accounts with persistent data
    -   Account customization
    -   Replays
        -   Track moves played in game
-   **guests (just play the game)**

### Matchmaking:

-   **Room based: play with friends**
-   Simple random matchmaking
-   Skill based matchmaking

### Networking:

-   Playable through **the web** or a dedicated client
-   Classic client server model

## Code architecture

-   Different components to the entire game
-   A centralized architecture is OK, we don\'t need to make it work for
    distributed systems

### Perspective of user

-   Be able to:
    -   Create/Join/Leave/Query games (room management)

### Game component

-   Encapsulates all logic of a single game
    -   Round state, tiles, etc.
    -   Some kind of API to communicate between different components
    -   Game goroutine state vs explicit state management
    -   Simple interface: Room hands over data through a method call

``` go
type Game interface {
  Init() []Event, error
  AcceptAction(Action, PlayerIdx) []Event, error
  HasGameEnded() bool
  GetSnapshot()
}
```

-   Spawnable instance of a game
-   Sends events to the Room object

1.  State Management

    -   On call:
        -   We can either be waiting for some response or waiting for
            discard call
            -   Store these in a data structure
        -   On round end, send: Round end action, round end data, round
            start data
    -   States:
        -   Waiting for discard
        -   Discard received, check naki.
            -   if no naki -\> next turn or draw
            -   if naki -\> send events

### Room component

-   Manages interaction between players and game
-   Run as its own goroutine
-   Receives messages, sends them to the game object
-   Handles player joining/leaving
-   Checks if the game ended, if it does, do cleanup

## Technology Stacks

### Language

1.  Go

    -   Strongest feature are Goroutines + Channels
    -   Lightweight threads that scale to millions
    -   Channels synchronize execution, enables thread-safe message
        passing between threads
    -   Easy to build networking primitives on top of
    -   The type system is primitive, hard to work with
    -   As a result, lots of boilerplate and type unsafety (in the
        compile time sense)

2.  C++

    -   Nice language with lots of magic. I think it would be fun but
        need to think/discuss more
    -   Memory unsafe

3.  Rust

    -   Nice language, lots of libraries
    -   Annoying to write sometimes

### Networking libraries

-   [Nano](https://github.com/lonng/nano?tab=readme-ov-file)
    -   Appears to be game oriented, looks simple enough to start off
-   [Centrifugo](https://github.com/centrifugal/centrifugo)
    -   Pub/Sub library

1.  Writing our own

    Most of the time we just want some structure for the websocket data.

    -   Define some structure that can be used
    -   [Subprotocol
        discovery](https://chatgpt.com/s/t_695a1da153888191bd629bbe83998700)
    -   STOMP server
        -   <https://stomp.github.io/stomp-specification-1.2.html>
        -   <https://chatgpt.com/share/695a1d50-f64c-8000-b6e4-a45f79d36d05>
        -   Works as a websocket subprotocol
        -   A pretty general architecture that could be useful
        -   Actions:
            -   Sub/unsub to events (game events)
                -   Sub to public game events
                -   Sub to private hand events
                -   Permission based, need to authorize to see player
                    hand e.g.
            -   Send data to endpoints as a queue (send game requests,
                responses)
                -   Responses can be known via subscription?
                -   Success can be inferred by the action occurring
        -   Better for scaling (can shard games)
            -   But not really important
        -   Easier to reconnect
        -   Problem: can this be efficient?
            -   We can just have a single connection and observer
                pattern for subscription.
            -   Each player gets their own queue, needs permission to
                send to queue.
    -   Writing your own
        -   It\'s not that bad
        -   Just document the messages well
        -   A flat message structure:
            -   ID that identifies the type of message
            -   Payload data
            -   See below

### Dedicated game engines

-   Godot
    -   Has server and

## Learning from previous failures

### Better message protocol

-   Maybe a better abstraction layer?
-   STOMP? JSON schema?
-   Simpler messaging
-   A **flat message** buffer is not as bad
    -   Previously: nested messages
    -   Made it somewhat more difficult to send a message
    -   A flat message protocol makes it easier to extend
    -   Each message should implement `GetID()`
        -   Returns the tag that is applied to the data structure
        -   Custom marshal function takes the ID and does marshalling
        -   Messages should be complete

### State as control flow

-   Maybe not the way to go

### Start small/Test things

-   Minimal client, testing only inputs/outputs
-   Interfaces should be used, they should be easily testable
-   Separated architecture

## Starting off

-   Should have a game that works locally
    -   No networking yet
    -   Make sure that the mahjong logic is working properly
    -   Use 2D GUI library to render/visualize
    -   Or Terminal UI
    -   Playable locally with bots
-   UI Libraries for easy testing
    -   [Go GTK bindings](https://github.com/gotk3/gotk3)
    -   [TUI library](https://github.com/charmbracelet/bubbletea)
-   Use Golang
