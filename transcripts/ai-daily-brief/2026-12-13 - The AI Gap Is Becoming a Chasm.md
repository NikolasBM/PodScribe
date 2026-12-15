---
podcast: "ai-daily-brief"
podcast_title: "The AI Daily Brief"
title: "The AI Gap Is Becoming a Chasm"
date: 2026-12-13
url: "https://aidailybrief.ai/e/2026-12-13"
guid: "https://aidailybrief.ai/e/2026-12-13"
host: "Nathaniel Whittemore"
format: "commentary"
level: 1
length: "00:26:00"
categories: ["agents", "enterprise", "model-strategy", "work"]
featured: ["agent harness"]
mentioned: ["Claude"]
transcript_source: "publisher"
---

# The AI Gap Is Becoming a Chasm

[00:00:00] 

Microsoft CEO Satya Nadella has made the argument that in addition to spending time and resources and effort on building intelligence, we also need to be spending similar effort in figuring out how to apply that intelligence to positive economic gain

On this episode, I'm discussing the pattern that I'm seeing in the way thatorganizations on the frontier are not only getting out ahead of the average organization But in fact, where I'm seeing average organizations actually start to see the value of AI peeled back by all of the new challenges that they have to deal with

The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI. All right, friends, quick announcements before we dive in. First of all, thank you to today's sponsors, KPMG, Robots and Pencils, Publicis Sapient, and Blitzy. 

To get an ad-free version of the show, go to patreon.com/aidailybrief, or you can subscribe on Apple Podcasts. And if you wanna learn more about sponsoring the show, send us a note at [00:01:00] sponsors@aidailybrief.ai. Finally, please, if you haven't taken a couple minutes yet, I would love if you went to aidailybrief.ai and did our year-end listener survey.

I'm gonna be closing this later this week, and it gives me a chance to check in and see how you are using AI to make sure that both our coverage

And all of the fun, free educational plans we have for next year can't match it 

Welcome back to the AI Dailyfor this week's long read/big think episode, I wanted to share something I've been thinking about quite a bit recently that was re-engaged by an essay from Microsoft CEO Satya Nadella

The argument in short

is about how the past year or so, what I might call the agentic era of AI has changed the dynamic between frontier organizations and average organizations

for some time I've observed and argued 

that frontier organizations with agents specifically

were increasing their lead over average organizations because the gains from those agents are compounding



in other words, putting in place agents makes you do everything in such a different way that allows you to extend your lead relative to where your non-agent using or less agent using [00:02:00] competitors are

But today I wanna take that even a little bit farther and talk about why for many average organizations

This is a period where not only does the value of their AI

start to lag behind those on the frontier

It is actually in some cases peaking or flatlining, being dragged down by a host of new problems

that AI created

And of course, to be clear

This does not lead me to an argument for organizations to abandon AI

But it might require a bit of a rethink about how to design around and for AI

let, so let's talk first about this new essay

that Satya just published a couple of days ago

He called it the two frontiers of intelligence. He wrote, " There are two frontiers we need to pursue, the frontier of building intelligence and the frontier of building with intelligence. After all, building a frontier economy requires more than a data center full of geniuses. There's a lot of debate right now about the first frontier and how to pace it, because our current lack of technical and scientific understanding of how to scale models while ensuring they are aligned and safe.





this is becoming more of an issue as we cross over into dual use domains [00:03:00] of cyber, cryptography, biology, and beyond. That's the right debate to have, and I'm glad we're having it, and I am also glad that we have the White House super intelligence accord and the coordination across the industry, SI force, and the rest of the federal government to safely and responsibly make progress."

But in this essay, I want to talk about the second frontier. If the first is about what intelligence is capable of at the limit, the second is about what we can achieve with it and at what cost. This is what I think of as the frontier of economic utility or the cost-to-outcome frontier. In many ways, the race on this frontier is just beginning, and it's where the real work happens to ensure broad diffusion of the benefits of this technology.

Advancing the first without the second is like building a railroad to nowhere. Intelligence is an input to economic growth, not a measure of it In 1961, the economist George Stigler introduced a framework for thinking about the economics of information. his insight was that there is an optimal amount of information to seek determined by the marginal cost of acquiring it and its expected marginal return.

Those returns diminish with each additional [00:04:00] search. They are highest where prices vary the most and where stakes are greatest

I think we need a similar framework for the economics of intelligence. The objective is not to maximize the intelligence brought to bear on every task, but to match the right level of intelligence and effort to each task so that we create the most economic value relative to cost.

In other words, the question is not how much intelligence we can bring to a task, but how much intelligence the task is worth What is the marginal return of bringing more intelligence to bear on a given outcome? And how do we continuously optimize for both the outcome and the economics of achieving it when the underlying capabilities and cost of intelligence are changing by the day?

Economic value comes from the optimal configuration of intelligence, context, and tools, all in service of an outcome that matters. Every AI system a firm deploys should deliver a real-world outcome that can be concretely verified. That is what its evals need to measure. Any use of intelligence without a clear path to an outcome is a cost, not an asset.

A A couple things had me thinking about this

First, there's the work we've been doing with decision engines. [00:05:00] We've become so focused on making LLMs more capable that it's easy to overlook the fact that many economically viable tasks don't require open-ended general intelligence. Decision models are highly optimized classifiers that choose among a defined set of options in milliseconds at a fraction of the cost of an LLM.

Many valuable workflows fit this profile After all, so much of the economy is oriented around scoped decision-making, routing, classifying, resource allocation, et cetera. In fact, one of the things we're seeing both internally and with our customers is the use of decision engines 

to determine when to invoke intelligence and how much, rather than using it all the time

another optimization of the second frontier is what we are seeing with coding agents. GitHub Copilot Fusion now orchestrates multiple models together to deliver frontier-level results at significantly lower cost. Just last week, Artificial Analysis put it at the top of its coding agent index.

The gain comes from the system as a whole versus any single model. We're also finding that for many well-defined enterprise tasks, the marginal return on additional model capability is already [00:06:00] small. Tasks are getting saturated. In fact, for much of our everyday office work, the models are already plenty capable.

You don't need a model that can solve the Navier-Stokes equation or prove the Riemann hypothesis to automate a routine workflow In fact, you take on more of an insider risk issue by having an extraordinarily capable model that is not aligned

A good example of this is a trade claims processing system Unilever built with our team. They started with a frontier model, built a benchmark, and collected claims data and traces. Then they optimized open weight models

achieving results comparable to the frontier model on the same benchmark at a fraction of the cost while retaining control of the underlying IP. That's the direction of travel every firm should seek. It's not like the complexity of processing a trade claim suddenly increases every time a new frontier model comes out.

For many firms, using and retaining their tacit and proprietary knowledge is the most important consideration to realize the return on intelligence

But improving the economics of an existing workflow is only the beginning. As the cost of intelligence comes down, we can start to question the very design of these legacy workflows. Many [00:07:00] were designed around the limitations of human time, attention, and/or organizational capacity. As intelligence becomes more abundant, we have an opportunity not just to automate these workflows, but to rethink them entirely.

We now have the tools to do that, applying a spectrum of intelligence, from decision engines to frontier models to tuning your own models, all to reinvent how work gets done and create entirely new sources of value Here's a basic framework for advancing your cost to outcome frontier. Start with an outcome, not an existing workflow.

Bring the most capable model you have to understand the scenario, identify gaps in your harness or context, and collect high-value traces. Write evals based on business outcomes. Define what good looks like and turn that into something you can measure using actual runs and user feedback

Optimize for reliability, not just capability. Find the right, not necessarily the latest, best, biggest intelligence for your outcome. Use your traces and evals to qualify or tune models that are fit for purpose. And don't assume that every task needs an LLM. Specialized decision models and traditional software with embedded intelligence where judgment is [00:08:00] needed can sometimes deliver more reliable outcomes at lower cost.

Route by difficulty. Spend intelligence where outcomes vary and stakes are high. The same rule Stigler found for information search. In production, use decision engines to dynamically configure theoptimal mix of intelligences, routing difficult work and edge cases to frontier models and routine work to smaller models.

The last time I picked a model was never. I now mostly choose effort level, which will be the next thing to go. Keep this loop running. Each run generates evidence you can use to improve your context, tools, models, and evals. Then measure whether the next run delivers a better outcome or the same outcome at a lower cost.

The result tells you which constraint to tackle next If you follow this approach, when a new frontier model drops, you can immediately run it against your evals and potentially establish a new operating point on your cost to outcome frontier. Two days later, you might remove that very same model from your workflow because you found a way to achieve the same outcome with a smaller model and better context at lower cost.

Or you might find that a combination of models delivers a better outcome than any one model on its own. Every advance in model capability, [00:09:00] every improvement in the context or harness, every new piece of feedback from the real world changes the economics of what's possible and optimal for your situation.

And as the cost of each outcome falls, work that was never worth doing starts to pay for itself. Efficiency becomes growth

It's Jevons paradox at work. As intelligence gets cheaper, we don't use less of it, we use it on problems we could never afford to tackle before

This is how you advance the cost-to-outcome frontier, and it changes how every firm should think about competitive advantage. If you build your differentiation in the system around the models rather than within any one model, every breakthrough at the frontier of intelligence becomes an opportunity to compound your advantage.

In fact, the true sovereignty test is whether you can substitute any model and still hill climb on an outcome that matters to you. And the true economic test is whether you can swap models to achieve that outcome with higher quality or at lower cost. As As models become more capable and widely available, access to intelligence alone won't set anyone apart.

If every company in an industry uses the same models in the same way, they risk arriving at the [00:10:00] same answers. 



competitive advantage will come from the intelligence each organization builds around those models, the evals, context, and feedback loops that no model provider can replicate.

The firms that win won't be the ones that use the most intelligence. They'll be the ones that get the most out of it. Ultimately, advancing the frontier of intelligence is a technological outcome. Advancing the cost-to-outcome frontier is a commercial and societal imperative. The first fills the data center with geniuses.

The second builds a frontier economy where the benefits of intelligence are widely felt. We need to do both

Now, if you have been following along with Satya's writings of 2026

back, a lot that's in here harkens back to other essays that he's written

Back in June, he started exploring these themes about systems 

rather than just models

The essay was called A Frontier Without an Ecosystem Is Not Stable And in it he wrote, " Every company is going to have to build what I think of as human capital and token capital. Human capital comprises the knowledge, judgment, relationships, ingenuity, and pattern recognition of its people, while token capital is the firm's 

AI capability it builds and owns."

Importantly, he continues, " Human capital does not become less valuable as token capital grows. It only becomes more valuable. I believe human agency will be the driver oftoken capital growth. Humans will set ambitious goals, connect dots across domains, build relationships, and recognize patterns that matter most.

without human direction, you have compute running in circles. This means the real opportunity is not in picking the best model, but instead in building a learning loop on top of [00:14:00] models where human capital and token capital compound." This requires a new architectural approach where every business is able to build agentic systems that improve over time while still retaining control over their IP

Now, if that started to lay a framework, his essay from a month later

The reverse information paradox

It came with a warning In the age of AI, he wrote, "The buyer risks giving away knowledge just in order to use what they bought. You essentially pay for intelligence twice, once with money, and again with something even more valuable, the proprietary knowledge you must reveal to make that intelligence useful.

The better you want that model to perform, the more of that knowledge you have to feed it. Over time, the information asymmetry becomes increasingly skewed."

The seller learns more and more about you as you use what you purchased, while you learn very little about what the seller is learning in return

This requires more than data protection. In consuming intelligence, you are creating intelligence, and what you create should belong to you

From there, he goes on to further articulate the mission criticality then of the type of system or learning loop that he was describing in the previous essay

And in some ways then, the latest essay, "The Two [00:15:00] Frontiers of Intelligence,"

describes why the world as a whole 

needs to prioritize and support the development of these types of systems As much as it supports the quest

to increase the raw capability of all the models

Now, some organizations Have spent this year building systems exactly like that

These are the organizations that have not only encouraged their people 

to start to experiment to figure out how to use agents to do their work in a different way, but who have also then created a system

to expand what's working to other parts of the organization

You most often hear about this in companies in technology or fintech, companies like Stripe and Ramp and Rippling that have designed entirely new agentic ways of working where each individual worker or each individual team doesn't have to reinvent the system each time because the aggregate operational intelligence of the organization grows when any one part of the organization figures out how to do something better

The difference then is that a gain in working agentically anywhere becomes a gain in working agentically everywhere

Which is why on the graph that I have on screen right now, 

you see that 

at the inflection point of agents arriving, the frontier organizations actually steepen the curve of the relative [00:16:00] value that they're getting from AI

Meanwhile, the organizations that do not have those systems might have pockets of individual brilliance and some champions who use AI really well. But many other parts of the organization are not only not contributing

to an overarching system that can amplify agentic progress everywhere but are actually in many cases drowning and the new negative things that AI has created

So what are those new problems?

One of them, a huge one, and one that is getting increasing recognition, is workslop

for most years of white-collar work, 

Volume of work was at least a bit of a proxy for quality of work

Now it is almost entirely the opposite. People can generate far more than before

So much so in many cases, in fact

that it becomes tempting not to take the time

to work with that voluminous information to make sure it's high quality and useful and actually advancing whatever the problem at hand is, but instead to just pass on the whole thing

become,

this has become known as work slop. 

it refers not only



to the specific assets of the low thought work that is forwarded on

but to a specific and pernicious [00:17:00] shift

in the transfer of responsibility. In short 

when a person pushes forward some massive long AI deck that ChatGPT or Claude built for them

without having done the editing to make sure that it's really valuable

They are effectively shifting their burden of responsibility as the creator onto the recipient

And this shift in responsibility comes with very real consequences. A study from earlier this year found that 41% of workers received work slop in the previous month. Each case took almost two hours to deal with and cost workers about $186 per month

That cost estimate, I don't believe takes into account other types of less easy to recognize costs like the cost of context switching And the pain of doing a type of work, i.e. editing, that isn't really integral to your job

Workday in November found that a third of AI users lose more than half their time savings fixing AI outputs 

which itself to me shows that the language with which we're thinking about this still hasn't really caught up.

In a recent episode about how to get better at AI, one of my suggestions was a mindset shift about how you think about your relationship with a lot of your outputs

increa- not only are we increasingly [00:18:00] shifting from being actors to being directors, we're also shifting from being actors to being editors

that,

that isn't a cost that otherwise cuts time savings

that editing, what Workday called fixing AI output, is simply part of the job now that has to be calculated into the ROI of using AI in the first place

Now, there are other problems with Workslop as well

a recent Detaku survey of3,000 AI decision-makers had almost four in 10 rank cognitive laziness or the erosion of critical thinking among their top three AI risks

that, the point is that work slop is a natural consequence of AI's generative capabilities. An inescapable consequence, in fact

And unfortunately, we simply have to include all of the critical thinking and later editing that surrounds AI generation as part of the work, not something we can skimp out on

second new trou-- a second new challenge dragging down some of the results 

is the new cost center around security and guardrails



and this is a concern that has specifically gotten worse in the age of agents. What makes it challenging is that whereas something like Workslop

is a byproduct in many cases of natural [00:19:00] human laziness Or if we want to be more generous, natural human busyness and overwork

Many of the new challenges of security in the agent era 

do not come directly from employees doing something wrong, but come from the fact that the models are now sufficiently capable that in many cases when they are assigned certain types of tasks

They have a tendency to break containment and move in and interact with other parts of the organization that they shouldn't necessarily have access to

In other words, it would be one thing if it was employees behaving badly, deploying rogue agents on purpose. It is a much bigger challenge when it's employees just trying to do their work well in this new way 

that still has many of those challenges. Now, that was already a big issue in the first half of the year.

And then to stack on top of this the fact that every organization is now forced to undergo a major and significant security upgrade For example, in anywhere they use encryption

means yet another type of security cost center dragging the benefits of AI down

challenge,

the final challenge and one we've been tracking for most of the year is, ofcourse the new dynamics of cost that come when AI is billed not by the seat, but by the token

this,

just before this, I had to go figure [00:20:00] out

why Claude had spent $2,000 on file.ai over the last two days

and increase the rate at which we were spending by about five hundred times Turns out it was because a few nights ago I got super annoyed at Claude for having stopped work on an overnight video edit, which actually genuinely ended up costing me hours of a day 

that I didn't have that time to spend waiting for something to be done so I could move it to the next round of review.

my,

it interpreted my anger as a new command 

to never stop until a video was done, even if it didn't have approval. And so I, as it turns out, am sitting on about $1,500 worth of animations that I don't need

and the point here is, of course

That it is literally my job to make sure to know how to use these systems and use them well. And yet still, it is so easy to make a mistake 

that has major cost implications and is only figured out after the fact Now multiply that times people who don't spend all of their time figuring out how to use AI, and thousands of them across the entire organization

The entire process around cost management has become a new managerial task 

with massive implications and significant human overhead

And to be [00:21:00] clear, the chart showing the difference between frontier organizations and average organizations is not suggesting that those frontier organizations aren't dealing with these same issues, work slop, security, and cost management The point is that they have designed systems around those issues and systems to address those issues

Even if those systems are still nascent and experimental



in such a way that while those costs 

do bend down the value curve of AI

they don't fundamentally impede, 

its continued growth up in terms of value



Now if Worksop

security and new token cost management are AI-native factors of what'sholding people back in big organizations. There are also another set of factors 

which make the best AI adoption more difficult in those scenarios The first is, of course, context and legacy systems.

Context in general in most companies is organized poorly. In many cases, access to what you need is blocked by guardrails. And a lot of the legacy systems, the systems of record that have run things for years, don't necessarily work or at least don't work easily with the new tools yet

also the natural procurement cycle is such that many people are still working on models that are generations behind [00:22:00] And certainly unless an organization has designed for amulti-model environment

Even if you are using the most up-to-date model, it's very unlikely that you have the ability to shift between different models that might be better for certain types of tasks

Costs we've discussed, but to put a fine point on it, the most advanced uses cost more than a $20 a month subscription. and most organizations have not done a good job figuring out 

where and how and how much and for whom to increase those allocations dis-- recently as discussed by Satya Nadella, more and more organizations are also worried about data sovereignty and what they're handing over to the model labs by using their models

fundam- and then of course there is the fundamental question of incentives Where it continues to be the case that inside most companies, people are not rewarded for disrupting their own work

while independent workers have no reason not

to go figure out the best new way to do things

There are a lot of reasons for most people to wanna keep on doing things the way that they've mostly done them

S- that same Workday survey from November found that 42% of AI users deliberately hid their AI use from their employer. This, by the way, in the year of our Lord, 2026, not 2023 or 2024. And a Forbes survey in August found that around two thirds of workers stay [00:23:00] online after finishing to look busy And deliberately slow down to avoid finishing early



discussed. For years, I have discussed The need for employers to be clear with their people 

about how they were thinking about AI-driven change. And to the shock of no one, in most cases, that simply hasn't happened

So what follows from all of this? One thing you might expect is for smaller organizations to be able to compete with bigger ones

and that in many ways could be a good thing

More economic activity moving to smaller enterprises and more diverse enterprises tends to create, I think, a more resilient economy And so isn't something that I lament at all And yet I do think we should be concerned about a cycle that keeps big organizations behind. There is simply too much of the world's work that happens in big organizations

And the problem is that just like there is a positive feedback loop reinforcing the differentiated advancement of the frontier organizations. There is also a feedback loop that feeds itself

That could have the opposite effect for organizations that are struggling with all these issues

There will, I know, be organizations that use this specific podcast

to help justify a pullback in AI. Maybe it's framed as just a [00:24:00] temporary pullback, or maybe it's a temporary reduction in token budgets until things are worked out

And sure, it may be the case that organizations who are trying to design these new systems need a beat to actually design them 

in complete terms But in practice, what I think will actually happen

is that the acknowledgement of this set of issues will be used as a justification to invest less

Or at the very least

a push to only invest in use cases where there is no an ROI

which will likely eliminate many of the use cases that have potentially differentiated value and certainly many of the new systemic types of thinking

leading to only incremental gains from AI Which further confirmed the suspicion that the theoretical value of AI has been overblown and over-reported

All the while not knowing

that it is not an intrinsic problem with the AI But a problem with the system that they have put around it that they are now effectively doubling down on

And please do not think that in any way I am diminishing the difficulty of this sort of organizational change

There is a reason that there is an entire industry dedicated to helping organizations change. And still even with that, It's one of the hardest things to do and get right. Please [00:25:00] know that when we look at this graph of average organizations versus frontier organizations

You're talking about a number of frontier organizations

that are generously in triple digits?

but maybe not even in the thousands in terms of the number who could actually claim that. It is very nascent, and there is a lot of work ahead main... Which brings me back to Satya's core point 

We need to think about getting value from AI as a discipline in and of itself

In just the same way that the people building AI 

know that training and developing the models is a discipline in and of itself. If we do All of these challenges cease to be annoying things that are dragging down our time savings, and instead simply become the important work that's in front of us to win the opportunity on the other side Coming in 2027, I'm hoping to do a lot more sharing how organizations are actually achieving this internally.

For now, though, hopefully some food for thought. And that's gonna do it for today's AI Daily Brief. Appreciate you listening or watching as always, and until next time, peace 

​ 

[00:26:00]
