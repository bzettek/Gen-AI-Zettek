# Rabbit Ears: Implementation and Ethics Write-Up

**Author:** Brandon Zettek

## Product Judgment

I chose this problem because I have seen it firsthand. My grandpa is 90, and TV is a big part of his day, but his setup has cable, several streaming apps, logins, and a remote with more buttons than he will ever use. When something goes wrong, he does not try to fix it. He calls someone, or he just stops watching. Once I started looking into it, I found the same pattern in senior living, where staff are spending time fixing TVs instead of providing care. This told me two important things. The pain is real, and someone other than the user is already paying for it.

I chose AI for the job of understanding the request because that is the exact point where older users fail. They know what they want to watch, but they cannot always name it, find the app, or get through the menus. A request like "the movie where the ship sinks with Leonardo DiCaprio" is easy to say and hard for a normal search box to handle. That is where AI earns its spot in the product. It takes a description and turns it into the right title on the right service.

My priority was getting the central flow right before making anything technically real. I focused on one journey: she speaks, it understands, and the TV plays. Everything else, like the staff dashboard and the cloud-hosted services, stayed in the concept materials. My understanding changed once people started testing it. I went in thinking the hard part was finding the movie. Peer testing showed me the hard part is what happens when the AI is unsure or wrong, because that is the moment an older user is most likely to lose trust and give up.

## Building with AI

I built this prototype with a lot of help from Claude. It wrote most of the code, built the concept video and one-pager, ran browser tests. Because of that, I was able to go from an idea to a working prototype in a short amount of time. This meant I could spend my time on the product decisions and the evidence instead of the code. I am a coder at heart, and I know that is a trap for me. It would be easy to keep building features that nobody asked for, so having AI handle the code actually kept me focused on the user.

AI also created problems. The biggest one was a bug in the code it wrote. In the follow-up question, the word "one" was read as "number one," so when someone said "the shark one," Titanic played. The tests Claude ran did not catch it because they used phrasings it already expected. A classmate found it by answering the question the way a real person would. Claude's code also showed a 0.95 confidence score on a wrong answer so the product looked sure of itself when it was not. I say this because it taught me something I will carry forward. AI-written code tends to pass the tests AI writes for it, and real users are still the best test.

My own judgment mattered most in the product decisions There were several times I changed or rejected what Claude suggested:

- **The remote.** Claude's first concept video had the resident pressing a big button on a simple remote. I changed it to an always-on microphone, because any remote, even a simple one, brings back the exact problem I am trying to remove.
- **How navigation works.** Claude framed AI agents clicking through app screens as the key technology. I pushed back and asked why we would not just use deep links, since they are much faster. We changed the design to use deep links first, with agent navigation only as a backup.
- **The live API.** When I brought up adding a live AI model, I decided not to do it right away. I wanted to make sure the flow and the way residents would use it were right before adding a real model, so I kept the AI simulated and moved the live model to the next phase.

## Risks and Trade-Offs

**Risk 1: Overreliance and loss of control.** The people most affected are residents, especially those with memory or hearing issues. If Rabbit Ears confidently plays the wrong thing, a resident may not know how to get out of it, may think they asked the wrong way, or may give up and wait for staff. This is automation bias, where people trust an automated system even when it is wrong (Parasuraman and Manzey, 2010). My first version made this worse. It showed a high confidence score on a wrong answer and told the resident staff had been notified when nothing was sent. For someone who is already unsure of themselves, a false promise of help is worse than an honest "I don't know."

**Risk 2: Privacy of an always-on microphone.** The real product depends on a microphone that is always listening in a resident's room. That room is where they sleep, take phone calls, talk with family, and sometimes talk with nurses about their health. The people affected are residents, their visitors, and staff. If audio were stored or sent to a third-party AI service, private conversations could be exposed, and residents with cognitive decline may not understand or remember that the microphone is there. There is a real trade-off here. The always-on microphone is what makes the product easy, and every privacy protection I add, like a wake word or a mute button, puts a step back in.

**Risk 3: Accessibility and fairness of voice.** Speech recognition tends to work worse for older voices, soft or slurred speech, and accents. This means the people who need Rabbit Ears the most could be the ones it understands the least. A product built to include people could end up leaving out the residents who struggle the most.

## Safeguards and Limits

The safeguard I built and tested goes after the first risk. Weak matches now ask "Did you mean ?" before anything plays. Every result has a large "Not that one?" button that also works by voice, and using it stops playback and offers the other close matches. I removed the confidence number, and the simulated staff alerts now say "Demo only: no real alert was sent." This is a human-in-the-loop design, where the AI suggests and the person makes the final call.

The evidence I have shows the safeguard works inside the prototype. In the risk test, "Put on the beach movie" asked "Did you mean Jaws?" and played nothing until it was confirmed. In a second run, "Not that one" stopped the wrong movie, offered the other options, and "number 2" played Jaws. The before-and-after comparison shows the old version played the wrong movie with 0.95 confidence, an d the new version plays the right one.

What is still unresolved is significant, and I need to be honest about it. The safeguards are rules I wrote not a live model, so I do not know how often a real model would be confidently wrong. I also do not know if residents will notice the button or remember the phrase, because I have not tested with real residents yet. The privacy risk is not addressed in the prototype at all. Tap-to-talk avoids it for now, but the real product will need a wake word, an indicator light, a physical mute, and a rule that audio is only processed after the wake word and never stored. The accessibility risk is also untested, since I have only used my own voice and typed input.

## Entrepreneurial Learning

The biggest lesson I learned is that the value of an AI product is decided at the edges, not in the main case. Finding Titanic from a good description was the easy part. The real work was what happens when the request is unclear, when the show is not available, and when the AI is wrong. Those moments decide whether a user trusts the product enough to keep using it. I was raised as an athlete, and it is the same in sports. Anyone can make the easy play in practice. Games are won or lost on how you handle the plays that break down.

This connects to Wizard-of-Oz prototyping, where you fake the intelligence to test the experience before you build it. Keeping the AI simulated let me learn that people answer in descriptions and need a way to back out, without spending time on API work. It also connects to the Lean Startup idea of the leap of faith assumption (Ries, 2011). My prototype tested whether the experience makes sense, but my real leap of faith, that facilities will pay and residents will keep using voice after the novelty wears off, is still untested. A working prototype is not proof of value. I need to be honest about which question each test actually answers, and I need to remember that my goal is not to prove my leap of faith right, it is to learn as fast as possible whether it can be right.

For my ESTEEM capstone, which looks at whether Gold Crown Foundation should replace LiveBarn with its own streaming platform, the same lesson applies. A build-it-ourselves decision depends onn the edge cases, like reliability, support, and what happens when something fails, more than on whether the main feature works. For a future venture, I would start the same way I ended here. I would simulate the AI first, get it in front of real users early, and design the moments of uncertainty as carefully as the moments of success.

## References

- Parasuraman, R., and Manzey, D. H. (2010). Complacency and bias in human use of automation: An attentional integration. *Human Factors*, 52(3), 381–410.
- Ries, E. (2011). *The Lean Startup*. Crown Business.
- U.S. Census Bureau (2020). Demographic Turning Points for the United States.
- AARP and National Alliance for Caregiving (2025). Caregiving in the U.S.
- Pew Research Center (2025). Streaming and cable use among U.S. adults.
