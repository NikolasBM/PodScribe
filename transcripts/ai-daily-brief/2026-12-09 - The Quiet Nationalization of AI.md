---
podcast: "ai-daily-brief"
podcast_title: "The AI Daily Brief"
title: "The Quiet Nationalization of AI"
date: 2026-12-09
url: "https://aidailybrief.ai/e/2026-12-09"
guid: "https://aidailybrief.ai/e/2026-12-09"
host: "Nathaniel Whittemore"
format: "news-analysis"
level: 1
length: "00:23:00"
categories: ["policy", "models", "safety-security", "design"]
featured: ["Anthropic", "OpenAI", "Nano Banana", "Meta Muse", "Claude"]
mentioned: ["GPT-6"]
transcript_source: "publisher"
---

# The Quiet Nationalization of AI

[00:00:00] AI is evolving quickly, and it's not just the models. The relationship between the big labs and the government is increasingly in focus as reports about just how involved in decision-making the NSA has been over the past several months start to come out. 

in this episode, we're talking about the shifting Overton window

on the lab's relationship with the intelligence agencies specifically and the government more broadly

The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI. All right, friends, quick announcements before we dive in. First of all, thank you to today's sponsors, KPMG, Base44, Superintelligent, and Blitzy. To get an ad-free version of the show, go to patreon.com/aidailybrief, or you can subscribe on Apple Podcasts. And if you wanna learn more about sponsoring the show, send us a note at sponsors@aidailybrief.ai. Big thanks again to all of you who have filled out the year-end listener survey so far.

and for those of you who haven't, I will continue to ask for that two to three minutes to get that in. You can find it on the website aidailybrief.ai.

Welcome We kick off today with a story that easily could be a main and which I definitely think you should spend as [00:01:00] much time on as you have. Google is pushing the state-of-the-art for image models forward again with the release of NanoBanana 3. Now, each iteration of NanoBanana has been a big breakthrough for the category.

The original version was one of the first that didn't mangle text, and it was also the first image model that integrated a reasoning LLM, which enabled extremely strong instruction following. NanoBanana 2 was in some ways even more significant. Although it didn't necessarily make huge changes in the quality of the image generation, it introduced the ability to edit images so that they didn't need to rely on some lucky one shot.

It's what inspired me to start talking about an unlock score or unlock index as a way to think about new models, not in terms of traditional benchmarks, but in terms of how many new use cases they open up In many ways, it feels like NanoBanana 3 builds on the promise of NanoBanana 2 in that specific way, introducing precision editing that gives users fine-grained control over each element of their image

The model is capable of isolating each object and background layer in a scene and editing them independently. Google showed off this feature using a busy image of a frog prince surrounded by different objects. The frog's skin is [00:02:00] isolated, allowing the color to be changed without affecting anything else in the scene



Objects can also be rearranged with a simple click and drag

The model can also split a scene into multiple layers, which allows users to work on backgrounds and objects as isolated elements

In addition, users can select fonts by name and colors by hex code to really dial in the look they're going for



you can even type in text boxes that wrap around objects in a scene for an extra level of control

Valentine Gabora, a research scientist from DeepMind, gave us a peek under the hood to show us how the new model works. It's capable of performing a ton of computer vision tasks to isolate objects, detect depth, and create 3D meshes to build a detailed understanding of an image before editing

Alongside just the new editing features, pure image generation has also seen some updates. Early testers found it produced fewer artifacts and was more reliable across multi-turn edits and had more consistent characters The result is, in short, the first image model that feels like a fully featured professional image editing tool

And to that end, Google has also relaunched their image editor, which wraps a UX around the model to give a Photoshop-style experience



next [00:03:00] up, we have another new model release. Meta has released a new version of their smaller efficient model, Muse Ember 1.1. When the original version of Ember was released last month, it became arguably the best model in its class.

It delivered similar performance to Haiku 5.5 at roughly one-third the cost and outclassed GPT-6 Luna on both cost and performance

With Ember 1.1, Meta has improved model performance while slashing costs another 40%. The new version scores 41 on the Artificial Analysis Intelligence Index, which is a six-point jump and puts Ember four points ahead of Haiku 5.5 and just behind GLM 5.4 Cost per task for the benchmark run was just eight cents per task compared to 14 for the original version.



making GPT-6 Luna roughly twice as expensive. Haiku 5 five times the cost, and DeepSeek V4-1 Flash 7.5 times as expensive

Ember 1.1 also gained six points on the AI Coding Agent Index And has basically single-handedly boosted the low end of the Pareto cost efficiency curve

Early testing also seemed to support the benchmarks. There were a bunch of really nice render tests that were reminiscent of Fable 5's [00:04:00] performance around six months ago, and while obviously that's grading on a curve, getting that level of performance from a small model is pretty impressive Those who tested it on real-world coding were also enthusiastic, noting it slots in nicely as a cheap, fast model for sub-agents in a multi-agent setup

Realistically though, this model is about one thing, which is making the Muse agent more efficient to serve at scale



overall, given this upgrade is coming just four weeks after the initial release I think what a lot of folks are actually excited about is what it means for the pace of meta AI in general



jumping over to Washington now, the DOJ has filed new chip smuggling charges against the Chinese executive with ties to Megaspeed

The original charges were brought in March and related to a scheme to smuggle Blackwell chips into China in relabeled Supermicro servers

The newly accused executive, Sam Hsiao, is alleged to have used his companies as a front to conceal GPU orders placed on behalf of Megaspeed in twenty twenty-five

In total, Xiao and two previously charged conspirators are alleged to have conspired to import around two and a half billion dollars worth of servers containing NVIDIA chips into China. Commerce Secretary Howard Lutnick, who has been heavily criticized for his perceived [00:05:00] failure to enforce export controls, was very excited to use the phrase criminal charges as many times as he possibly could



in reporting the indictment

The new indictment suggests a broader network of Chinese chip smuggling with Super Micro and Megaspeed implicated in the same criminal conspiracy. That said, so far, no NVIDIA employees or executives have been implicated, nor have any Megaspeed employees or executives, including alleged Chinese spy Alice Huang

Separately, the New York Times reports that multiple executives at Megaspeed were in contact with China's top intelligence agency. Although at this point it's not clear whether they were actual intelligence assets or merely normal citizens compelled to cooperate with the intelligence agency under Chinese law but given the political resonance of this particular topic and investigation, I do not think we've heard the last of it, and we probably will 

get clarity on exactly that point before all is said and done

Indeed, the mood in Washington on these topics is pretty clear. A set of new export control bills are set to pass all having been added to the must-pass National Defense Authorization Act in the House. The first bill is the AI Overwatch Act, which requires the Commerce Department to send Congress a copy of any license to export [00:06:00] chips to China fifteen days in advance of approval, and also orders Commerce to deny all licenses for Blackwell or Vera Rubin chips.

The MATCH Act gives US allies a hundred and fifty days to match US export controls on advanced chip fabs. Otherwise, the US will apply its rules to their international suppliers. The bill also introduces a license to service equipment already deployed in China, and the clear intention seems to be to prevent Dutch toolmaker ASML from providing new equipment and support to Chinese companies Finally, the Chip Security Act gives the Commerce Department one year to implement rules that require verification of chip locations to ensure they haven't been smuggled to countries of concern.

Compliance can be carried out through on-site visits or firmware-based geolocation. Nvidia has already flagged that they're willing to enforce geolocation on all foreign companies in advance of the bill

Now, in prior months, NVIDIA lobbied against these bills. in particular, they said the definitions in the Overwatch Act were overly broad and could hit chips intended for use in gaming machines and workstations. But as you might imagine, their objections have fallen silent in recent weeks for fairly obvious reasons



For now, though, that is gonna do [00:07:00] it for the headlines. Next up, the main episode If you're leading AI inside an enterprise, you already know that the gap right now isn't capability, but execution. That's why KPMG's You Can with AI is back with a new season featuring conversations with leaders like Serojia Chatterjee of Emma, May Habib of Writer, Ellery Fisher, and others focused on practical execution.

What's working, what's not, and what it actually takes to move from pilots to real scaled impact across strategy, data readiness, governance, workforce, and value. And of course, it's co-hosted by me, Nathaniel Whittemore. Go listen and subscribe at www.kpmg.us/aipodcasts. That's www.kpmg.us/aipodcasts. 

Believe it or not, recording this show is only the first step

After that, it has to get edited. Then the transcript has to turn into a summary. The summary has to turn into shareable cards. Those shareable cards have to turn into social posts, And then all that needs to become video clips on top of it

Welcome back to the AI Daily Brief

Back in February, after the Pentagon had declared Anthropic a supply chain risk, OpenAI CEO Sam Altman did an AMA



one of the surprising discussions he found was a fierce debate



about whether democratically elected governments or unelected private companies should have more power, obviously specifically in the context of AI

Sam wrote, " I think the question behind a lot of the questions, what happens if the government tries to nationalize OpenAI or other AI efforts? I obviously don't know. I've thought about it, of course. It has seemed to me for a long time it might be better if building AGI were a [00:11:00] government project, but it doesn't seem super likely on the current trajectory.

That said, I do think a close partnership between governments and the companies building the technology is super important."



The undercurrent of the stories in today's episode is not that that nationalization of AI is inevitable But it certainly looks a lot more likely to use Sam's phrase than it did back in February

First, while the AI-powered hacks have somewhat faded from the headlines, the attacks themselves haven't really slowed down

Just in the past few days, the State Department disclosed their payments tools were hacked

Australia Post, the national postal service, said a data breach exposed the personal data of five million citizens

JP Morgan Chase is currently denying rumors of a data breach containing the details of 38 million customers



and Bitcoiners are waging an information war against Cloudflare, spreading clearly false rumors of major vulnerability. this is in retaliation for Cloudflare CEO Matthew Prince's warnings of cryptographic breaks that sent the Bitcoin price tumbling

Cloudflare says that they're operating normally without disruption, but the rumors still caused the stock to fall 5% in overnight markets



We don't know [00:12:00] exactly how all of this is being interpreted by the people inside government

But given that from the outside it feels like a distinct acceleration in chaos



you have to think that some winds might be shifting

In the midst of the rising cyber threats, the White House has encouraged more information sharing and disclosure. The Information reports that the White House is encouraging companies to proactively report vulnerabilities and cyber incidents without fear of legal repercussions.

On a briefing call with reporters on Monday night

a senior official said the urgency is increasing given recent advances in AI models and the importance of coordination is in, quote, "even more stark relief." The official said the reference to legal repercussions referred to a law called the Cybersecurity Information Sharing Act, which is set to expire this week if it's not extended by Congress.

The law provides a liability shield to encourage disclosure of cyber incidents

Meanwhile, major banking CEOs and other business leaders have been invited to a White House roundtable later today hosted by the AI Task Force. Bloomberg reported that JP Morgan CEO Jamie Dimon and Goldman Sachs CEO David Solomon are expected to attend. Also on the guest list are the CEOs of IBM, [00:13:00] FedEx, and several major water, chemical, and utility companies

an official told Politico, " The purpose of this meeting is to continue building upon the coordination between private sector critical infrastructure leaders and the government and to discuss opportunities to improve existing efforts to harden our nation's critical infrastructure."

They added that the meeting has been planned for weeks, implying that it was not a response to the current state of cybersecurity

Still obviously with that current state it slightly changes the context of the meeting

And yet somehow, another record month for cyberattacks still feels like the second biggest story in cybersecurity. Over the weekend, Anthropic and OpenAI confirmed their internal models had discovered weaknesses in the cryptography that protects the internet which was disclosed to the government.

The companies co-signed the NSA's call to migrate to post-quantum cryptography without delay, but their joint statement included a pointed reference to the need to continue cryptographic research. The following day, Reuters published reports that the NSA was considering formal restrictions on cryptographic research within the AI labs, and that OpenAI, Anthropic, and Google had all complied with instructions to pause work on cryptography

[00:14:00] Since then, we've had several major updates in that story, beginning with a new policy from Anthropic

Users will no longer be allowed to use Claude to do cryptography work. More specifically, Anthropic has introduced new safeguards that prevent their models from conducting, quote, research aimed at finding new ways to break widely used cryptography, such as attacks on today's standard algorithms, their post-quantum replacements, or the design of secure communications protocols."



the new safeguards will cover Fable, Mythos, and Opus

Anthropic's responsible scaling officer, Sam McCandlish, posted, " AI's capabilities in math and cryptography are improving rapidly, and our safeguards need to keep pace. Our goal is to make Claude as hard as possible misuse while putting increasingly powerful AI in the hands of defenders.

These changes aren't intended to restrict defensive work, such as auditing cryptography code for bugs, replacing outdated cipher suites, and adding encryption to apps."

Now, it's difficult to read too much into this policy given Anthropic's enthusiastic approach for putting guardrails around their strongest models. It could simply be a precaution due to the current climate of fear

But some are treating this as further confirmation that [00:15:00] Anthropic's internal models have discovered some truly significant flaws in classical cryptography



others are outraged at what they perceive as functionally being a ban on doing math. Coin Center director Peter Van Valkenburgh commented, " We are witnessing a rapid attempt to consolidate and limit the number of people who can do advanced research into science that is essential to human flourishing.



it is being done by the manufacturers of computing tools at the behest of the US government, specifically the same folks who directed mass warrantless surveillance programs like PRISM. You can still use open models to do this work. You probably should.

Hopefully, open models reach the frontier so we can do this work in the open faster than the anointed experts at the co-opted labs do it."

Regarding the nature of the cryptographic vulnerability disclosed by the labs, The New York Times reported a ton of new details. They confirmed the rumor that elliptic curve cryptography, or ECC, was the subject of the vulnerability



it is a widely used cryptographic scheme that's used to secure everything from Bitcoin transactions to banking infrastructure to encrypted messaging protocols. Anthropic discovered the vulnerability in October, and OpenAI independently replicated the same result in November.

The Times [00:16:00] wrote, " It could not be determined how severe the new discovered weakness in elliptic curve cryptography is, but some of the people familiar with the matter said it was neither theoretical nor would it require quantum computers to mount an attack."

At this stage, the speculation is still that the attack makes ECC weaker than previously believed, but not trivial to break



the whole idea behind most modern cryptography is not math that's impossible it's math that is so difficult That it would require so many brute force resources to break it that it makes any attacks non-viable

It is possible then that what they found is something that doesn't undermine ECC conceptually, but would require a much stronger version to stay secure



then again, given all the pushes to move to post-quantum cryptography

which have entirely different schemes



it seems like the problem also could be more fundamental importantly, the Times also confirmed that the government has imposed new guidelines for cryptographic research within the labs. They wrote, " In recent weeks, the NSA reached out to OpenAI and Anthropic about their cryptographic research and asked them to ensure that any further work on the topic be tightly restricted to a small, dedicated team that coordinates closely with the spy [00:17:00] agency, a request that reflected the growing level of worry within the agency."

The article made reference to the idea that knowledge of how to attack encryption could be designated a national security secret, making disclosure a criminal offense under the Espionage Act and requiring a security clearance to work on the problem. In essence, this would be similar to how nuclear secrets are handled Responding to the story, the NSA said in a statement that they weren't trying to slow down work on cryptography.

Instead, they were trying to ensure that AI technology can be, in their words, developed at full speed with security at a time when, quote, " Foreign intelligence services are actively targeting their models, research, and people." The agency added, the NSA is not slowing down advances in technology contrary to reports.

Rather, the NSA is collaborating with the labs to ensure

we could collectively defend against the threat while simultaneously advancing research that improves national security

Glenn S. Gerstell, a former NSA general counsel from the Obama administration Does think that even if they wanted to, it would be difficult for the government to ban cryptography work, commenting, " I can't think of any easy path for the government to go to the private sector [00:18:00] and say, ' The facts you have discovered are now classified.'

Basically, the classification system is not designed to make investigations or discoveries by the private sector classified."



still I am perhaps less convinced than him



that that would remain the case forever, especially when you have the tacit or explicit agreement of the labs

As well as working with the NSA, the Frontier Labs seem to be meeting with other intelligence agencies as well. Bloomberg reports that both Anthropic and OpenAI have been meeting with the Office of the Director of National Intelligence, which is in charge of coordinating US intelligence agencies.



Sources that the labs are sharing concerns that the next two or three generations of AI models could break cryptography. The source added that the labs are currently weighing the benefits of public disclosure and transparency against the risks of providing a roadmap that could be used by attackers to exploit vulnerable systems.

The result has been less detail in their public statements and a siloing of certain research developments within the companies The article also confirmed that cryptographic research hasn't been halted entirely, at least at OpenAI. Instead, it's been cloistered within a small team away from the rest of the company

The Washington Post reports that the CIA is [00:19:00] also taking meetings with the major labs. They wrote: " The CIA is sharing some top-secret intelligence and analysis with leading US artificial intelligence companies, a significant shift in practice meant to help domestic firms maintain their lead over China in an area increasingly central to national security."

The briefings cover China's AI work, and the Post notes this breaks a longstanding policy that intelligence agencies do not provide foreign trade secrets to domestic companies to give them a competitive advantage. However, several formal officials have publicly advocated to end that policy regarding AI due to the technology's implications for national security There's also an element of turnabout being fair play, with officials pointing out that 

China's policy of state-sponsored IP theft that stretches back decades. The Post noted that they were unable to confirm which firms are participating and how much detailed intelligence the CIA is sharing

However, one source said that OpenAI, Anthropic, Google, Meta, and SpaceX were receiving the intel

Shashank Joshi, the Washington bureau chief of The Economist, wrote, " If this goes beyond defensive briefing and is intended to give competitive advantage to selected American companies, then it's a huge departure from [00:20:00] past practices by the US intelligence community. He noted a recent argument made by former deputy director of the CIA, David Cohen, in the pages of Foreign Affairs The piece was called The Case for Economic Espionage.

In the article, Cohen wrote, by abstaining from economic espionage, the United States has tilted the playing field against itself and magnified the Chinese threat. to right the balance, the United States should allow US intelligence agencies not only to collect commercial secrets from foreign companies, but also to deliver that intelligence where it could have the greatest impact, to the firms producing the frontier technologies that will be vital to US national security in the years to come."

The point of all of this 

is not to proclaim that some quasi-nationalization of AI is inevitable. But certainly, we are in a period where the Overton window on the general sense of how the government should relate to private industry is changing dramatically.



that was happening a little bit even outside of AI, where you had the current administration taking equity stakes in American companies

But obviously AI is where it's coming to biggest fruition



another example is of course the intervention of the White House



both President Trump and Vice President Vance [00:21:00] personally to get Jensen reinstated as CEO of NVIDIA

but it is this set of news around the coordination around cryptography



That suggests to me where the lines are going to get the most blurry

You have a setup right now where behind closed doors, without the public knowing it's going on



the US government is taking a major hand in the release schedule of new models. on top of that, they are now actively engaged in determining which types of research

the labs can and can't do



and who within the labs is allowed to do it On top of that, you 

now have reports of and public arguments for

government intelligence agencies sharing what they know with those private companies as a way to boost their status relative to their rivals

Now it may be That new times call for new thinking

And that the dogmas of the quiet past are inadequate to the stormy present. and this sort of blending or quasi-nationalization, or at least, deep collaboration, let's say, is completely inevitable and even desirable when it comes to a technology as powerful as AI



in that same post that I read at the beginning a-- Sam Altman wrote about how he was surprised that some people wouldn't prefer a democratically elected government to have more power than unelected private companies



but I think [00:22:00] the hesitation he was noting was less about wanting those private companies to stay powerful and more about people being equally uncomfortable

With the concentration of power this technology provides the government if they control it

All of this is why discussions like the one we were having around Dwarkesh's post about the labs releasing their models are so important



AI policy is very quickly going to become a referendum on power concentration and power allocation in modern society



it will and already is upending previous norms and mores of the relationship between the private and public sector

And since it feels like a lot more of that blending is inevitable, it's important given that we do live in a democracy, that we have a stake in that conversation. I will continue to share what I see on that front. For now, though, that is gonna do it for today's AI Daily Brief.

Appreciate you listening or watching as always, and until next time, peace. ​ 

[00:23:00]
