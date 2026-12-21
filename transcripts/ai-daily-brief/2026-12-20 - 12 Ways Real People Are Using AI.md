---
podcast: "ai-daily-brief"
podcast_title: "The AI Daily Brief"
title: "12 Ways Real People Are Using AI"
date: 2026-12-20
url: "https://aidailybrief.ai/e/2026-12-20"
guid: "https://aidailybrief.ai/e/2026-12-20"
host: "Nathaniel Whittemore"
format: "commentary"
level: 1
length: "00:24:00"
categories: ["agents", "coding", "work"]
featured: ["Claude Code", "Claude"]
mentioned: ["OpenAI Codex", "Claude Opus", "Claude Fable"]
transcript_source: "publisher"
---

# 12 Ways Real People Are Using AI

[00:00:00] 

All of this powerful AI capability, but what are people actually doing with it? And even more than that, where are they running into trouble and how are they solving it? Today we are looking at 12 case studies from the AIDB community. It's the case studies of Christmas



The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI. All All right, friends, quick announcements before we dive in. First of all, thank you to today's sponsors, KPMG, Robots and Pencils, Emma, and Blitzy. To get an ad-free version of the show, go to patreon.com/aidailybrief, or you can subscribe on Apple Podcasts.

And if you wanna learn more about sponsoring the show, send us a note at sponsors@aidailybrief.ai. 

Brief

One of the things that has struck me for some time as a real challenge for all of us who are trying to How to get the most out of AI, especially on an organizational level is how much we're all speed running the same mistakes in [00:01:00] parallel without really being able to learn from each other's experience

This is a little bit better if you're an individual Go hang out in certain corners of AI social media for a while, and you will find people who are sharing their workflows, sharing their best practices, sharing the things that they're learning as they try new models. But nothing really comparable exists on an organizational level And on top of that

Because organizational use cases so often include proprietary data

or just generally protected information There are even more barriers to actually learning from other people's mistakes, meaning ultimately that we all have to make the same mistakes over and over again

which is, if you think about it, just wildly inefficient Now, the case studies that get published tend not to be all that much help

By the time a case study has been approved by legal and PR It's probably so far in the rear viewthat the models and methods and techniques that were used in the context of that AI case study might genuinely not even be relevant anymore

thing, the lucky thing is that in all of you guys, we have a community of practitioners here. People who are at the forefront Of the all-important art [00:02:00] of bumbling around, figuring things out, making mistakes

Until we stumble upon some things that really help

And so I present the 12 case studies of Christmas

all of these come directly from members of the community

and tell some story or provide some inspiration, which I hope ends up being useful

Now a couple things of note. First of all, a lot more than 12 of you submitted case studies, and I'm sorry that I didn't have more of achance to include everyone's

It has been awesome seeing all of the things you guys are working on. And I'm considering whether there are ways to makethis sort of content more generally available Second, there is obviously a huge variety of types of organizations and size of organizations and industries. And so it is very possible, in fact likely, that many if not most of these case studies won't necessarily seem directly applicable to you.

What I'm hoping is that there are lessons underneath in some of the patterns that get revealed and the ways that people work through challenges that are useful even if in a very different context

So let's dive First, we're First, we're gonna talk through the 12 case studies

And then we'll get into some of the patterns that cut across. [00:03:00] Now, the first comes from the Ellsworth Community School, a rural K through 12 public school in northern Michigan

In this story, the superintendent of the school district, who is tech-savvy but not a coder, built the district's student behavior app

It started with a list of what was wrong with the commercially available products and what a better system should do

Along the way, the superintendent learned GitHub, Supabase, Resend, as well as staging and production environments. basically all the stuff that you're forced to learn when you're deploying your first app

And importantly, it actually worked. Teachers use it to log classroom behavior incidents and send office referrals, and the student support team sees the data

The app, which they called Lancer Behavioral Support, after being tested with real teachers, was rolled out at the beginning of the school year, replacing a commercial product the district had used for the previous five years

In the first month, 100% of secondary teachers used it, compared to roughly 50% on the old system. Teachers logged about 100 classroom incidents and 15 office referrals, which then the student support team could use to plan interventions

completely dissimilar to any sort of commercial product they could have had. They were [00:04:00] able to ship a version two based on teacher feedback within just a few weeks

not only was there no development team involved, the app actually runs on the free tiers of all those services that I had just mentioned

Which is not to say that there were no challenges

As is so often the case in the land of custom-built software, the issue is less the code and more the systems that it has to interact with. Specifically, the district IT department had some hurdles for it to climb. There were permissions, email delivery, access issues, all of which had to be overcome to go from a prototype to in production

Said the superintendent, " AI has dramatically lowered the technical barriers to creating software, but the institutional and organizational barriers still exist."

And some of the pieces of their advice that I think are applicable beyond this one sort of setting Is to begin with the problem, not the desire to build some app, to involve the users who will actually ultimately use that product early on, and to bring in the people who might have issues with it, in this case IT, right from the beginning.

Make them co-stakeholders rather than people who are racing to catch up and [00:05:00] worried about consequences later.

Our next case study comes from a cybersecurity company

large hen- on the large end

With somewhere between 1,000 and 5,000 staff

engine-- the builder was a principal infrastructure engineer at the company, and the problem that they were dealing with was visibility. what runs where across several AWS organizations, what it affects and what it costs. Over the summer and fall, the engineer built More than 50 different tools

With 

Kuro and Claude Code, mostly using Sonnet and Opus models. The tools answer business questions about the environment, find issues, and spot good and bad patterns

The tools found unused resources worth more than a hundred thousand dollars a year in AWS spend, which were then removed. Time to patch went down, tag compliance went up, and end of support deadlines no longer turn into last-minute rushes

Before each of those would've been a Jira ticket waiting a quarter or more for a team to pick up

The big issues were two-part Arguing over whether the problems were worth the time and picking which tools and platform to use

What changed it was once stakeholders, in this case VPs Started bringing questions and getting answers in minutes or [00:06:00] hours

the engineer's advice in this case

perhaps a little bit different than what we just heard before, was to just try it. To talk about a problem and start building And to recognize that simple tools and simple fixes can stack up into bigger ones

Ultimately, this was an example of someone taking initiative

To solve problems that extended beyond their part of the business to other areas as well

well Our next our next case study is that of SMART, a transit agency's terminal dispatch office

a terminal dispatch manager at SMART, a transit agency, built a Claude skill that manages the run pick, where bus drivers choose their work for the next shift window, automatically loading the result into the scheduling system

each pick runs on Opus 5.5, but afterwards, Fable 5.2 reviews the skill and improves it for the next one. Claude also checks that the right codes are on thedriver's daily and weekly payroll

The dispatch manager said that AI has taken half the work off their plate and made it much more accurate

Which is not to say that there were no challenges

After 

the login got locked by an errant Grok bot, reports had to be done by hand until it got reset

The dispatch [00:07:00] manager's advice was, "Don't think you need some advanced AI integration to begin using AI. Find a use case and build from there."

I w- The thing that I wanted to highlight from this one was the idea of using different models for different purposes. Each pick runs on Opus 5.5, but then there's a review layer that comes from the more powerful and more expensive Fable 5.2 that updates the skill and improves it for the next run that can be picked up by Opus 5.5 again.

lot... But there are a ton of gains and benefits to be had right now simply from knowing how to stack and put different models next to each other for different purposes

One theme for each of the three case studies that you just heard about

was the idea that in this new world, regardless of technical skills, the person who does the job can build the tool. Our next Our next theme is a small company doing big company work And we're starting with Sacred Dwelling Builders, a renovation company in Catskill, New York

73-year-old Carl Thompson owns the residential renovation company with a crew of four or five carpenters and several jobs running at once

Thompson uses Claude as his chief of staff. It's [00:08:00] connected to email and calendar, QuickBooks, the Resio project tool, crew time entries, and a Claude recorder that is worn on site

QuickBooks and Resio have their own AI agents that Claude can interact with, and Thompson talks to Claude by voice from the office, the truck, or the job site

To To give an example of a single morning, in about an hour, it built the weekly payroll from approved hours and caught two overlapping time entries. It turned a recorded site walk into a priced estimate

And given the roof coating Thompson wanted, it checked the maker's site, saw the price was for a different version, and repriced it. Finally, it reviewed a recording of a hard conversation with a carpenter, listed the follow-ups owed, and drafted emails to a plumber and a software rep, which Thompson then edited and sent

Thompson said that overall, they're now saving 20 to 40 hours a week on scoping timelines and estimates

The goal, says Thompson, is to run the company on about two hours a day within a couple of years, so the crew can carry on the work, and in Thompson's words, " My wife and I can travel."

about, what I like about this one

Said Carl, " The AI doesn't replace anyone. It carries the details I used to carry in [00:09:00] my head."



Next up, a case study from Buschuk Labs about software for a family-owned acrylic fabrication business

Bushchuk Labs builds the software for a small family-owned acrylic fabrication business and its online brands, and it does so without a software team. With Claude Code and Codex as a second coder and reviewer, they built one platform for five storefronts and an operations desk

desk reads every brand's inbox, drafts replies for a person to approve, tracks each project, and matches payments in Xero Agents run weekly ad audits and daily security scans, and the owner checks one light that turns red only when a person is needed

Even now as they spend more on AI than they ever have, it still only represents about a third, what the business paid for the software it dropped

Sales starts from a drafted reply, the office no longer types orders into separate systems, and production gets orders and drawings in a single place

they, one early challenge they found was when 31 jobs were marked reviewed and ready to merge

When the review had run on an empty change and passed by default. Nothing bad shipped, but now a review only [00:10:00] counts on real committed work and an empty review fails

this I think is a great reminder that when you switch

from existing software to more bespoke custom-built software, there are a lot of these edge cases and scenarios that you don't even consider that you unfortunately will likely only find out about when the mistake happens. They also found 32 AI-drafted customer pages that had to be redone

Unsurprisingly discovering that AI is still fairly bad at writing. now only the strongest model writes customer copy and a person has to approve it

They also found that running a dozen agents from a cloud-synced folder slowed the machine to a crawl until they moved the work out

Based on some of those experiences, their advice was to build the checking before doing the building

building Next Next up, a case study from famous Aspect

A one-person game studio

A game maker with 24 years in the industry is building Scrazzle. It's a daily word puzzle that mixes Wordle with Scrabble. The goal was a polished game, easy for older relatives to play, built and released without having to write code or draw the designs A lot of the work [00:11:00] went up front before AI ever got its hands on it. There was a spec of more than 120 pages, configuration data, storyboards in every asset with Figma for the layouts

But with that But with that in hand, Codex built the whole game as a React app in about 15 minutes on a $20 plan with no custom skills or extra tools

private, a private build recently went out around Thanksgiving dinner. older relatives, teens, and adults were all tasked with playing it with no guidance. that gave the builder the information they needed

about which layouts and art assets needed to change, which ultimately meant rewriting nearly the whole spec and redoing the whole storyboard

And the goal is soon to release the game

Said the game maker, " It's a mental game, not a capabilities game," and suggested that at this point, vision and the skill of describing it in detail is more of the bottleneck. also for those concerned about token spend

The right sort of prep work can solve that in advance

Now, one of my goals With asking you all for your case studies is that I think that it does not help us when we only get the varnished published post hoc Look at how great everything is sort of view.

In fact, I think that the single most important thing that case studies can do for us right now is to help people avoid making the same mistakes that others have already made the more that we're making our own new mistakes and then sharing those forward as well, the faster we're all going to adapt

of a, an example of a challenge which I think is very common across a lot of AI work and which needed to be overcome

comes from Sebastian in Morocco, a real estate team that sells between 50 and 100 homes a year

The team's biggest problem was dropped follow-ups

And up until AI, they didn't really have a developer or a builder who could build them something to help

With the help of AI coding agents, they built a system on top of their CRM that recorded [00:16:00] calls, worked out who was on the call and what was learned, and suggested the next step as a card. The leader would agree or disagree with each card.

An agreed-upon card becomes a task in the CRM

They had a comprehensive set of tools, including things like Plaud for in-person recording, Claude Code, Codex for review, and more

Now the pipeline worked



and the operations side found that it saved real time but, and this is the challenge that I think is extremely common, their early versions were extremely overbuilt Four or five agents passing work to each other and hundreds of numbered rules

And downstream, all sorts of things went wrong. The cards started to go to an email the leader stopped reading, leaving zero cards answered in a week. Jobs failed quietly while still showing success, and a backup failed silently for weeks

And so the next iteration was designed for concision. They cut it back to a single loop with cards on the phone and an alert for every failure

The team leader said, " AI makes it really easy to create a lot of activity that feels like progress without changing anything in the business."

And I think the lesson to start really narrowly and build from there is one that is extra important to remember Now [00:17:00] that AI can barf so much that it makes us feel like we've done a lot

When really it's just a bunch of junk that's not helping anything

Next up, Next up, we have an example from Educare

Educare sells continuing education to school mental health professionals. It's run by two co-founders who both have full-time jobs. The goal for this year was to see how much of the business they could build and run with AI and no staff. They used AI for courses, compliance reviews, software, marketing, analytics, and operations, and built their own agents in a shared knowledge system

They now have provider approvals, a growing course catalog, custom web tools and automated marketing But critically, the capabilities grew faster than revenue AI didn't solve the most quintessential problems like finding customers, building a brand, or achieving product market fit

And what's more, They had that same experience of overbuilding hours spent fixing and rebuilding systems that were meant to save time, integrations that were breaking, agents that were losing context, and models that were disagreeing with each other Now for these guys in a regulated industry

They were dealing with the fact that small AI mistakes can have compliance consequences

Their advice is to [00:18:00] start with a business problem rather than an AI capability To build simple workflows before autonomous agents and to count the time spent maintaining them

The co-founder said, " Perhaps my biggest mistake was confusing building the infrastructure to run a business with actually growing the business." I think these guys are absolutely awesome for sharing this because this is such a common story, especially with young entrepreneurial dynamic small businesses

So much is hard that it can be very easy

to work on the things where you can feel like you're making the biggest progress

Even if that progress is just in stuff that is while important, ultimately incidental to success and doesn't solve for the core questions



now the Now the last challenge is another very different and fascinating one

That gets at the challenges of operating with AI in the current public environment

For the second year in a row, a solo developer is making an indie horror game for Steam using AI. AI handled the code and the video and 3D model pipelines with tools including Codex, Suno, Tripo, Rodin, CDance, and the Unity command line

last year they described it [00:19:00] as working around the limits of the models, whereas this year felt like keeping up with a runaway train

Everything worked better than ever, they said, And last year's game holds a nine out of 10 rating on Steam. So why is this year's game on hold?

In short Players have grown so hostile to games made with AI that the developer doesn't wanna release it yet to see if that sort of animosity cools off at all

Now, this particular developer is working in the realm of games. But I think that there are other areas where you can see this sort of antipathy potentially impacting your product as well. If you've got a content product that's produced in part with AI, you better believe there's gonna be comments

dragging you and hating that content

without really even engaging with it simply because it was made even in part by artificial intelligence

this, I certainly hope that this changes and that more people start to recognize that this solo game dev being able to build something cool that people really loved is a great example of why AI is beneficial.

It is allowing more creation in the world And a game that otherwise could have never existed

alas, this is one of those there's no way out but through kind of things, and everyone is to some [00:20:00] extent going through some version of this



of example, our last set of case studies share in common

The pattern of someone building something valuable and getting some personal utility out of it, but ultimately being blocked in how applicable it was because of some external constraints

with the first of these examples comes from a surgeon at a large publicly traded hospital

The neurosurgeon recently joined an understaffed hospital owned by a large hospital company They used Claude Code and Codex to take over a medical assistant's work, like emails, phone calls, and reminders. That grew into a personal HIPAA-compliant practice system. it handles patient handouts, discharge instructions, follow-up scheduling, checkup calls, and surgical video review

Newer models can now even build patient-specific 3D models for planning surgery in hard-to-reach areas of the head, and the surgeon spends more time talking with patients and less on documentation

The surgeon reports that colleagues are frequently in awe when they see it, but under a regional and then national corporate umbrella, changing anything, even something like IT policy, is a non-starter. that means nothing has been adopted beyond the [00:21:00] one surgeon

a, now obviously it's great that that value is at least getting to them and their patients

But it's also a great reminder of just how much the barriers to AI adoption are going to be institutional inertia rather than any capabilities of the system



Our next case study comes from a company that works on fall detection for assisted senior living

The company's clinical team holds more than one hundred meetings a week with communities, and clinicians were building the data decks by hand. The data contains patient health information, meaning it could not go into outside AI deck tools. So a manager built an internal deck app with Claude Code and Opus

It allows for chatting over the fall data There's an agent that helps build each deck, and deck builds actually get scheduled in advance

It saves more than 100 hours a week, and communities say the data is now something they can act on much more easily

One deck, for example, showed a heat map of the hours when a residence falls clustered

Allowing the family to hire extra help for those hours, and the resident hasn't fallen since

And yet, even though it's now having such a positive impact, it was nearly derailed by legal and compliance

They pointed out that [00:22:00] getting approval for anything that touches PHI is a huge hurdle and suggested, as we've heard earlier

getting those bodies involved earlier because it's gonna take a while

The challenge in our last case study comes from regulatory policy

A math teacher at an adulteducation school in Sweden

used Cursor, Claude Code, and Codex to build an app called Copasta, which is a text expander for common phrases and comments The whole company using it instead of paying two hundred and fifty dollars per person per year for something off the shelf. The teacher also built three browser plugins to add features to the school's web platform

Where the vendor would have taken years. Two of those are now working and in testing with colleagues

The teacher's big challenge was that GDPR rules in Europe meant that they couldn't ship updates through the Chrome Web Store, meaning that those updates had to go out as an encrypted zip file from a public GitHub repo

the teacher's advice was basically that when it came time to scale something that was working for one in places where there are strict compliance requirements, hand it to IT to secure and maintain

Summing up, there are a set of pretty clear patterns a lot of the motivation for [00:23:00] this work was being able to cancel software. sometimes that was a value because of cost, but a lot of times it was just because they could customize features that wouldn't have been priorities for the particular vendor

This also showed another pattern of the person who does the job and who recognizes those particular needs being the one who builds the tool

however, from there, things get more rather than less complicated. Many of these case studies show a common challenge in building too much and the difficulties in maintaining what you built

And in many cases, when the software was ready to scale from that individual to others, there were unexpected challenges of compliance or approvals that slowed everything down

hearing, hopefully after hearing some of these case studies, you have more ideas for both what you could be doing with AI, but also how you can overcome some of those common challenges For now, that is gonna do it for today's AI Daily Brief. I so appreciate everyone who contributed these case studies. And like I said, apologies to those that I couldn't fit in this show

Keep up the good work

And until next time, peace 

​ 

[00:24:00]
