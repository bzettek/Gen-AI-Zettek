# Rabbit Ears: Final Product Requirements Document

**Author:** Brandon Zettek
**Prototype:** https://bzettek.github.io/Gen-AI-Zettek/
**Repository:** https://github.com/bzettek/Gen-AI-Zettek

## 1. Problem and Primary User

**Primary user:** Residents of asssisted living and nursing homes, and older adults at home with in-home care, who want to watch TV on their own but struggle with modern TV interfaces. The buyer is the facility or home care agency, because staff absorb the cost of the problem.

**The need:** Today, a TV setup means cable plus several streaming apps, each with its own login, menus, search, and input to switch to. Declining vision, dexterity, and memory make this hard. Many older users cannot remember an exact title or which app it is on. This means they stop watching, watch whatever is already on, or wait for staff or family to fix it. My grandpa is 90 and deals with this every day, and he is where this idea came from.

**Context:** TV fills a large part of a resident's day. By 2034, Americans 65 and older are projected to outnumber children for the first time (U.S. Census Bureau), and 63 million Americans are now family caregivers (AARP, 2025). Among adults 65 and older, 64% still pay for cable and 53% use Netflix (Pew Research Center, 2025), so seniors are using both systems. That is exactly where switching becomes the problem.

**Intended benefit:** The resident says what they want in normal words, and it plays. They do not need to know the title, the app, or how to use a menu. This gives them back independence in something they do every day, and it gives staff time back for care.

## 2. Central User Journey

| Step | What the user does | How Rabbit Ears responds | Result |
| --- | --- | --- | --- |
| 1 | Taps the mic (stand-in for an always-on mic) and speaks, or types the request | Shows "Listening" and turns speech into text | Her words appear on screen |
| 2 | Says something like "Put on the movie where the ship sinks with Leonardo DiCaprio" | Works out the intent, the title, and where it lives (streaming or cable) | The "Under the hood" panel shows each step |
| 3 | Nothing | Opens the title on the right service, or switches to cable | Titanic shows as playing on Prime Video |
| 3a | If the request is unclear ("that boat movie") | Asks "Which one did you mean?" with up to three choices | She answers in her own words ("the shark one") and Jaws plays |
| 3b | If the match is weak ("the beach movie") | Asks "Did you mean Jaws?" before playing anything | She says yes or no |
| 4 | If the result is wrong, she says or taps "Not that one" | Stops and offers the other close matches | She stays in control |

## 3. Features and Status

| Feature | Status | Notes |
| --- | --- | --- |
| Speech-to-text | Functional | Chrome's built-in speech recognition |
| Typed requests and sample prompts | Functional | Backup for browsers without voice |
| Understanding the request | Simulated | Keyword scoring over a sample catalog of 11 titles and channels |
| Follow-up question for unclear requests | Functional (rules) | Description words beat numbers ("the shark one" picks Jaws) |
| "Did you mean ___?" for weak matches | Functional (rules) | Nothing plays until she confirms |
| "Not that one" undo | Functional | Works by voice, by typing, or with the on-screen button |
| Recognizing shows not on her services | Partial | Works for a hand-made list of 9 shows, such as Bonanza |
| Scene jump | Simulated | Timestamps are written into the catalog |
| Resume last show | Simulated | One sample watch history entry |
| Playback, deep links, cable switching | Simulated | The TV screen is a mockup; times like 0.7 s are targets |
| Staff alert after repeated misses | Simulated | The screen says no real alert is sent |
| Live AI model | Planned | Restricted to the room's catalog through a small server |
| Always-on mic with wake word | Planned | Tap-to-talk stands in for it |
| Cloud-hosted, signed-in services | Planned | Every service stays logged in so switching takes 1 to 2 seconds |
| Staff dashboard | Planned | Shown only in the concept video |

## 4. AI Role

- **Task:** Turn a vague, spoken request into the exact thing to play.
- **Inputs:** The transcribed request the room's catalog (titles on each signed-in service, local cable channels, and a scene index), and the context (what is playing now and which choices are on screen).
- **Outputs:** A structured result: the intent (play, live TV, scene, resume, or reject), the title, where it lives, the start time, and whether to ask a question first.
- **Place in the flow:** Between "she speaks" and "the TV plays." Every request goes through it.
- **Intended value:** She can describe something the way she would to a grandchild and still get the right result.
- **User controlss:** If the AI is unsure, it asks instead of guessing. If it is wrong "Not that one" stops it and offers the alternatives.

**Why AI instead of rules, search, or templates:** Rules and search work when the user knows the title and says it the way the system expects. My users usually do not. "The ship movie with DiCaprio," "the shark one," and "right after Sonny gets killed" are descriptions, not search terms. My own prototype shows the limit of rules. Keyword scoring only works for words I wrote into the catalog, and any reasonable request outside that list fails. A language model can map open-ended descriptions to a title and tell when a show exists but is not on the resident's services.

## 5. Implementation Overview

```
 Resident speaks or types
          |
          v
 Browser speech recognition (functional)
          |
          v
 resolve() in app.js  <---  catalog.js (sample titles, channels, scenes, keywords)
   (simulated AI: keyword scoring + rules for follow-up, confirm, and undo)
          |
          v
 Structured result (shown as JSON in "Under the hood")
          |
          v
 TV screen mockup: playing, live cable, follow-up question, or "not on your services"
```

- **Interface:** A single web page (index.html, style.css) with a TV screen, an ask bar with a mic button, sample prompts, and an "Under the hood" panel.
- **Data:** catalog.js holds 11 sample titles and channels with keywords, scene timestamps, one watch history entry, and 9 well-known shows that are not on the room's services. All of it is sample data.
- **Services:** None. No API, database, or account is connected. The page is static and hosted on GitHub Pages.
- **How the simulation works:** resolve()` scores the request against each item's keywords. Close scores trigger a follow-up question, a single weak score triggers a confirmation, and scene words trigger a scene lookup. The "Under the hood" steps are prewritten for each result type.
- **Manual steps:** I wrote the catalog, keywords, and scene timestamps by hand.

## 6. Evidence and Decisions

Full details: [test table](README.md#testing-the-revised-prototype), [peer feedback response](README.md#peer-feedback-and-how-i-used-it), and [before-and-after comparison](README.md#testing-the-revised-prototype).

1. **People answer in descriptions, not numbers.** A peer answered "Which one did you mean?" with "the shark one," and the first version played Titanic because it read "one" as "number one." I changed the logic so description words win, because that is how people actually talk. The same input now plays Jaws, and "the pirate one" plays Pirates of the Caribbean.
2. **A confident wrong answer is worse than asking a question.** The first version showed 0.95 confidence on a wrong result and said staff were notified when nothing was sent. I removed the confidence number, added "Did you mean ___?" for weak matches, added "Not that one" to every result, and labeled simulated alerts as demos. The risk test showed she can back out of a wrong result in one step.
3. **Failing helpfully matters as much as succeeding.** A peer warned that normal requests outside the small catalog would hurt trust. I could not make the catalog large without a real model, so I focused on making the failure helpful. "Put on Bonanza" now names the show, says it is not on her services, and suggests alternatives.

**What the evidence supports:** The flow is understandable, the follow-up and undo behaviors work, and the example outputs are useful for the intended user.
**What remains uncertain:** Because the AI is simulated, these tests say nothing about how accurate a real model would be. I also have not tested the prototype with actual residents, so I do not know whether they will notice the "Not that one" button or keep using voice after the novelty wears off.

## 7. Limitations and Next Priorities

**Supported uses:** The sample prompts in the prototype, along with requests that use words in the catalog (titles, actors, and plot words for the 11 sample items), follow-up answers, yes or no, and "not that one."

**Known constraints:**
- Understanding is keyword matching, so requests outside the catalog mostly fail.
- Playback is a mockup, and no real servicedeep link, or cable box is controlled.
- Voice works only in Chrome, and tap-to-talk stands in for the always-on mic.
- Streaming services may not allow cloud-hosted, signed-in playback. This is an open business and legal question.

**Most valuable next step:** I would connect a live language model through a small server, limited to choosing from the room's catalog, and test it by voice with real older adults. I say this because that one step tests both my biggest technical gap (understanding requests I did not plan for) and my biggest assumption (that residents will actually use voice to watch TV).
