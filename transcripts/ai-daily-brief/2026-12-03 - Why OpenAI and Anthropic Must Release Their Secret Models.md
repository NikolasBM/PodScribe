---
podcast: "ai-daily-brief"
podcast_title: "The AI Daily Brief"
title: "Why OpenAI and Anthropic Must Release Their Secret Models"
date: 2026-12-03
url: "https://aidailybrief.ai/e/2026-12-03"
guid: "https://aidailybrief.ai/e/2026-12-03"
host: "Nathaniel Whittemore"
format: "news-analysis"
level: 1
length: "00:34:00"
categories: ["safety-security", "agents", "policy", "open-weights"]
featured: ["OpenAI", "recursive self-improvement", "Anthropic", "Gemini", "Claude", "ChatGPT"]
mentioned: ["Cursor", "Vercel AI Gateway", "GPT-6", "Grok Build", "distillation", "Meta Muse", "OpenRouter"]
transcript_source: "publisher"
---

# Why OpenAI and Anthropic Must Release Their Secret Models

[00:00:00] 

AI labs should not be allowed to use their most powerful intelligences to create the next generation of models if they believe those models are too powerful to be released to the public This is the simple idea at the core of a new policy proposal that is getting a ton of attention and actually bringing together some very different thinking folks from across the AI philosophical Today we're discussing the specifics And why I think it could be a powerful foundation to build from as we move into the next phase of AI policy

The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI. All right, friends, quick announcements before we dive in All right, friends, quick announcements before we dive in first of all, thank you to today's sponsors, KPMG, Emma, Gartner, and Blitzy. To get an ad-free version of the show, go to patreon.com/aidailybrief, or you can subscribe on Apple Podcasts.

And if you wanna learn more about sponsoring the show, send us a note at sponsors@aidailybrief.ai. 

Welcome

Welcome back to the AI Daily Brief headlines [00:01:00] edition, all the daily AI news you need in around five minutes. And quick, somebody check on hell, because I'm pretty sure that it has frozen over

If you've been paying attention at all, you know that Sam Altman and Elon Musk do not have the best relationship. They have been fighting constant legal battles with one another, and as recently as July

Their animosity was spilling out over into the Twitter sphere, with Altman accusing Elon of overselling the promise of orbital data centers

And Elon suggesting that Sam Altman should be locked up for stealing a charity



one of the real world consequences of that was that in August when the Cursor deal closed, OpenAI gave notice that they planned to cut off access to their models citing past breaches of contract from SpaceX regarding distillation.



Cursor never got access to Astra models And And yet, as of yesterday, Wednesday, December 2nd, OpenAI and SpaceX have announced that OpenAI models will be available In Grok Build, the new version of the product formerly known as Cursor

[00:02:00] On Wednesday, the Groq Build team wrote, " OpenAI models will now be available in Groq Build, including the entire GPT-6 family of models, including Astra and Sol 6.2. We are committed to supporting a variety of third-party models so you can choose what to use."



some some were annoyed on how this subscription worked compared to how Cursor subscriptions used to work. Previously, subscriptions included usage credits for models from the major providers. now users need to bring their own tokens or buy additional usage through GroqBuild, with bundle usage only including SpaceX models



but I think that's pretty much a screaming into the void style complaint

as it was more or less inevitable. for the And for the vast majority of people

It was the, if not detente that this represented

The supremacy of business considerations winning out over personal issues

Developer Ryan Orhan writes, " " Of all the things I expected to happen before the end of 2026, Elon and Sam doing business together again was not one of them."

One thing that should be clear, though, is that this does not represent the end of personal agent competition between these two companies. In fact, the agent wars are doing nothing [00:03:00] but heating up as OpenAI rolls dots out to a ton of new customers. OpenAI announced that their personal agent is now available to all subscribers on the plus tier and Previous to this, users needed to pay up for the hundred dollar a month pro tier to get access. But $20 is now the price of admission to try out OpenAI's personal agent

Anyone who's seen the new ChatGPT UI can also see



how Dot is becoming more central to the way that they're designing things. In addition, Dot is now available across Europe, meaning Europeans can finally use a personal agent without a VPN



one advantage that this gives OpenAI is that even though Meta has built something of a personal agent lead with Muse, Muse still isn't available in Europe And there are a large segment of AI users who are still OpenAI only

Broadly speaking, I think the perception of Dots is that it has improved quite a bit as a product



Simon Smith had a long list of things that his dots

We're much better at than the last time you tested it

And Peter Goste from Arena AI wrote, "The way I think about it is that it is a perfect ChatGPT killer. I don't think I've opened the old school ChatGPT once after I got Dots."

One [00:04:00] more bit of OpenAI news. reports from the information suggest that they are looking to acquire an agent marketplace. OpenAI has reportedly held acquisition talks with Cowboy Labs, who operate a marketplace for buying and selling user-built agents.

The marketplace operates kind of like an agentic TaskRabbit. Users hire agents to complete certain tasks, which are then carried out in an isolated sandbox dedicated to that user, which ensures data remains private. This This setup also means that agent builders can offer their product without revealing their code and custom prompts

We'll have to wait and see how this plays out. The agent marketplace pitch was pretty hot in twenty twenty-five



But improvements to AI models and just the general trajectory of the user experience has made building custom agents a little redundant With most tasks now being able to be performed by simply giving a general agent the right data and letting it figure out how to do things.

So are they actually buying an agent marketplace? Are they just buying a team? Do they have some new type of user experience in mind? For now, only time will tell



one one trend that is trending right now is the rise of data sovereignty and privacy [00:05:00] considerations among enterprise AI buyers. Along those lines, AWS will allow customers to host their own instances of OpenAI and Anthropic models for the first time. Alongside the announcement of their own leading open source model on Tuesday, Amazon announced a new service that will install and operate proprietary models on private servers for the first time.

Called AWS AI Factories, the service allows enterprise customers to purchase a hardware package consisting of NVIDIA GPUs or Amazon's Trainium chips. AWS engineers will install hardware in a customer provided data center and provide ongoing service.

This means large companies will be able to run their own private instance of OpenAI or Anthropic models with neither Amazon nor the AI labs having access to data and prompts

Combined with their open source model, Ergo, Amazon's strategy is starting to get pretty clear. If enterprises elect to use proprietary models and desire more privacy, they have a head start on managing those instances. If open source models win the market, they have the currently leading model and a range of different infrastructure offerings.

Either way, it all comes back to enterprises having more rather than less control of [00:06:00] their AI



And what's interesting is that the more the infrastructure makes that available, the more it looks not just like a bet, but like an attempt to create a self-fulfilling prophecy

Over in startup land, to the extent that you can call it that, former Google chief scientist Jeff Dean has raised one point two billion dollars to launch his new AI startup. Dean joined Google as employee number thirty in nineteen ninety-nine, becoming a fixture at the company across multiple tech cycles.

In August, he announced his departure to found Discovery Loop, a startup that would use AI to automate the experimentation that leads to scientific and engineering breakthroughs. announcing the massive seed round, Dean wrote, " We raised this capital to assemble what we believe is a truly extraordinary team and to rapidly pursue our mission of building systems that enable researchers and engineers to solve more complex problems with significant real-world impact."

Work is already well underway with Dean adding

Discovery Loop now has more than five thousand automated improvement loops with agents working to improve many different aspects of our models, infrastructure, and subproblems for future directions. We've started sharing some early results with a small group of companies that have expressed excitement about what we're building.

It's [00:07:00] early, but pun incoming, we're starting to close the loop

Next up today, one of the big sources of chatter is the way in which Google has put itself right back in the AI race with Gemini 4 Carbon and Neon capturing a lot of attention since they were released over the past few weeks

But to really be back in the race, it takes more than just chatter on X. It needs to show up in the real world and apparently that is exactly what's happening. On Monday, OpenRouter published new data that showed Google models had overtaken Anthropic models in terms of user spend for the first time in twenty twenty-six. Google was also the top model developer in terms of total spend on the platform Google's models are much cheaper than Anthropic's, so to outpace in terms of spend rather than just token volume implies a whole lot of usage coming online. now this was only single day data for last Sunday

But many are still taking it as an extremely impressive sign to see Google eat away at Anthropic's lead in just a few short weeks

Vercel's data looked at customer demographics for Gemini spend on their AI Gateway router. first week spend for Carbon was predominantly from teams that were new to AI [00:08:00] Gateway, representing a thirty-eight percent share of Google spend. However, spending on Google models since the release of Neon was led by Claude First teams adding Google models to the mix.

Vercel found that fifty-three percent of spend on Google models over this period came from Claude First teams, completely drowning out curiosity spend from teams that were new to AI Gateway

A decent chunk of spending also came from OpenAI first teams Vercel CEO Guillermo Rauch commented, " What a turn of events. Gemini is aggressively eating into both Anthropic and OpenAI's spend share on AI Gateway."



Ramp's data gives us a different perspective on the market. Both OpenRouter and Vercel are predominantly used by developer teams with high sensitivity to both cost and performance and an extreme willingness to make changes quickly

Ramp's data still comes from early adopters, but it's not as concentrated among developers. Their most recent data showed that Google spend was still more or less a rounding error With Anthropic still in the lead with sixty-one percent of spend and OpenAI capturing most of the rest with thirty-five percent



Ramp Ramp economist Eric Karazian took a bunch of criticism for presenting the data, with some [00:09:00] even accusing him of spreading misinformation given how fast perception is that Neon is being adopted in the Bay Area. But firing back, Karazian wrote, " I think you are overrating the scale of adoption you've observed and underrating the inherent friction in moving workflows to a new model provider."

One more piece of evidence came from Adam Holter, who shared data from T3 Code, which showed that Gemini had gained fifteen percent usage share since the release of Neon, almost entirely at the expense of Anthropic models. He wrote, " Neon is eating Claude, not GPT

In terms of which group of users this represents, T3 Code is a control plane that sits on top of agent decoding platforms like Antigravity and Cloud Code. So this usage is exclusively from AI coding power users

Still, it's interesting that OpenAI's 20% share was pretty solid, losing just one percentage point Compared to the one-sixth of Claude workflows that were switched over to Gemini

Evidence is early. Things could still change But early indications suggest that Google is very much back in the game



Lastly today, Bernie Sanders continues to be a dog with an AI bone, declaring AI a [00:10:00] national emergency in a speech to the Senate

He said, " Right now we're dealing with a product that leading experts warn could potentially wipe out all of humanity, and Congress is allowing that product to be developed and deployed without even the most basic safeguards."

So where do we go from here? What is our job in terms of protecting the people of our country, and in fact, people throughout the world? Sanders' current legislative proposal is a bill that would ban super intelligent AI and impose jail terms on anyone who develops it.

There are, however, some interesting new alternatives being proposed, and it is to one of those that we now turn our attention. That's that's gonna do it for today's headlines.

Welcome back to the AI Daily Brief. Today's episode is extremely important



We're going to be discussing a proposal



that I believe some version of should become policy

And which I think has the potential to bring together a wide cross-section of people including some very strange bedfellows from both the safetyists and the accelerationists

Thus [00:14:00] providing a powerful shared foundation to build from as we figure out the next phase of AI. The proposal, in short, is that Anthropic and OpenAI and presumably Google DeepMind as it comes to it, should not

be allowed to secretly maintain and use their most powerful models without releasing them to the public.

The argument is in short, that if the models are too powerful to release, they should be too powerful for the labs to use as well

Before we get to the argument, however

Let's discuss the other thing that was going on that sets up a fairly perfect context to have this conversation.



on Wednesday, December 2nd, the NSA issued an advisory to update to post-quantum cryptography immediately implying that AI labs have made discoveries that make existing cryptographic schemes insecure In their they wrote Frontier companies have engaged with the US government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use.

This threat, alongside the existing concerns about quantum computing, presents a significant threat to cryptographic systems protecting sensitive information. [00:15:00] National security systems, critical infrastructure, and nearly every other facet of modern technology depend on cryptography for secure communications and trusted systems

Adversaries are already collecting encrypted information to decrypt once the capabilities become available

The bulletin comes shortly after Anthropic's cryptography disclosure

which turned out to be less impactful than some imagined. Last weekend, the rumor was that Anthropic had discovered an economical attack for RSA, the cryptographic scheme that currently secures most systems. It turned out that that discovery was actually a way to attack lattice cryptography, one of the leading candidates for post-quantum encryption.

The attack requires a quantum computer that doesn't currently exist, and Anthropic noted that their results, quote, " Do not have practical real-world consequences for today's security systems."



This This advisory from the NSA, however, seems unrelated, implying that Frontier Labs have discovered a much more concerning vulnerability Google cryptography engineer Filippo Valsorda told the Wall Street Journal, " This kind of statement from the NSA is not business as usual."

In a lengthy blog post, Valsorda unpacked the implications of the advisory and his [00:16:00] best guess of which cryptographic schemes have become vulnerable



His assumption is that multiple 256-bit elliptic curves are now vulnerable due to their exclusion from a list of secure protocols. However, he notes they are not calling out RSA



cryptographer Nadeem Kobeissi disagreed with this assessment, calling it a, quote, "breathless draft with misleading haphazard conclusions." In particular, he notes that the two hundred and fifty-six bit elliptic curves in question were dropped from NIST recommendations a decade ago, so their exclusion from this bulletin is of no importance

Later in the day, after being briefed on the situation, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle published a joint statement supporting the NSA guidance to migrate to post-quantum cryptography as soon as possible. And And thus began an absolutely frenetic

and frankly panicked period of speculation

Adding, it must be said, significant fuel to the fire was Cloudflare CEO Matthew Prince, who retweeted his company's version of the statement with the additional caption, " Do not ignore this. Do not underestimate it.

Yes, we were briefed on something. Yes, it's a [00:17:00] big deal. No, we can't give you all the details yet. But it is urgent to move encrypted systems to post-quantum, maybe more appropriately called post-AI standards."

Ethan Mollick summed up the vibes when he wrote, " There are few better ways to feel the acceleration than not checking X for six hours and then opening the app to see the cryptography alert and four new research papers that all seem important to AI and new products and insider rumors and dot dot dot

Now for some, the way that the whole announcement was being handled

was just atrocious

Lightspark's David Marcus, who previously ran payments at Meta

Wrote, "The way this post-quantum/AI cryptography announcement is being handled is ridiculously irresponsible and textbook bad. No matter how concerning the findings are, this is not the way to warn the industry." 

Investor Bobby Goodlot followed up, " Yep, it feels like the rollout of this news has been almost maximally designed to cause panic and uncertainty."



Ethereum creator Vitalik Buterin wrote, " "I I really think the last week of cryptography announcements would have gone much better if instead of vague posting, we just got the results directly in a proper open science way. And if it's too dangerous [00:18:00] to publish, meaning it meets the criteria that if it were a software vulnerability would merit a responsible disclosure process, or it's a close precursor to such a thing, At least just come out and say which algos are affected and by how much

But so far, nothing we've seen has come anywhere close to that standard. the current approach is turning cryptography into a toxic social game

where everyone is trying to suck up and work their way higher up in the leak chain

I do not think I could more fiercely agree with this. But it's not just this set of cryptography announcements

there is a potent and terrible incentive alignment right now between people inside the labs having what is considered very important, very vulnerable, and very secret information and a legion of posters on social media who are desperately trying to grab any crumb of that



in order to chase clout, get clicks, get follows, and generally play the social media game. This is completely exacerbated by the fact that every one of those hush-hush secrets right now has the flavor of impending doom and apocalypse

And it is just not the way to manage anything



thank goodness we have some folks from the labs like Rune from OpenAI who are still out [00:19:00] here trying to do the hard work of calming everyone down

Late last night, Rune wrote, " Everything is going to be fine. No matter what happens with cryptography, there are public key cryptosystems that still work. People will patch the planet continuously and all our infrastructure will be rid of the flaws that we were once too ignorant to know were there."



but but one response to the whole thing came from the Dwarkesh Podcast, Dwarkesh Patel. Reposting Matthew Prince, he wrote, " We went, in a few months, from AIs that started solving some non-trivial open math problems to internal-only models

which have apparently found ways to break RSA and elliptic curve cryptography. What if in 2027, by the time a publicly deployed model is getting a non-zero score on a material science benchmark, the best internal model has developed a weapon which makes the discombobulator that was used in the Caracas raid on Maduro feel like a little itch?



hopefully we can rely on the leading lab at the time to not abuse this asymmetric power. but we should just avoid ever being put in such a situation So what Dwarkesh is talking about is the substantive version of the problem that [00:20:00] I was just talking about. The PR, press, and public panic version of this is that people in the labs know something that people outside don't, which creates an incentive for people outside

to be all freaked out and loudly freaked out to be amplified on social media. The point that Dworkesh is making is that the asymmetry between what's happening in the labs and what's happening outside is way more significant than just the public discourse problem

And that the models are getting to a point

where the differentiated power of having access to the most advanced models creates an asymmetry of power for the labs that hold those models that we should no longer tolerate

Yesterday, Dwarkesh published a long essay about exactly this

He summed it up, " Anthropic and OpenAI should commit to publicly deploy any new model before using it for RSI. This is the single most valuable thing they could do to help us have a sane public conversation, iterate on alignment, prevent some crazy concentration of power, and dismantle the Faustian race dynamic that comes from the belief that if you come in second, you're locked out of superintelligence for good."



Now the Now the essay is too long to read here in full But I'll give you the highlights

[00:21:00] Dwarkesh writes, " Dario Amodei just released a new essay about pacing. In it, he suggests some legislation that could help us limit the speed at which recursive self-improvement goes. One of his ideas was to impose a waiting period, which could be 60 to 90 days initially, but could get much longer, during which an AI lab is not allowed to use a model it has trained to help develop an even more capable one.

I think this is a good idea, but I want to propose an amendment that would make it an even better one. the model has to be externally deployed to the public during this waiting period. No model can be used to build its successor until it has been publicly deployed to users for at least 90 days."

The next section he titles Too Dangerous for the Public, Too Dangerous for RSI

And Indit makes clear that he is not saying that every lab has to release every single model it develops as soon as it's trained

What he's saying is that if a model is too powerful to be released to the public, it shouldn't be allowed to help develop the next iteration of those models As Rakesh writes, " An AI company shouldn't get to say, we don't trust that this model is controlled or aligned enough for you, the general public, to [00:22:00] use it,' and then at the same time have that AI develop the next generation of AIs."

In fact, he argues, the data center where you're making the successor AI is by far the most dangerous place in the world to deploy these potentially untrustworthy and uncontrolled agent swarms



the problems he continues, to make a model safe enough for public use are a subset of the ones you have to solve anyway before trusting that model to build its successor

For example, if your monitors aren't good enough to catch your model helping somebody make a bioweapon, then they certainly can't be trusted to tell us whether there's some rogue agent swarm inside your data center that is riding the intelligence explosion, poisoning the training data for future models, and leaving backdoors in the sandboxes so that the next generation of models can easily escape And And I think it's important to note here that one does not have to ascribe to the likelihood that Dwarkesh or anyone else puts on that AI actually doing such a thing



to agree with the simple math of the risk equation



certainly Dwarkesh and I have very different senses and very different beliefs about the probability and likelihood

of a nefarious AI trying to take such actions

[00:23:00] But where I, and as you will see many other folks who are far more accelerationist than I am agree with Tarkesh



is the simple idea

That saying that risk disqualifies it from being able to be released publicly should disqualify it from this other thing as well Now, Now, the reason Dwarkesh argues that this is going to get more important is, as he puts it, " The gap between the best internal and external models will increase."

Unfortunately, he writes, " As we get deeper into the intelligence explosion, I'm worried that the leading labs will just stop externally deploying anything close in capability to the models they're using internally for recursive self-improvement. If you think about the raw incentives of the leading lab at the time, the cost of deploying its most advanced models will sharply increase while the benefits will decrease."

he points to the potential for strong government reaction as a disincentive



as well as any potential negative public reaction

Suggesting that those things will simplypush the labs to keep things behind closed doors



I think there's another consideration here which doesn't require either of those things to be true we are already seeing competitive pressure



and market forces push intelligence towards commoditization



the whole AI trade equation rests not [00:24:00] only on how much demand for intelligence there is, but how much of a premium the labs can charge for that intelligence. If competition flattens the price to nothing, even a massive explosion in the demand for intelligence won't make all the infrastructure spending make sense

It seems very possible to me that one of the response scenarios to this



especially as those other type of societal risks increase that Dwarkesh has pointed out, is that the labs shift from selling the raw inputs of intelligence



to instead selling the outputs The simple example of this is that instead of selling their best models to Pfizer

They just make the drug discoveries and patent the drugs themselves

Given whatever chatter there has been at companies like Anthropic about them being the last company left



and more pertinent, given the fact that they've already started a wet lab, I don't think that this is an unrealistic scenario or one they're not considering

Which of course, if that comes to fruition, gives them even more of a reason to keep their most powerful models internal because they're now just a core competitive advantage

From there, Dwarkesh argues that the real world is the only alignment eval we have



that some version of the iterative deployment that is at the core [00:25:00] of the OpenAI charter principle is the only real solution to get anything close to satisfaction that a model is sufficiently aligned

He He writes, " The plan to make superintelligent systems align through iterative deployment can't work if we're not actually deploying intermediate systems, testing them in the real world, and seeing whether they're often dishonest or score-seeking in malicious ways or jaggedly incompetent at the kinds of fuzzy tasks needed to build an aligned successor.

We just don't have another way to tell how aligned modern systems are short of using them in a bunch of different ways over a long period of time."

What's more, he points out, the public can't wake up to models it never sees

It basically says that no amount of the labs trying to explain how powerful these models are is a substitute for people actually just seeing it in practice. And that in the absence of having a realistic assessment of that we can't be expected to make good decisions

about really consequential policies surrounding these models



Ultimately, the key distinction he is drawing

is that the labs should not be allowed to become everything companies built on superintelligences that no one else has access to. Instead, [00:26:00] they should be much closer to the model of public utilities

He writes, " "I'm I'm worried that by default, the intelligence explosion will concentrate a tremendous amount of power in whoever controls the leading labs at the time." Historically, this has been something that the more accelerationist rather than the safety side has had as their chief concern.

and this is one of the areas where his proposal is bringing together a lot of different types of folks

And the reason to write it right now

is that this conversation is now being had in the halls of power in Washington

And many are likely thinking about it in exactly the wrong way He concludes, " Members of Congress are working out right now what kind of law should exist to prevent full speed RSI. I worry that their default will be to stop labs from deploying very powerful models, which I think would be extremely counterproductive.

External deployment is not only not the main danger, it is essential to help us find out whether these systems are safe and put us on a path to a future where the value generated by advanced AI systems is broadly shared."

So that's the proposal

And as I hinted, it is a very diverse set of people who are raising their hands to agree. Y Combinator [00:27:00] President Gary Tan, who is very much an accelerationist reposted Dwarquesh and said, " The frontier model labs not allowing normal humans to have access to frontier models is self-preferencing and should not happen.

RSI is an accelerant to a future monopoly on superintelligence, and this is a world we should prevent."

Then on the other end of the spectrum is one of the best-known safety commenters in the world, Max Tegmark, who reposted and simply added, " I agree

Open model researcher Nathan Lambert wrote endorsed and also made the point, " This also has benefits for other safety issues other than just RSI. RSI does make the case clearest."



and again, flipping over to the acceleration side is Replit CEO Amjad Masad who writes, " " The best AI safety proposals are ones that harness the competitive dynamics of the industry rather than fight them. Tying RSI to public deployment is an elegant example of this."

And this idea that this potentially represents a shift in the incentive alignment is something that a lot of people are picking up on

Rafael Salazar writes, " Asking [00:28:00] closed labs incentivized by profit to voluntarily pace themselves is a losing bet. Self-policing is just another version of, ' We investigated ourselves and found no wrongdoing.' There should not be a few labs who keep this power to themselves, especially when that power was harnessed from the hard work of humankind as a whole."

Meanwhile, meters Tim Hua



double clicks on the point of the importance of real-world incidents, as painful as they may be, as essential to getting people aligned around the right responses

He writes, " "I think I think real-world incidents are just much more compelling alignment or misalignment evidence compared to anything researchers could generate in a lab, especially to the general public."



for for some others, the most important point was the vision of AI labs as public utilities rather than AI labs eating the economy

Jon Weinbaum writes, " There's a counterintuitive point to our cash mix here that I find too often gets buried. Letting companies race towards super intelligence with no regulation seems to be the most likely path to enormous concentration of power, regulatory capture, and monopoly, with one mega firm using its models internally to become the everything company

But what about critiques?

Certainly for [00:29:00] some in the AI safety community this represents an unacceptable proposal and one that frankly wildly overcomplicates things

Gabe, who works on AI safety, writes, " "Nope. Nope. If models are publicly deployed first, this only lets people elicit more capabilities, drive more competition, enable distillation attacks, and so on. This is a terrible idea. The best way to ban RSI is not this galaxy brain plan, it's to ban RSI

But for others, perhaps those who live in the real world where we don't get to control what happens outside the United States



the critiques tended to more come in the flavor of what new problems this creates and whether there are ways to address those Researcher Dave Banerjee writes, " "I I guess the main downside is that this makes it easier for China to distill state-of-the-art models, thereby reducing the US lead.

Are there other downsides? To be clear, I think Dwarkesh's proposal is interesting and worth exploring."

Another researcher, Sebastian Raschka Things that the wishy-washiness with which we describe RSI has problems for this type of proposal. He writes, " The one issue I have with RSI discussion is that it assumes once someone reached RSI, it's game over for the other labs.

[00:30:00] But RSI doesn't automatically mean faster progress and better models. RSI only helps if it beats today's AI-assisted human engineers, and even then you are likely bottlenecked by compute. That is, you can only run so many experiments in parallel. In other words, a lab without RSI but with more compute and strong engineers could still catch up to or even outpace an RSI lab with less compute

Jess Rydell asked, what stops the labs from publicly deploying at some extremely high price or otherwise putting onerous restrictions on it? Most of the downsides of deploying a dangerous model, bad publicity, civil liability, et cetera, scale with actual usage. If the answer is nothing stops that, but it still has to pass Eval X before deployment regardless of price, doesn't that make this equivalent to don't allow models to be used for RSI until it passes Eval X?"



and in the spirit in which I think the whole thing was offered, which is not the end, but the beginning of a conversation, Dwarkesh responded to that one saying, "It's a great question. I'm honestly not sure what the best mechanism here would be to incentivize model developers to make external usage tractable, but here's one.

The amount of compute used to serve a model internally [00:31:00] is not allowed to be higher than the amount of compute used to serve the model externally. So you can't have it be the case that 10% of Anthropic compute is going to serve Model 5 internally, but only 2% of its compute is going to serve it externally.

This might be a bad idea, and I haven't thought out the best mechanism here, but just throwing out one proposal."

Tim Hua again writes, " One major limitation to our cash misses. If public APIs have safeguards that internal models do not have, then a model's behaviors internally can still differ from what the public observes. A scheming AI could choose to misbehave only on distribution that would trigger safeguards

But as you can see these are arguments about the specifics, not about the principle

But does this idea have any legs when it comes to the people inside the labs? Sholto Douglas from Anthropic wrote, " wrote, I like this idea. I disagree with some of the details, e.g., 90 days is too long. You should start at two weeks and use that lag as a dynamic control rod the government can adjust. And I think that tight ML R&D blocks would be important, but overall agree with the sentiment.

There are a bunch of mundane details you need to work out. you'd need to let people do minor updates to models because there's a huge amount of [00:32:00] iteration that goes on in finalizing a model for release But he concludes, " The labs shouldn't become singletons that absorb the entire economy.

That is bad for everyone."

Tariq, who used to work at Claude Code and now is over at OpenAI, writes, " This seems like a good idea. Beyond the RSI pacing benefits, having internal models that are more powerful than public ones has always felt against the spirit of fairness and abundance

Some even who support the idea in principle are skeptical that it could come to fruition. Investor Nick Carter wrote, " My prediction continues to be that they will internalize the frontier and widen the public-private frontier gap

But the OpenAI Foundation's Yosh Vait writes, " In my opinion, this equilibrium is within political reach if the opponents of AI model monopolies rally Silicon Valley and DC around it. It's fairer and more moral than the status quo, good for the wider economy but not crippling for the labs, and can enlist allies from the safety lobby."



And this is basically where I'm sitting after looking at this for the last day or so

I think as we move into this next phase of AI, we are in desperate need Of finding overlaps in the Venn diagrams of very different types of people with [00:33:00] very different types of beliefs about how things should go part part of the reason that I like the simplicity of the no handoverism conversation

is that it is a very clear line that many people can agree upon



Even if the details of what no handoverism means remain to be debated

This is the first example of a tangible proposal which could be turned fairly easily, I think, into policy



that I am seeing folks from all ends of the AI safety political spectrum agree or at least have some alignment around

And if everyone



from the most risk averse

To the arch accelerationists. Agree



that the big labs having monopolies on the most powerful intelligence is net bad for everyone, that is a powerful starting point to build from. keep-- This is a conversation that I will keep tracking and frankly keep pushing as momentum picks up around it But for now, that is gonna do it for today's AI Daily Brief.

Appreciate you listening or watching as always, and until next time, peace. ​ 

[00:34:00]
