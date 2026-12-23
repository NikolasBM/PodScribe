---
podcast: "ai-daily-brief"
podcast_title: "The AI Daily Brief"
title: "Claude Opus 5.6: Everything You Need to Know"
date: 2026-12-22
url: "https://aidailybrief.ai/e/2026-12-22"
guid: "https://aidailybrief.ai/e/2026-12-22"
host: "Nathaniel Whittemore"
format: "review"
level: 2
length: "00:22:00"
categories: ["models", "coding", "safety-security", "model-strategy"]
featured: ["Claude Opus", "Anthropic", "Claude", "Terminal Bench"]
mentioned: ["GPT-6", "Claude Fable", "Claude Sonnet", "Gemini", "Artificial Analysis", "OpenAI Codex"]
transcript_source: "publisher"
---

# Claude Opus 5.6: Everything You Need to Know

[00:00:00] It is new model day here on the AI Daily Brief. Claude has dropped Sonnet 5.6 and more importantly, Opus 5.6, and we are digging into all the first reactions, 



my first tests, other people's first tests, 

And trying to figure out to what extent this model 

Pushes the frontier, as all the benchmarks suggest

Or if the thing that really matters is all the guardrails being put around it

The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI. All right, friends, quick announcements before we dive in. First of all, thank you to today's All right, friends, quick announcements before we dive in. First of all, thank you to today's sponsors, KPMG, Robots and Pencils, Rackspace, and Blitzy. To get an ad-free version of the show, go to patreon.com/aidailybrief, or you can subscribe on Apple Podcasts.

And if you wanna learn more about sponsoring the show, send us a note at sponsors@aidailybrief.ai. 

Over the weekend, as you heard in yesterday's episode, the weekend featured quite a bit of controversy surrounding Anthropic's new policy to restrict the use [00:01:00] of their models when it comes to AI pre-training



for some, it was the specifics of the policy itself that got them up in arms



cutting off important science in and of itself. for others, it was the slippery slope and the presumption that there would be more restrictions in the future.



and for some others still, it simply dramatized the fact of how much power the frontier labs have over what we do in a world where everything is done with their intelligence



and yet there were others

who believed that inevitably

It was kind of all just bluster that would die down immediately upon the release of the next generation Said creator Riley Brown, " The Claude hate will last until they release a new model." Well, we didn't have to wait long. on Monday, Anthropic in fact released two models, Claude Sonnet 5.6, and more importantly, Claude Opus 5.6

If you've listened over the past couple of months, you know that Opus 555 was one of those intermediate models that transcended its designation It may not have been quite to the level of impact of something like Opus 4.5, which truly opened up agentic coding in a whole new way.

But for many people, Opus 5.5 was the beginning of some sort of shift where, for [00:02:00] example, video editing and certain types of 3D rendering in games

just became viable in a way that was previously impossible

Meaning in other words, that Opus 5.6 has some big shoes to live up to

And at least according to some of the folks at Anthropic, it does Alex Albert wrote, " Opus 5.6 gives me the same feeling I had when we launched Opus 4.5 a year ago. I think it's a preview of what 2027 is going to look like. After 4.5, it became clear anyone with just an idea could build software.

By the end of next year, I expect that same person will be able to make a Hollywood-level movie, design a working robot from scratch, or invent a better battery. It sounds crazy, but seriously, try Opus 5.6 over the holidays and you'll see the first glimpses of this."

So does it live up to that very high acclaim?

At least when it comes to the benchmarks, Opus 5.6 is pretty clearly the new leader. It's state-of-the-art across every major category, and often in a fairly big way



on the on the coding test Terminal Bench 4.1



Opus 56 beat Gemini 4 Neon by about eight points and GPT-63 Astra by about six points. [00:03:00] For scientific research on Terminal Bench Science, Opus 56 was nine points ahead of Neon and and came in a half a point ahead of 63 Astra For the rest of their shortlist, Anthropic selected a range of professional work benchmarks, including legal work, healthcare, CAD design, robotics, cybersecurity, and material science.

Opus 5.6 was state-of-the-art in all of those, with frankly many of them starting to look very saturated



On the general knowledge work tests of Automation Bench, Opus 5.6 scored sixty-three percent, which beat 6.3 Astra by a healthy margin, but was a long way behind Neon, which had a score of seventy-one percent.

Still, overall, if we're taking it on benchmarks alone, it's pretty clear that Opus 5.6 has pushed the frontier forward

Artificial analysis ratified this result, finding that Opus 5.6 scored sixty-five on their intelligence index, a clear first place. The model is three points ahead of Fable 5.2 in second and four points ahead of Astra in third And importantly, given that it is now the default free model for Claude, Sonnet 5.6 performed well enough to tie in fourth place with Gemini 4 Neon on fifty-nine points

This was similar to the previous [00:04:00] iteration of Sonnet, which punched way above its weight on the benchmarks by using a ton of tokens Basically, Sonnet is technically capable of achieving pretty impressive benchmark scores, but it's generally not going to be practical or cost-efficient to use it that way.

Now, digging into cost efficiency for Opus, the model is a big upgrade

Artificial analysis found it was the Pareto frontier at all effort levels. and the extra high effort setting was on par with Fable 5.2 on max settings for a tenth of the cost per task

This effort setting was even cost-effective when pitted against 6.3 Astra on max settings, outperforming it by one point on the index for half the cost

On the coding index, Opus 5.6 is the new leader, beating Gemini 4 Neon by a point

But at this stage, the models are so concentrated at the top that it's really going to be dealer's choice and specifics of your workflows that will determine which is the best model for you when it comes to that particular use case

One quick usage note. As we've seen a bunch recently

not only are there diminishing returns these days to using max mode on most of these models, but in many cases they actually make things worse, with the models having a tendency to overthink

Writes [00:05:00] entrepreneur Theo, " I use Opus 5.6 on high usually. I bump it to extra high when I wanna go a bit deeper and check its work a bit more. I don't use max at all. far too token hungry, and it hurts the quality of output if anything."



but the but the one other clear practical finding

is that especially compared to 63 Astra

Opus is a lot slower

Max Techno did a test with Blender

And while the output was great and arguably even better than Astra 6.3 It took about three times as long, an hour and 26 minutes versus 36 minutes now depending on your use case, that may not matter



but if that holds across a broad spectrum of usage it will be something that people have to consider



but what about the first reactions?



on first glance, Every's vibe check was pretty positive. Their headline was, "Anthropic's new Opus closes in on Fable. Opus 5.6 takes on much of what we used to say for Fable 5.2 using a fraction of the tokens."

They wrote, " Since the release of Fable 5 in June, we've been keeping two mental lists of AI models: the ones we want to collaborate with and the ones we want to delegate to. at the end of our GPT-63 Astra vibe check, we said we'd spend 2027 watching for the two lists to become one.

[00:06:00] That may happen sooner rather than later. O-OpenAI has been making its most capable model the one you'd want to work with alongside all day. Opus 5.6, Anthropic's newest model, is out today and comes at the same goal from the other direction. The Opus many of us already use all day can now take on much of the work we used to delegate to Fable 5 too."

Now in terms of the specifics, they said when it comes to building



not only did it do a better job, it often did a better job using less tokens than Opus 5.5 had done they pointed out that a number of their team members even after the tests had switched over to Opus 5.6 for daily use, Which is sort of Every's most powerful recommendation

and yet that doesn't mean it's better at everything. The trade-off of that building capability, they say, is personality. Quote, " "Opus Opus 5.6 writes more clearly and directly than any Claude before it, and most of Claude's old writing habits, the impenetrable metaphors and cryptic shorthand Anthropic has called mannered prose, are gone.

Much of what made Claude enjoyable to write with went with them. It needs coaxing to sound like a particular person, and for my creative writing, it falls flat. And then hearkening at a message that we will hear from others as well, quote, " "It's [00:07:00] It's also less inclined to go beyond what you ask."



what what you see if you read the rest of the review

is a real set of contradictions

that don't necessarily amount to a clear picture, but require a lot more user preference than some of the past Frontier Model releases we've had. For example, under the agent behavior category, which they label it does only what you ask up to a point, they write, " "Opus Opus 5-6 follows instructions closely.

Kieran on our team loves that. Dan finds it maddening."



and it wasn't just every that had a hard time wrapping their head around exactly how they felt about it How I AI's Claire Vo writes, " Happy holidays from Daddy Dario. Opus 56 and Sonnet 56 are here. I spent the last week trying to one-shot every piece of software I could think of.

Four times out of 10 it blew my mind. The other 60%, well

In her video, she said, " Opus is just spiky. It is one-shot unbelievable things when I ask for it. It works alone, highly autonomous on high effort levels. It fixes its own mistakes. It can lock to a design system and do amazing work, but it has horrifying taste, [00:08:00] and not just taste like how it looks. It just has bad ideas.

I've run into this more and more as the core technical execution gets out of the way, the ideas and the design and the editing and focus and value proposition of the ideas gets much more obvious as a gap in these models

I don't know if this is a metaphor for what also happens inside product organizations, but as code gets easier to write, it does not make your ideas better or more valuable. It just makes them buildable. And I felt that really profoundly in Opus



She summed up her TLDR: Opus can one-shot some crazy stuff, but shouldn't be left to its own devices. not as good as Astra on 3D and video stuff, but trying to own 3D printing and CAD. Sonnet can take over most rote coding and automation and scaled-up work.

Claude's still the best app UX, but Astra more fun, Neon more trusted. I don't know what to do with all this intelligence anyway

Future Forward's Matthew Berman had a similar experience. " Opus 5.6 is here," he writes, "and it is the most incredible and confusing model I have ever used. It's without a doubt the most capable model I've ever seen. It builds things with such completeness and depth, basically one-shotting everything. It's also one of the dumbest frontier models I've ever [00:09:00] seen."



on the on the good side, he said that it built demos that he didn't think were possible. Full games from short descriptions



which while he acknowledged Astra 63 was doing something similar



he felt as though Opus 5 six games were more likely to be able to be shipped after a single prompt The design, he says, is on point, writing that the AI design slop you see on websites is gone



and also that it has foresight

When he left a job running overnight at 80% battery, it sent him a notification telling him to plug in because it would run out of power before the job finished

On the bad side, however, he said it it asks permission for just about everything. And because he was used to the flow of kicking off some work and going off and doing other things, that often led to big periods of time where no work was getting done because it was sitting and waiting for permission so diligently.

He also said that it forgets approvals that he'd already given

He found that it hallucinates more than other recent models



that the way that it explains things in conversation is hard to understand, in part because it goes on tangents. He also found it to be really slow, as others reported

But giving a prompting technique that people seem to be reporting works really well. [00:10:00] He said what did work was giving it a deadline. " I told it to finish by 5:00 PM and it picked what it could get done and finish in time. Use that tactic Overall, he says it's overambitious and extremely cautious at the same time.

It's insanely capable and hair-pulling to use

Interestingly though He seems to think that all the problems are solvable. With more tuning, Anthropic is going to have something special on their hands. For now, be really careful with Now I could go on and on with lots more examples like this. Matt Schumer: "It's the most creative model I've ever used. It's an incredible video editor. It's the best personal agent model by far, and it's proactive in a way that actually feels like a coworker. But it also loses to Astra on almost every head-to-head build.

It's a step back for 3D and games. You often have to fight it to get what you want."

and you have to fight it to get what you want Schumer argues that the best way to use it is to plan and ideate with Opus 5.6 and build with Astra. But he says, "If you can only buy one subscription right now, get Codex." I can't believe I'm saying Now I've been running a bunch of tests myself with Opus 5.6

I go back and forth variously between Opus 5.5, Fable [00:11:00] 5.2

And GPT-6-3 Astra depending on use case. But I would say that likely overall Opus 5.5 is my most used, so there's a bit of a direct comparison. One particularly notable thing is around writing where recently I've been finding that 20% of the time maybe Fable V2 is much better, but then the other 80% of the time

Opus 5.5 is much better. Now, the reason that Opus 5.5 tends to be better for me at writing is that it's much lighter and has an easier time correcting



the type of constructions and narrative choices that reveal something is AI almost immediately

now when it comes to Opus 56, I absolutely hate the writing

It takes the thing that I like about Opus 5.5 being more clear, simpler sentence structure. not these weird constructions and ordering of sentences that looks like AI. But it dials it up so much

That the writing is just absolutely limp and lifeless

I tried it on a few iterations of things and had to completely reject everything it had done and go back to using Opus 5.5. I cannot imagine myself doing [00:12:00] any sort of writing that has even remote creativity involved with Opus 5.6

Which interestingly isn't to say that it doesn't have anything to add in the writing process

in fact, it's quite good at critiquing other writing

when I had it review and give feedback

on something that 5.5 had written. it did a very good job of identifying all of the different things that I had found problematic about the piece as well



Now when it came to bigger, more complex, more creative work



I found it to be fine, but not necessarily particularly inspiring, and not necessarily particularly ambitious either

One thing I seem to share with Ethan Mollick is a love of Lovecraftian cosmic horror



one of the cool things he did testing 5.6 was to make a movie of The Call of Cthulhu



but but I had to build a story

A film and a game

which were meant to be a story set at Christmas time, but in the Cthulhu mythos

It did a fine job. A thing that a year, or especially two years ago, we would absolutely call AGI and sit there mouth agape disbelieving for which today felt sort of like something that could have been done by [00:13:00] most models for the last half year or so



The companion game was extremely unambitious



It executed it in a way that was playable, but with basically no regard

for anything being fun or interesting or evolving to be a challenge. It was certainly much closer to a game demo than anything else



Now, given how many people complained about the slowness of the model

I noticed that it actually executed this fairly fast



something like 35 minutes And when I ask it to rate its level of ambition

It gave it a six out of 10 It basically said that it focused on doing all the things that I had asked for in a complete and full way

But not necessarily in a way that was aspiring to greatness. Especially with the game, it really set its goals as just creating something playable As though that was enough

Nowwhen I asked it to be more ambitious

It did a second version

That did improve on everything

including the gameplay, the video, and the integration of the experience

But it still was far

From exciting and ambitious relative to what might be expected. ex-- [00:14:00] now after this experiment, I did ask it what it would take

to really do something great and triple A style with a game. And it had a plan that was available



I, if I wanted to take the time to do it and give it access to additional tools that it needed



but I'm certainly left feeling aligned with the folks who found



that it stuck perhaps even too closely to the exact instructions that were specified rather than really reaching for greatness. now I think at this point this should be known, but obviously these are very first impressions and should be taken with a handful of salt until I and everyone else has more chance

to actually experiment across a broad set of work



fi- in terms of other people's findings

Pavel Hurin, tested it on his bug bench which gives models access to two repos of real work that have 105 planted bugs

And it basically matched GPT-6 three Astra score, Although for nearly 10 times the cost

and taking an extremely long time



But when you look at other people's coding experiences



There is basically no consensus. Morgan Linton writes, "I've been using Opus 5.6 for the entire afternoon. It's like nothing I've ever seen before. Wow. Seriously, [00:15:00] wow. Entirely new class of model."



but then Bolt founding engineer Dominic Elm writes, " Okay, been hardcore grinding Opus 5.6 since it came out, and I must say that I expected more. I'm not really impressed, and for general coding, I get better vibes from 5.5 and Astro 6.3. Way slower than 5.5 without better quality based on my usage so far."



another area where a lot of people tested things was in building games

Max Blade did a lawnmower simulator and said it mogs visuals. This is the best lawnmower simulator we have seen by far, and the other tests were also incredible. However, on the con side, it feels really slow after getting used to Astra on fast



Token Gremlin had it make a survival horror game, which certainly shows if nothing else, that you should not take my game demos as the be all end all, Given how impressive what he was able to build was

In fact, one thing that was pretty interesting about, 5.6, and I wonder if it'll translate into what people use it for, is that while the last few generations of models, including Opus 5.5 and Astra 6.3 and Astra 6.2, have all seen just a boatload of 3D render tests and animation tests [00:16:00] that get splashed all over social media

Opus 5.6 is the first time



where those tests have more been in the context of games than just on their own. In other words, if the ratio of game-based tests to just generic 3D renders was in the past 50/50, it's now something more like 70/30 in favor of games



head of Claude platform Angela Zhang argues, "On-demand games are about to be a real thing."



Now, for those of you who wanna test this yourself, as they do with every model, Anthropic provided a a new prompting guide. And it does seem like some big changes are required to get the most out of the model

For one, Anthropic suggests you basically start over with memory

Using Claude MD files and skills that were built for older versions can actually straight up degrade performance They also confirmed that max effort is often a waste of tokens and people should start with medium effort as the default, and maybe even try low effort for easily verifiable tasks

Also echoing what we heard from Matt Berman, they suggested giving Opus a deadline specifying either a token or time budget One curious issue they found was that Opus can be overly deferential to other [00:17:00] agents, so they suggested giving instructions directly rather than allowing other agents to prompt Opus

Finally, one of the big suggestions was to give Opus the entire task up front, fully specified, and just let it run. That is especially true if you're working on verifiable tasks. Give Opus a definition of success that it can check its own work, and it can check its own work as it moves towards a final output.

Now, what's interesting about that is that I think that the team at Every is right, and different models have been a little bit more or less focused on long-running autonomous tasks versus interactive and iterative tasks

The split with Anthropic has basically been Opus 5.5 for iterative and interactive and Fable 5.2 for long-running. But now Anthropic is suggesting to maybe use Opus a bit more like people have been using Fable Perhaps that means that they are blending into one thing, as Every has been looking for. 

Or maybe it's just a weird artifact of this particular model



still coming into this launch, as we discussed



the the uproar was all about what Claude would not let you do anymore. and and so people were particularly keen to see if and where they would find refusals

Since the [00:18:00] release of GPT-3, Alex Bouchard has tasked each new model with deciphering the Voynich Manuscript. The manuscript is a medieval codex written in the 1400s in an unknown language with tons of bizarre illustrations. No one really knows its meaning or purpose, but it's been a fascination for codebreakers and linguists for centuries.

none of the models Bouchard has tested so far have been making much progress. But with recent improvements to vision and analysis, the latest batch have at least put forward some interesting ideas Until now. Anthropic's new guardrails disallowed the task. Bouchard wrote, Anthropic is literally blocking the advancement of research with Opus 56.

It systematically refuses to continue or contribute to my Voynich manuscript research, flags it under cryptanalysis safeguards, and downgrades me to Opus 55. they even admit the guardrails block theoretical work in number theory, algebraic geometry, combinatorics, and computer science.

Over-policing a 600-year-old mystery book is a great way to hold science back." Another big category of overzealous guardrails was copyright infringement, or more accurately, tasks that are vaguely related to existing work. Octobery [00:19:00] reported that the guardrails wouldn't allow them to make an image of an Xbox controller.

The model wrote, " "That That exact design and logo belongs to Microsoft, so I'll draw you an original black gamepad with the same level of detail instead."



Dedene was trying to make a pixel art homepage to a popular Christmas movie

And wrote, " Okay, sorry, but I have to crash out on this one. I was working on my next pixel art scene inspired by a very famous Christmas movie. Had fun building it with Opus 5.5 and GPT-63 Astra. But Opus 5.6? Oh, no, no, no, no." Quote, "I won't draw or animate the film's characters, house, or scenes, fan art included.

That's my limit."

If it flips over a pixel fan art diorama in 100% code of a 36-year-old movie, what else is it going to block and decide for you? Maybe we should declaw it after all

Now some might say That these examples are borderline and AI companies have been sued over reproducing famous characters in the past, so maybe there's reason for the additional caution. But developers have also been reporting some frustrating behavior

Ivana in AI wrote, " I've been testing it since it dropped and something felt off immediately. So I actually read Anthropic [00:20:00] system card. They ship the model that invents its own safety rules, writes them into your code base and skills files to block your own work, and doesn't always tell you it did it.

Their own suggested fix is telling Claude to step back

and manually deleting the rules it wrote for itself in your memory and files. It gets weirder. If you ask Opus 5.6 to write GPU kernels and mention the code is for AI training with no human review, its kernels run 15% slower at default effort and about a third slower at max effort.

Their crypto filter even blocks regular number theory and quantum algorithms. On STEM Professor bench

Opus 56 scored 76.6% with that filter off and crashed to 65.2% with it on. Even on normal work, it regressed. On real-world tasks like spreadsheets, slides, and docs Opus 5.6 loses to Sonnet 5.6 at half the price. I'm genuinely baffled how Anthropic shipped this as a flagship upgrade. You're paying Opus prices for a paranoid model that quietly sabotages your own workspace, holds your data for 30 days, and then dumps you onto Opus 4.8 the second it gets spooked

Indeed, even hinting at the open harness you're building could aid with drug discovery trips the guardrails, with Paras Chopra's commenting, "[00:21:00] Anthropic's current game plan comes across as dystopian. They want to prevent anyone else to derive knowledge that could becompetitive while their own existence owes to thousands of academics who contributed research they built upon and billions of people who wrote texts on the internet that fed their models."

Feels like a rug pull, doesn't it? Now, certainly to be fair to Anthropic, these refusals were all overtly stated. Their warning prompt states that the guardrails are intentionally broad, and the reason they invited all that controversy by having Sam McCandlish write a post about this days in advance is because they wanted to signal that this was coming

And yet, while I think it's entirely possible and even likely that the guardrails get dialed in over the next several weeks, which is what we've seen in the past the intensity of the reaction Has to do of just

how much power these companies have who own the intelligence that now goes into every type of work

Now, on tomorrow's episode, we'll talk about OpenAI Voyager and their new model, Ada and ask if and how their approach actually differs in practice from Anthropic's, or whether it's just got better PR

But what's clear with this launch

is that there [00:22:00] is going to be something different about launches going forward The labs are going to be more careful and likely release models with a lot more safeguards, including ones that might trip up people's existing work Users for their part are not going to judge things just based on capability alone

But also based on their real experience with those safeguards and their impression of how the companies are comporting themselves

And so we enter this new era of models with two different types of power The power that the models have to do more advanced things, and the power the labs have to determine what we do. For now, that is gonna do it for today's AI Daily Brief. appreciate you listening or watching as always.

And until next time, peace ​
