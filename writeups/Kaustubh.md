# Individual Writeup: Kaustubh Pasumarthi

## What changed from the spec, and why

The biggest change was who built what. The spec gave me the model tests and gave Elijah the controller, but in the end I wrote `WaitlistManager` and its 47 tests, and Elijah wrote `Recipient`. We swapped because I had already sketched the manager on Nov 10 and it was faster to keep going than to hand it off.

Validation also moved. The spec said `Recipient` would reject bad values in its constructor and setters and the view would do no checking of its own. What we actually built does the blood-type and organ checks in `WaitlistManager`. The view also asks `isRegistered`, `isKnownOrgan`, and `isValidBloodType` before submitting, so it can re-ask only the field that was wrong instead of throwing out the whole form. Smaller changes came from integration: `remove(Node)` became `remove(DLNode)`, `enqueue` now returns the node it creates, `dequeueRecipient` returns `null` on an empty line instead of throwing, and all the snake_case names became camelCase.

## What "separation of concerns" means to me now vs. Week 10

In Week 10 I thought it meant "each person owns a file." I wrote `WaitlistManager` against the spec's `Node` type before Andrew's deque existed. When I connected the two that night, nothing lined up: his class used `DLNode`, `enqueue` returned nothing, and removing the head or tail didn't update the ends. We had split up the files, but not the decisions about how the two classes would talk.

Now I think of it as "each class owns one kind of decision." The model decides the rules: who is compatible and who is next. The view decides how things look and what to ask the user. Neither one should have to change when the other one does.

## Where keeping the model and view apart paid off

Testing. My `WaitlistManagerTest` covers adding, removing, matching, the full ABO compatibility table, and order after removes and re-adds, and none of it touches a Scanner. Because the controller only takes ints and Strings, I could test it all before the view was finished. Prateek was building `OutputViewer` against `StubWaitlistManager` at the same time, so the four of us didn't block each other. When Elijah added wait-time for D4, the view only gained a menu option and a `formatDuration` method; all of the new state stayed in the model.

## What D4 revealed, and what I'd draw differently

The wait-time feature showed me a problem I had made myself. To get O(1) removal, I made the manager's lookup map store `WaitlistDeque.DLNode` directly. That works, but the manager now depends on how the queue is built inside. Our spec claimed that switching to a priority queue would change "neither the view nor its tests." That's true for the view, but the manager would need a rewrite. Our scope doc even listed a waitlist interface as an unknown, and we never designed it.

If I started over, I would draw a `Waitlist` interface (`enqueue`, `dequeue`, `remove(handle)`, `positionOf`) and have the manager depend on that instead of `DLNode`. I'd also add a `WaitlistController` interface that both the real manager and the stub implement, and I'd pass in a `Clock` from the start instead of adding one in D4.

## Where MVC felt like overhead, and how I handled it

Every new controller method had to be added in more than one place. When I added `dequeueRecipient` on Nov 11 (commit `aff589a`), I had to update `WaitlistManager`, its test, `OutputViewer`, `OutputViewerTest`, and `StubWaitlistManager` all at once. The stub extends the real class instead of sharing an interface with it, so it falls behind every time the controller grows. The list of organs is also copied into three classes. We handled this by doing the update in one commit so nothing drifted, and by writing the list of duplicates into our README so the next change fixes it properly.

The other cost showed up on Nov 18, when the model started requiring an Rh factor (`+`/`-`). The view didn't need any change, which is MVC working. But my `testMatchOrganNoRhAndCaseInsensitive` test still expects `"ab"` with no Rh to be accepted, so it is now out of date and needs updating for the final build.

## How my approach to GenAI changed across Projects

My approach to GenAI changed slightly. At first, I used it only to review my work after I had perfected it to make sure there were no small errors. This changed in the second project where I started to use it as collaborative tool and create tests I didn't think off. In this project, I used it to keep track of git commits and ensuring all the parts of the MVC work with eachother, which was incredibly helpful because it could find errors much faster than I could. 

Overall, my use of GenAI changed into a way that helps me learn and keep track of things that are hard to track by hand. I still believe that GenAI is a good collaborative tool, but not a tool that can run by iteself as it can lead to vulnerabilities without human touch.