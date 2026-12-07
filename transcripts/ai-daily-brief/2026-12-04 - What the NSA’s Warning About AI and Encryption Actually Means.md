---
podcast: "ai-daily-brief"
podcast_title: "The AI Daily Brief"
title: "What the NSA’s Warning About AI and Encryption Actually Means"
date: 2026-12-04
url: "https://aidailybrief.ai/e/2026-12-04"
guid: "https://aidailybrief.ai/e/2026-12-04"
host: "Nathaniel Whittemore"
format: "news-analysis"
level: 1
length: "00:32:00"
categories: ["policy", "funding-markets", "safety-security", "open-weights"]
featured: ["Nvidia", "DeepSeek", "open-weight models", "Meta Muse", "Cognition Devin"]
mentioned: ["GPT-6", "Project Glasswing"]
transcript_source: "publisher"
---

# What the NSA’s Warning About AI and Encryption Actually Means

[00:00:00] Is the NSA cryptography warning actually dire? Was the Jensen hearing actually enlightening or just a show trial? These are the hard-hitting questions that we will catch up on today on the AI Daily Brief.

The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI

All right, friends, quick announcements before we dive in. First of all, thank you to today's sponsors, KPMG, Robots and Pencils, Gartner, and Blitzy. To get an ad-free version of the show, go to patreon.com/aidailybrief, or you can subscribe on Apple Podcasts

If you wanna learn more about sponsoring the show, send us a note at sponsors@aidailybrief.ai

Finally, I am excited to announce that we are live with a year-end listener survey. Couple parts of this

it should only take about two or three minutes to finish it

And what I'm looking to understand is how people's AI habits have changed over the course of the year, and any interesting predictions you have for next year It's also a chance to tell me what you want more or less of on the show in 2027 and [00:01:00] I'd be so appreciative if you take the time to fill it out.

Now, in addition to that I've also got this idea to do an episode at some point over the course of the next month

with the working title, The No BS Case Studies of Christmas. And when I say case studies, I do not mean some polished McKinsey-esque thing. I wanna know the real dirt of how AI is working inside your companies or not. We talk about all these themes, moving to mono threads, using video, the personal agent paradigm.

and it's very easy to start to think that everyone is out there doing those things. however, especially inside most companies

we're still barely scratching the surface. I wanna hear about the stuff that has actually worked internally, and I wanna hear where you guys have tried and found that for some reason, be it the models or some internal policy or something else entirely, it just didn't work in other words, I'm not just looking for success case studies.

I'm also looking for fumbles where you had to stop and things where the work is still ongoing, but you've already started to learn something

You don't have to provide a ton of information to share those stories, and you can choose whether you want it to be anonymous. Ultimately, I'll include some set of [00:02:00] those case studies in an episode later this month, assuming that I get enough of them

So go check it out

All of this will be linked from the top of aidailybrief.ai 

Welcome back We kick off today with an interesting update out of China. DeepSeek is saying that they could limit the release of open models over AI safety fears. In a new report, DeepSeek laid out their policy 

For systemic risk management. The report detailed four major risks that DeepSeek is now testing their model capabilities Against. cyber offense, chemical or biological risks, harmful manipulation, which is essentially propaganda generation

and loss of control. DeepSeek said that they would now conduct what they call red line analysis for any model demonstrating near frontier performance in certain domains. They wrote, " Open weight releases may not proceed unless the red line analysis concludes with an internally documented margin of safety."

For models that aren't released as open weights, DeepSeek expects to release them as managed services through their web app and API While the document is only 14 pages long, it describes a fairly thorough risk framework and most notably demonstrates a willingness to [00:03:00] hold back open weight models for safety reasons.

That would be a fairly big hit for DeepSeek's standing in the market as most US enterprises aren't particularly comfortable trusting hosted services provided by the Chinese labs The report reinforced arguments that we've been hearing over the past year from open source advocates, with DeepSeek writing, open weight release accelerates academic research, drives economic innovation, increases transparency by allowing external parties to inspect and verify model behavior, allows data to remain under local governance where deployment is on-premise, and complements closed systems with customizable defenses that reduce dependence on any single point of failure.

These are the reasons we release model weights, and they also explain why the question is rarely whether to release, but through which channel and on what terms. The purpose of this framework is to manage the risks of open weight release while preserving these benefits, rather than to treat openness itself as the risk."

The report also took a fairly nuanced view on dual-use capabilities like cybersecurity and biological research, commenting, " "We We adopt the term dual-use deliberately. Capabilities such as autonomy and cyber operations are [00:04:00] simultaneously sources of potential severe harm and sources of substantial public benefit.

A governance framework that treats them as purely hazardous would neither describe them accurately nor support proportionate decisions."

The details I've given you are actually only scratching the surface of the report, which is worth a full read if you're particularly interested in AI policy but in broad strokes it adds some evidence to the idea that Chinese labs aren't just throwing caution to the wind and pushing highly capable models into the world with little regard for safety

DeepSeek, at least on the surface, is demonstrating a deep and considered view that weighs the risks and benefits of continuing to release open models

Moving back to the US for some fundraising news, Cognition has closed a new round of funding valuing the agent lab at a cool seventy-eight billion dollars

The round raised $3 billion and ends what has been a banner year for cognition as agentic coding became the hottest category in AI startup land. One could argue it's kind of the only category, in fact. Although that, of course, would be overstating it just a bit. Now, SpaceX establishing a $60 billion price tag for Cursor over the summer led many VCs to wonder if they'd been undervaluing their closest competitor

[00:05:00] In fact, it has been reported, although also denied, that Cognition turned down an acquisition offer from SpaceX because they thought the company was more valuable as an independent entity

That bet seems to be paying off with Cognition raising three rounds this year and tripling their valuation in the process Revenue is also heading in the right direction, growing from a nine hundred million dollar run rate in September to one point four billion as of this month

Cognition said that the cybersecurity environment is now driving a lot of their business, writing, " Approximately twenty percent of Devon sessions now involve security work, and Devon security scans have grown five X in the past two months." They're also promoting their product as having tangible ROI, boasting that Citi has achieved a thirty percent reduction in tech vendor spend, a twenty X return on what they put into it

While some categories of AI startup are starting to look a bit soft, there's certainly no such concern for coding agents investor at Avenir, Andrew Sugrue said, " We think it's the largest market of AI. It's the fastest growing one, and we think it's the best positioned team to take advantage of it."

One company that is reportedly not doing as well in fundraising is OpenAI The latest negative press for the company comes in the [00:06:00] form of rumors of a revenue slump . The Wall Street Journal reports OpenAI is falling behind internal targets it set for fourth quarter revenue, ratcheting up pressure to improve its finances ahead of a potential public listing Sources told The Journal that annualized revenue has been stuck at fifty billion dollars since the end of September, blaming a, quote, "lackluster debut for GPT 6.2."

That's around twenty percent less than their internal target for the final three months of the year. An An OpenAI spokesperson claimed the rumors weren't all that meaningful, commenting, " "We're We're still in the very early stages of realizing the economic potential of this technology. our advertising business is scaling rapidly, and we're unlocking significant new commercial opportunities in areas like cybersecurity."

The The Wall Street Journal included a chart that showed relative market share for business customers between OpenAI and Anthropic. It showed that OpenAI briefly reached 50% in September following the release of GPT-6 Astra. However, the market share quickly eroded and currently stands at between 30 and 35%.

Notably, and as always, I think these charts should come with a massive asterisk. The journal used data from Open Router, which while very valuable, only accounts for a tiny fraction of [00:07:00] overall market spend and skews heavily towards coding teams buying a la carte tokens rather than enterprise contracts

Still, some think that this seesaw dynamic between OpenAI and Anthropic is key to understanding this market Prins wrote, " Anthropic's revenue flatlined this past summer because people switched to GPT 5.5 and GPT 5 6 Sole. OpenAI's revenue flatlined this fall because people switched to Opus 5.5.

If you think any of this matters to the AI investment thesis, you are missing the forest for the trees."



I will say that while I don't necessarily think that OpenAI's PR troubles are behind them or have even crescendoed

This does all kind of feel like setup for the next inevitable moment

Where OpenAI reclaims the narrative lead Think about how many stories that sounded like this or even much worse were coming out about Google. but all it took was an increase in pace in the releases and a particularly good one with Gemini 4 Neon to not only get Google right back in the conversation

But to actually almost give them more narrative juice because of how bad the press was before



in other words, if you're viewing this strictly from a media cycle perspective While this [00:08:00] stinks and probably isn't fun if you're in OpenAI right now, it's just setting up the narrative comeback arc



Next up, a deal that didn't happen. The Tesla annual general meeting has passed by without a SpaceX merger deal being presented to shareholders. Earlier this week, The Wall Street Journal reported that two Musk companies were close to a deal and aiming to present it to shareholders at Thursday's meeting.

However, during the meeting, Tesla board chair Robyn Denholm said, " While we are making progress, we have not yet reached an agreement, and we cannot guarantee that we will." Denholm added, " My fellow hardworking committee members and I are very focused on what is best for Tesla shareholders and for the company's long-term success."

That could be reflective of reports that some involved with the deal believe a twenty percent premium will be required to get approval from Tesla shareholders. The The rest of the meeting touched on the next big project for Tesla, none of which featured new vehicles. The slogan Amazing Abundance was plastered all over the venue, and Elon Musk discussed Project Crystal Sun, a plan to expand solar production to a hundred gigawatts a year.

The other big initiative is the Optimus robot, which Elon hopes to have in full production by the fourth quarter of next year. He predicted the robot business could [00:09:00] grow to represent eighty percent of the company's revenue, adding, " "I I think this is also fundamentally part of an amazing future because who would not want their own personal C-3PO or R2-D2?"

Reports suggest that the boards are still trying to close the deal by Christmas, but missing this opportunity to present a deal to shareholders suggests that timeline might be a little optimistic.

Another company relationship that seems like it's on the ups, is that between Meta and Apple. Meta CTO Andrew Bosworth says their feud with Apple is dying down as a result of their struggles to adjust to the AI era.



in an interview with Bloomberg's Mark Gurman, Bosworth said the animosity is, quote, "thawing day by day



There are all sorts of dimensions to this view that go back more than a decade

at core, it all comes down to Facebook being an app on the phone and Apple owning the phone Meaning they get to control Facebook's destiny in a way that Zuckerberg does not like. There's a lot more to it than that, and there's been a lot of different back and forth

And even coming into this fall, one would have assumed that the feud was alive and well but the occasion of the power turnover at Apple seems to have been seen as an opportunity to turn a new leaf



when Meta released Muse Spark Open one month after Apple unveiled their [00:10:00] new line of Mac Studios, Mark Zuckerberg promoted Apple's new workstation and said that the two companies had worked together to make sure Meta's new model ran well on those computers

Bosworth now says, " "It It was a bit of a one-sided rivalry. We always admired Apple and were disappointed that it was kind of challenging to partner with them. They were at their apex. They didn't have to partner with anybody." So they kind of did what they wanted to do

All pretense of not liking Apple is certainly over at Meta, with Bosworth adding, " We love Apple. I use Apple products and I'm rooting for them, and I think that's a great American company right there. I have a lot of friends there as well."

Of course, the underlying cause of the shift could also be that Apple could really use some helpsorting out their AI strategy. It's now been two and a half years since Apple Intelligence was first announced, and AI Siri is still a complete disappointment. Bosworth didn't go all the way to tease a Muse-powered Siri But it certainly seems more likely than before that we could see an Apple-Meta partnership



and given that we've now seen Meta move more aggressively into the hardware space with things like their Ray-Bans and more recently their device for Muse, could we see the comeback of a Meta phone?

When asked about a [00:11:00] smartphone-style device with a larger screen, Bosworth said, "I'd consider it." He said the hardware vision right now is a, constellation, his word, of devices with Muse as the central focus. " It's Muse at the center, and then you should engage with your Muse in the way that's convenient to you.

It's not going to be one thing anymore because everyone's different and everyone wants different things."

Could be some interesting tie-ups ahead and more strange bedfellows to come. for now, however, that is gonna do it for the headlines.

Welcome back to the AI Daily Brief. today we are doing some important catch-ups on two key stories. the first being all these concerns, many of which have been presented in

Aggressively vague language. And the second, of course, being what we heard and learned, if anything from the grilling of Jensen Huang [00:14:00] on Capitol Hill yesterday first off, more details are emerging about Wednesday's NSA cryptography warning

And in short, while it is something to care about

And a reason to rally the troops for the next phase It certainly is the case that the crisis isn't as massive as some had feared. You might remember that on Wednesday, December 2nd, the NSA issued an advisory bulletin directing organizations to transition to post-quantum cryptography as soon as possible They cited recent disclosures from multiple AI labs which, quote, " "Impact Impact the security of some cryptographic systems currently in use."

I covered the initial wave of panic on yesterday's show, but the Financial Times has published some comments from anonymous sources that gives a bit more context. The FT writes, " The findings did not compromise RSA 2048 encryption, the main standard used to secure websites, online banking, 

email and tools used to securely access the internet."

That came from two sources that were familiar with the disclosures. Those sources also confirmed that the advisory had nothing to do with Anthropic's Monday announcement, which most cryptography experts had already suggested

[00:15:00] The Times also printed that tech companies are urging the government to clarify the threat and provide further details to calm fears During the initial wave of discourse, many suggested that the NSA should specifically name the affected cryptographic schemes to quell fears



indeed, in the cold light of day on Thursday morning, many criticized Cloudflare CEO Matthew Prince for fanning the flames of panic. He has deleted several of his concerning 3:00 AM posts, including a comment that things are worse than breaking RSA 2048 encryption After spreading the doomsday message overnight, many were surprised that Cloudflare's response was merely to speed up their quantum migration timeline from twenty twenty-nine to twenty twenty-seven

Alex Fatif wrote, " Wait, that is the urgent morning update that Matthew Prince teased at 3:00 AM after telling people to assume all RSA and elliptic curve is affected? I just read Cloudflare's new Project Quantum Leap post, and I called it two hours ago. They're using that fear to pull everyone straight onto their own stack.

There are zero new cryptographic details in it. it repeats CISA's line that recent advances, quote, ' 'Do Do not present an immediate and widespread threat.' It admits [00:16:00] replacing internet systems, quote, 'Could take years,' and sets Cloudflare's own deadline for post-quantum cryptographic authentication at Q2 2027 and full internal migration by the end of 2027.

And then comes a dedicated section called 'How you can use Cloudflare to make the post-quantum transition' that pitches companies on putting unprepared origin servers behind Cloudflare Tunnel, putting their corporate network on Cloudflare One

Moving SSH behind Cloudflare access and using Cloudflare's new Q1 2027 certificate authority. Nine hours ago, it was 3:00 AM cryptic riddles about not holding crypto. At noon, it's an enterprise and zero trust onboarding brochure



now now certainly I don't think that most people have any issue With a company promoting its services and saying, "Hey, this thing that's coming makes the need for those services even more pertinent," it's the combination with the extremely cryptic

And frankly, fear-fanning posts of the CEO that has people annoyed



But But hey, it worked. Cloudflare stock was up 13% on the day

Still providing more evidence that this should be seen as a call to arms rather than an emergency. Google VP of Security, Heather Adkins, announced on Thursday, we've been [00:17:00] championing this transition since 2015, and we accelerated our timeline to 2029."

They announced that Chrome will stop trusting keys that use two hundred and fifty-six bit elliptic curve cryptography in three months' time, which gives us a pretty good indication of which cryptography scheme is affected

Overall, the longer this story goes on

The more it feels like the next dimension of what we got with the announcement of Project Glasswing back in the spring Remember, when Anthropic announced Project Glasswing, they said that their new models had reached a certain level of capability when it came to cybersecurity issues, where they needed a mass movement to get people to offensively close vulnerabilities before the models were released more broadly

So far as I can tell, all of this amounts to the fact that this newer generation of models has driven that even further And then it's not just bugs in the code that people need to be working on, but more fundamental changes to the way that they secure their systems in general

And it seems to be the case if that was a three-year plan, maybe it should now be a one-year plan All of that is important and something that should get wide coverage It is not, however

something which suggests that people should run out and buy guns and gold and bury them in their backyard, as a lot of the tone of the [00:18:00] coverage has been



one sub-story, however, is that in the cryptocurrency space, fears are still running hot

For most entities, a viable cryptographic attack means losing customer data or having critical systems go down. for crypto owners, particularly those that are over-invested in the asset class, a viable cryptographic attack could destroy their net worth

Plenty of influential people announced that they'd sold sizable portions of their Bitcoin, largely due to the uncertainty rather than any clear knowledge that this revelation would destroy the asset class Others put out a rallying cry. Justin Drake, a developer who works on Bitcoin security, wrote, " Dear blockchain industry, we are in cryptographic war mode.

We shall survive. We shall thrive. Do not panic. Do not rush. A small percentage of us must act, and we will with focus and urgency." His assumption is that the elliptic curve cryptographic keys that secure Bitcoin wallets are no longer unconditionally safe However, his belief is that the NSA warning probably implies an attack on those keys is now cheaper than previously believed, rather than all of a sudden trivial.

His advice was that anyone holding less than ten million dollars doesn't need to freak [00:19:00] out, as it's unlikely an attack of their wallets is economically viable. For custodians holding other people's money, He suggested moving funds to wallets that have never transacted. Known cryptographic attacks rely on deriving a private key from a public key, which is broadcast during a transaction. so this method should boost protection against attacks This is, by the way, exactly what Coinbase has been doing for some time now.

CEO Brian Armstrong posted a note he sent his team stating, " A sense of urgency is healthy, and I appreciate the NSA encouraging every organization to get ready. Fortunately, we've been preparing for years at Coinbase for a world where we may need to upgrade to post-quantum cryptography.

Those system upgrades are already well underway." He noted that their custody setup is already quantum resistant because they don't disclose their public keys. They will continue adding further safeguards

But Armstrong said, " There is no immediate threat, and Coinbase and cryptocurrency are safe. But we don't expect everyone to understand the nuance and implications of these announcements, and it's imperative we do everything in our power to maximize customer trust and combat fear, uncertainty, and doubt.

It's also possible that additional discoveries will be made in the future that shorten the timeline even [00:20:00] further. Therefore, I've decided to call a code red to accelerate our work delivering post-quantum protections. For Coinbase, a code red means that quantum hardening is the top priority, and anyone working on it can demand all necessary resources Armstrong said this was only a short-term sprint, but that they would continue working to be prepared for future AI advancements.

Binance had a similar outlook, writing in a statement: " Over the past twenty-four hours, new warnings across the tech sector have sparked urgent conversations about encryption and the timeline for post-quantum cryptography."

Here's where things actually stand and what we're doing about it. There is no public evidence that the cryptographic algorithms securing Bitcoin or other major blockchains have been broken. Your funds on Binance and on-chain remain safe. No action is required. Still, they continued, " "We We don't wait for theoretical risks to become operational ones," and listed several steps that are already underway, including engaging with experts and government sources, reviewing cryptographic dependencies across their platforms, and coordinating with cryptocurrency projects to update their blockchains

Largely, the warning was for customers to be extremely cautious of phishing attacks during this moment, explaining that they would never ask customers to [00:21:00] migrate to a quantum safe wallet or upgrade their encryption. They concluded, " Cryptographic transitions have happened before. The industry adapts by working together early, and we're ready to do our part."

Even for those of you who never pay attention to crypto at all, this might be the rare area Where since they have even more of an incentive to get out ahead of this problem

What these companies do over the next several months might provide some useful templates for other types of companies

that can learn from their learnings and move even farther faster

Now, the second big update that we needed to do was around the Jensen Huang Nvidia scandal

Huang has concluded his time in Washington, at least for now, with a public hearing in front of the Senate Banking Committee. And yet many questions remain unanswered. Huang was grilled for several hours on Thursday

which represents the first time we've heard the details of the scandal directly from the CEO. However, anyone who turned into the hearing looking for a major bombshell or a smoking gun came away empty-handed for those of you who don't spend much time watching these things

Congressional hearings are not necessarily known for their quality Many lawmakers are more interested in using their allotted time to generate a viral [00:22:00] clip than they are in actually getting to the heart of the matter.

Still, this one seemed particularly bad on that show trial kind of dimension

Plenty of senators were still pronouncing the company's name as Nvidia. And during what was supposed to be an impactful line of questioning, Senator Elizabeth Warren accused Jensen of having knowledge that Megaspeed's biggest customer was Ali Abha

The point, of course, is not to dunk on the senators for misspeaking But for those who view this as the most important national security scandal in decades

Not being fully across your brief such that you can pronounce the names of the companies involved isn't a particularly encouraging sign



indeed indeed many felt that the most pressing issue for lawmakers was social media impressions. tech journalist Kylie Robison wrote, " I am not well-informed on the history of Senate hearings, though

I've watched many as a reporter. Have they always been such unserious clip farming campaigns? Was there a shift at some point? Like did the TikTokification of our government happen overnight?"



Steve Steve Howe from Silicon Data commented, " "Watching Watching congressional hearings is like watching keyboard warriors argue on X without the keyboards."

The problem with this is not just that it's annoying



and we here at the AI Daily Brief strive [00:23:00] to live in the real world, which unfortunately means recognizing that just like politicians need to fundraise, they also need those social media impressions as well, even if we wished it weren't so The issue 

is that their time with Jensen is zero sum and limited. If you use four of your five minutes to try to get a gotcha, that means you only have one of your five minutes to try to get real answers And of course, the answers shouldn't just be the one that these senators want, but should be the ones that the public is owed

To give one example

And not to call out Senator Also Brooks specifically because she certainly wasn't the only one. Her line of questioning about Nvidia changing their reporting around sales to Singapore completely missed the mark This was a critical part of the scandal, with Nvidia reporting twenty-two percent of their sales into Singapore in Q2 of 2025.

The following quarter, they changed their reporting standards to list sales by a company's headquarters instead of where the chips were sent. Many believe this was done deliberately to obscure the volume of chip smuggling moving through Singapore The important question to get on the record was why Nvidia changed this reporting standard in the quarter after Alice Huang was [00:24:00] questioned by authorities in Singapore.

Instead, Alsobrooks treated it as an issue of shareholder disclosure

That allowed Jensen to dodge the question, responding that Singapore is a billing and procurement entities hub and implying that the change provided more accurate information to shareholders. Again, it was not just Alsobrooks who missed the point of the line of questioning prepared by her staff. and to her credit, at least she was trying to ask something substantive But overall, it seemed like most lawmakers were primarily interested in being seen as being tough and grilling Jensen

To the extent that we learned anything It was the confirmation that NVIDIA's compliance practices were not up to scratch Jensen acknowledged, for the first time publicly, by the way, that NVIDIA chips have made their way to China, stating, " Regretfully, I do believe that computers are being smuggled with our chips in it."

However, he blamed Nvidia's customers in a complicated supply chain, adding, " Along the path, there are sources of leakages." Jensen testified that it wasn't feasible to track the chips all the way to their destination. He said, " It is nearly impossible for a chip company to understand the end users several, several layers down the supply chain."

Knowing [00:25:00] the end user of an end user of an end user continues to be difficult Still, when Senator McCormick asked if Jensen was aware of Nvidia chips being used by the Chinese military, he had a slightly different response, commenting, " I believe we are aware of our customers' customers' customers." As for the Chinese spy angle, Jensen testified that he wasn't aware that Alice Huang was a Chinese spy and hadn't even considered the possibility.

He said he received legal advice that he wasn't required to disclose the relationship to the US government despite having a security clearance to receive classified information. And when asked if he had security clearance, Jensen responded that he wasn't sure This was the primary focus of the hearing, but at the end of the day, there wasn't much there.

Arguably, the larger bombshell came from Nvidia General Counsel Tim Teter, who testified behind closed doors on Wednesday



He told lawmakers that Jensen had proposed the company hire Alice Huang as a government liaison for the CCP, a suggestion that Teeter said was not a good idea Jensen's definitive statement on the chip smuggling was, " It is my belief that Nvidia has not sold restricted chips to any customer it believed was diverting or would divert chips to China.

Diversion [00:26:00] is not acceptable and will not be tolerated. I did not believe MegaSpeed was diverting chips to China."

Now, of course, none of this is to say that Jensen should be taken at his word, and he may have stepped in a few very large holes along the way I've I've so far shared the broad criticism of the show trial nature coming from the senators But it's not like Jensen here showed up with a bunch of candor and a willingness to really engage.

In fact, lawmakers were visibly frustrated by the lack of candor, with Senator Pete Ricketts fuming, " You couldn't recall disclosing your relationship to federal security officials or even your security clearance level. You claim not to know that the Chinese military uses NVIDIA chips.

You claim to be unaware that Chinese intelligence was targeting your technology. You spent years telling us about China's chip industry and why it needs NVIDIA's technology. Yet when it comes to threats posed by Communist China, you seem to know remarkably little.

You don't have credibility here. I don't believe a single word that you say."

To To be clear, although that hearing is over, it certainly doesn't mean that Jensen is out of hot water



as to the question of whether there would be any actual charges levied at Jensen or Nvidia, it's difficult to find an obvious answer



many many pointed [00:27:00] to the line of questioning from Senator John Kennedy as the toughest of the day He grilled Jensen about his affair with Alice Huang and being ignorant of her presumed links to the Chinese government. At the height of his questioning, Kennedy asked, " You're this naive?

Do you think Elvis is still alive? Do you think you can land on the sun if you go at night?"

Perfect for a social media clip. And certainly Kennedy's questions tend to be the funniest of this genre

But to be clear, it got very little on the actual record from Jensen Summing up, journalist David Morris wrote, " This was absolutely not a masterful cross-examination. The entire hearing was primarily outrage theater that Huang had made himself extremely vulnerable to. The substance will take a lot more time and work."



arguably, mispronunciation aside, Senator Elizabeth Warren was more successful in pinning Jensen down. her line of questioning went to export paperwork lodged with the Commerce Department and whether Jensen knowingly misled the government. Warren threatened to publicly release the documents and alleged that Jensen breached scores of export control laws and securities laws

Once the dust settled, Warren told reporters that Jensen, quote, demonstrably lied to Congress. That is a felony."

[00:28:00] Still, if after all of this, all Congress ends up with is perjury charges rather than export control violations, it will certainly feel like this was more than a bit performative

Thomas Massie, the exiting GOP congressman who has clearly stopped caring about putting up appearances

Kind of gave the game away. In a walk and talk interview with TMZ outside the Capitol, he said, " "It's It's all overblown. You can buy some of these chips for your gaming system. China's gonna make this stuff on their own. I think it's all about nothing. I'm not kidding you. You can't ban math.

Our best open models come from China At that point, the flabbergasted journalist asked, " AI can kill us all, right?" Chuckling, Massey responded, " No, that's what some of the AI CEOs want you to think so that you can't have it at your house. It's all about trying to maintain power among a limited set of people.

This is not about some export scandal." Asked if he cares about the Jensen hearing, Massey said, " I care. I think people are wasting a lot of time on it." At that point in the interview, Massey noted that he spent six years at the MIT AI lab, so knows his stuff. He concluded, " People are trying to treat AI like nuclear energy, that it's something only government should use and that it could kill us all or do wonderful things for us all, but the government's gotta [00:29:00] control it.

AI is more like fire. Can fire burn your house down? Sure. Should we keep people from putting it in their fireplaces? No. It's not about keeping it from China. It's about keeping it from you

Still, after all was said and done, the single sentence that I think sums this all up more than anything else comes from China hawk Chris McGuire, who sits on the Council on Foreign Relations

He said, simply put that after the hearing today, it was, quote, "Astounding that we still don't have answers on how many Nvidia chips went to Megaspeed."

And indeed, that is the level of basic information that did not get addressed during this hearing

Now speaking of hearings, it seems like Commerce Secretary Howard Lutnick will testify in an open hearing later this month. For many, getting to the bottom of why the Commerce Department didn't crack down on chip smuggling is an even bigger scandal than Nvidia's conduct. There's an argument that Nvidia has only used the loopholes provided by the Commerce Department which if that's the case, it is the policies of the Commerce Department that are worthy of intense scrutiny.



throughout the week, Senator Lutnick has flip-flopped on whether he would willingly give testimony. He [00:30:00] was originally going to appear voluntarily at a hearing scheduled for next week, but he pulled out earlier in this week This led to Senator Tim Scott calling him out in public on Tuesday night and threatening to compel his testimony



on on Wednesday, Axios reported that Lutnick had struck a deal with Scott and would testify behind closed doors, leading to intense scrutiny Senator Elizabeth Warren, who will take over from Senator Scott as the chair of the Banking Committee in January, told the press, " He can do it now in December or he can do it in January."

On Wednesday night, Lutnick cracked, declaring in an X post, " You guys want a public hearing? I have nothing to hide. See you on the 17th. LFG."

Senator Thom Tillis wants to eliminate any doubt. At the beginning of Jensen's hearing, he interjected to propose a subpoena vote stating, " Since Mr. Lutnick posted last night that he's in an LFG mood to come and meet with us I'd like to eliminate the speculation among the press as to whether or not he will show up.

Committee Chair Tim Scott elected not to take that vote, declaring it unnecessary, but was clear that he wouldn't tolerate Lutnick skipping out on his appearance

Finally, President Trump is trying to get this all over and done with. In a mid-hearing social media post, he [00:31:00] wrote, " Congress should do its work thoughtfully and tough, But if nothing is found, it should be ended. Jensen should be allowed to focus on growing Nvidia, and they should continue to dominate China and everyone else in what has become the single most important weapon in the world today, a chip."

Separately, in an interview with The New York Times, Trump said he's open to investigations. Quote, " I feel the Republicans should do whatever they want to do to feel comfortable. I want the total truth to come out. Whatever the truth may be, I want that to come out."

Still, the Times noted that he's still standing by Jensen, but reserving the right to pull support as new information emerges

So So there you go

To the extent that there is any takeaway, it's that we are now officially living life at 11

And media opportunitism, and outrage theater

Cloud chasing through being appalled, all of those are turned up to about a 20

Unequivocally, there is plenty to be outraged about

And based on the little that we've learned so far when it comes to this cryptography issue, there is work to be done



but the disposition with which we engage in all of that does matter. so hopefully we can all turn it down just a little bit. For now, though, that is gonna do it for today's AI Daily Brief. Appreciate you listening or watching as always, and [00:32:00] until next time, peace 

​
