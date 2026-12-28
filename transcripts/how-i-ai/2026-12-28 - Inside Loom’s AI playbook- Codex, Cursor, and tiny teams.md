---
podcast: "how-i-ai"
podcast_title: "How I AI"
title: "Inside Loom’s AI playbook: Codex, Cursor, and tiny teams"
date: 2026-12-28
url: "https://podcasters.spotify.com/pod/show/pen-name/episodes/Inside-Looms-AI-playbook-Codex--Cursor--and-tiny-teams-e3ue458"
guid: "ceeaca99-8b01-47b4-b8df-56e33c56f789"
host: "Claire Vo"
format: "interview"
level: 2
length: "00:26:55"
categories: ["coding", "work", "design", "agents"]
featured: ["Figma", "Grok Build", "Cursor"]
mentioned: ["Claude", "Slack", "OpenAI Codex"]
transcript_source: "azure-asr"
transcribed_by: "MAI-Transcribe-2"
---

# Inside Loom’s AI playbook: Codex, Cursor, and tiny teams

**Claire Vo** [00:00:00] Everybody and their boss seems to think that with AI, you can completely recode your full app and it'll take no time and no people. Well, I regret to inform you, it's true. Today we have Zach and Rick from Loom, who were charged with taking their little two-person team and completely rebuilding their native Mac app. They did it, and they broke all the rules around where to use Figma, how to get feedback, and who was able to open PRs. I can't wait to share this episode with you. It's inspiring, fun, and super fast. Let's get to it.

[00:01:06] Rick, Zach, I am so excited to have you join How I AI. Welcome.

**Speaker 1** [00:01:33] Thanks.

**Speaker 2** [00:01:34] Yeah, thanks for having us.

**Claire Vo** [00:01:36] One of my favorite things about this moment in AI is not that we can write all this code so much faster, but that we can team a lot differently. Tell us how you all got to your little adventure and your experiments in this space.

**Speaker 1** [00:01:55] Back in April, I had joined the Loom team. I was coming over from Confluence, which is another Atlassian product, and so I was sort of fresh there, and I had a background in native mobile products. Zach had joined the Loom team from an acquisition, where he had previously worked on a native Mac recording project. So when we kind of both were in at the same time, I think, Zach, you were asking about when are we going to do a native app because we had just had an Electron app that was sort of serving, between Windows and Mac, and leadership sort of saw that as an opportunity. Why don't we just put Rick and Zach in a room, lock them in a room, see what they come up with kind of deal. We did get a PM join us, Abhinav Singh, who has been part of our little trio as well. But in general, it was really interesting because they gave us six weeks to come up with something compelling, like what convinced us to invest, right, in a Mac app?

[00:03:02] And I think it was only, it was like a first week or maybe 6 days, right, that Zach had gotten us back our first, DMG file where you could actually record to a loom. And I hadn't even put pen to paper on anything design-wise. So I was like, whoa, like this train is leaving the station, I need to catch up. And I even was like taking screenshots of what he had and dropping them in Figma, and then I would like be recreating them in Figma, and I'm like, I don't even know if this makes any sense to like, do I even need to do this or not? But yeah, that was kind of like the crash course of like how we kind of got started on this. Zach, anything to add or maybe anything you could say about why we were considering moving off of Electron to serve that app?

**Speaker 2** [00:03:52] Yeah, sure. I mean, I think, everyone's got their opinion on Electron, and it serves a purpose for a lot of apps, and it served us well, but our app was basically like 8 years old. We've had some redesigns, but it was just kind of feeling like it was time. I am like, I've been using Mac for like, I don't know, 20 years. so I was like, I have very strong opinions and I'm using it all day about how a Mac app should work. So I was always like, I wanted to push it for native, but I also didn't think that would ever get greenlit. You know, that's like, let's rewrite this app separately twice for two different platforms and we have a working app is like not easy to sell. But luckily, like, our leadership team was, could see the vision once we shared some ideas and gave us enough, time, and AI was really the only thing that would let us do it fast enough. If we were like, we'll have something to show in 18 months, it would have been a non-starter. So the fact that we could build, and I've always kind of been a product engineer, so I could just jump right in, like, we don't have to design it first. Let's just start building what we think it should work like, and then we'll go back and forth quickly, every day testing it and trying it out.

**Claire Vo** [00:04:59] How did you approach things from a software engineering perspective? What were there any tips or tricks that you found have made this sort of development, a little bit easier, especially in companies and teams of real scale?

**Speaker 2** [00:05:11] Something I do is build a lot of debug tools now that I would not have done prior to AI. So we're tweaking our camera settings now, and I didn't really like how the masking looked. That's like how you separate the foreground from the background. Claude built a whole debugging tool so we could tweak all these values live, and then I could just send it to Rick and say, hey, just twist these knobs until the camera looks good to you. so these kind of things have made it super easy to iterate on really small details that we otherwise probably would just not take the time to do.

**Claire Vo** [00:05:47] What I love about what you're showing is like, one, to tweak that thing as a software engineer, you would have to be like, what are all the like video image masking settings I need to understand in order to make a great mask? Challenge number one, like I don't even know what those things are. Challenge number two, you'd be sitting there being like, try this thing, try this thing, like compiling it over and over and over and then tweaking it, And then ultimately, like, it's not really your area, like your decision, right? You want Rick to make the decision of like, this feels like the right thing from a design perspective.

**Speaker 1** [00:06:25] I liked how Zach sent this to me, and then I was like changing the dials, and then I got them just right, and so I just took a screenshot of it, and I slacked it over to him. I was like, hey, this looks right. And he's like, I don't really want to punch all those in. why don't you, why don't, I was like, well, why don't you just have, why don't you just feed this screenshot to AI and tell it to do it? And then he said, why don't you just feed the screenshot to AI? I was like, that's a good point. I'm already, I'm already on here.

**Claire Vo** [00:06:54] I mean, okay, but I'll be, I'll be the architect. I'll take a step back. Why don't you add a button in here that kicks off a Grok build session, so you neither have to screenshot nor ask AI, you just click code this.

**Speaker 2** [00:07:13] Code this.

**Speaker 1** [00:07:13] I did. We needed Claire for this, Zach.

**Speaker 2** [00:07:16] I did end up adding, since I did end up adding a copy, so you can just copy and then replace these values, with the new ones and see what the diff is. So, yeah, we we've gone past that stage at least, but still have a way to go.

**Claire Vo** [00:07:29] How do you operationalize this like highly iterative, highly exploratory design process with engineering and product partners that are empowered to design through code?

**Speaker 2** [00:07:43] Yeah, I mean, it's been a challenge, and we're figuring it out now because we've had so many people contribute to the app. You know, it's kind of like one of my goals is to make it easy to contribute to the app because so many, like, you know, you download, if you download our Electron app and you try to go through the setup process, you're gonna, after like step 7, you're gonna be like, I'm forget it. So this is like download the Xcode project, open it, hit run, it works. So like making it easy to contribute. Then we've had PMs, we've had designers contribute. we've also had a lot of people drop like 50,000 line PRs, and we're like, that's we're not gonna merge that, you know. So we're trying to find that. Rick had a few of those in the early days. So we're like trying to find that balance of like, is this a prototype? Go nuts, who cares? Like, do whatever, just show how it works. And then, or is this going to production? We need to slim it down, you know, we need to focus on like something that's we can merge and actually review. So we've been trying to find that balance. A lot of times I'll start it off and then, you know, I'll just, Rick will open the PR and then he can tweak things, so he doesn't have to lock up a Figma and then say, change this corner radius or this font size or this color or like timing values for an animation.

[00:08:55] He can just go in there and do it and it just saves so much time having him be able to get in the code.

**Claire Vo** [00:09:01] Rick, maybe you can kind of like help clarify how are you and Abhinav and Zach like tactically getting aligned?

**Speaker 1** [00:09:09] Yeah, we did have one ritual meeting on Tuesdays just to kind of check in, stand up. I think, like, at that point, though, we were already greenlit on the project, and we had, like, two other engineers that were supporting. So, to be honest, it was more about, like, kind of getting a round table of what everyone was working on as it started becoming, like, more than we could Grok just back and forth. But in the first like two months, I would say we didn't have any anything of the sorts, and we were just in, we had just one Slack channel that was like a private one for just the builders, and we just iterated super tight there. But then we had an open Slack channel that was for anyone that was trying the app at Atlassian, and they could come in and give us feedback. That's also where we would drop like, hey, it's Thursday, we're releasing again, here's what's included, what do you think? And

**Claire Vo** [00:10:07] And Rick, how did you use Figma or Code as a source of truth or exploration for what the app actually is, was going to become? Like, how did your relationship to your assets change in your

**Speaker 1** [00:10:23] Yeah,

**Claire Vo** [00:10:24] art packs?

**Speaker 1** [00:10:24] Great, great question. It was really weird, like, upside down world for me, but, like, one that I, like, is more preferential to, like, kind of be documenting what we've done in Figma, because the thing is, not everyone was in this workflow, and especially, like, groups like marketing and stuff are like, "Hey, we need, like, that thing. Where can we find your Figma?" I'm like, so I have my main kind of file right here, just kind of organized like this, and I would start each flow, like the selection area, just by dropping like screenshots in here. When I wasn't sure about the nomenclature of like, this is an alert, okay, so I just basically attached, had to attach like the official Apple design system for it, and then I would go in and just type something like a button here to find out like how that is kind of put together. Maybe filter down to the Mac OS 26 one.

[00:11:25] Yeah, so then I would just kind of drop it in here, and then I would occasionally reference like, I don't know, something like this and just kind of copy the link and then go into what we shall all now be calling Grok build. Uh, I was gonna big- I'm trying to get used to that. That was

**Claire Vo** [00:11:44] Oh, they changed

**Speaker 1** [00:11:45] really

**Claire Vo** [00:11:45] the

**Speaker 1** [00:11:45] fur me

**Claire Vo** [00:11:45] name.

**Speaker 1** [00:11:46] off the other day.

**Claire Vo** [00:11:46] Sorry,

**Speaker 1** [00:11:46] Yeah.

**Claire Vo** [00:11:47] for those that are not hiped- you know, hip to be square, uh, Cursor is now regretfully known as Grok build.

**Speaker 1** [00:11:54] Yeah, yeah. I have a- I have just a weird pause. So, like, this is just a, like, a- a- a cycle that I'm iterating on right now, but I might come in here and say, can you reference this for the window on the side, whatever. I'm sorry, I'm kind of making a fake prompt right now, but it was just like a lot of that, and I would just be doing tons of stuff where I'm just like screenshoting and dragging those into my prompts.

**Claire Vo** [00:12:18] What I like about that is there's a lot of actual structure behind that design system that would be hard for you to communicate directly into an LLM, right? You'd have to like write out a bunch of stuff like, I need an alert, the headline needs to be this, the sub-headline needs to be that. I want the version with the icon, but I don't want the version with the action. And instead you can say like this component for, this part of the app, and then it gets that sort of like machine to machine communication can be very high fidelity, but you as a human can sort of like proxy it across. I think that's very powerful.

[00:13:19] I did, and I found it really eye-opening. That's givdirectly.org/howiai. I'm curious, were you using Figma for anything else that you found surprising on either end of the development process, like either before, Zach was coding stuff or even after?

**Speaker 1** [00:14:19] Yeah, I guess I ended up using a lot of this for like marketing assets and like explaining what the features were. Like we have this, this was one of the first things we did actually. Zach had kind of put out the initial DMG, and it was actually my manager, Stu Smith, who suggested, I just- I like it, but I want to be able to have my little camera bubble, like, kind of like sit into like a specific quadrant, and so Zach had an initial thing, and then I kind of mocked this up to show like what they should be. So I kind of see Figma as like a reflecting surface, you know, sometimes like I can capture an idea there that's difficult to explain otherwise. So just to illustrate what this is actually doing, like as you drag to a certain area, it kind of gives this- I kept calling them ghost holes, which felt like a weird thing to say.

[00:15:21] I still don't know what we call these, but like, they like appear and then-

**Claire Vo** [00:15:26] No, call them that.

**Speaker 1** [00:15:27] Do we need to edit that out?

**Claire Vo** [00:15:29] Yeah.

**Speaker 1** [00:15:32] When you like drag them into a little area, then they kind of like click in so you can be like perfectly like centered or like perfectly in the corner or whatever. but this little thing was just me kind of like showing Zach what I thought the values should be, for the colors and the shapes and the positioning. So that was kind of something that, could I have done that, just with AI? Yeah, maybe, but I don't know, it felt good to whip this up with the amount of control over the nitty gritties. So anyway, yeah.

**Claire Vo** [00:16:04] Now I have a important question.

**Speaker 1** [00:16:07] Sure.

**Claire Vo** [00:16:07] If you shipped a PR with too much slop in it, were you sent to your ghost hole to think about what you did?

**Speaker 1** [00:16:14] Yeah, I was, absolutely. that was a very funny joke, but actually, like, that's probably like one of the most, I don't know, like the coolest thing that I've learned here is like, what we had another designer doing some awesome stuff on like the actual like web, like share page and stuff, Mark Jenkinson, and he had a feature of speaker notes that he wanted to add to the experience, and I saw it, I was like, "Oh my gosh, dude, like, this is so cool," and it had all sorts of things, but it had pulled in things that we weren't using in the app. I think we didn't have any, like, metal, whatever that means, Zach, we didn't have any metal in the app or whatever, and it was like pulling in these, like, external libraries and stuff like that, and it had been like 30 days since he had asked for this to be merged in, and it was just so much code we had to kind of like figure out how to break it up. And that's the learning lesson for me was just, we did get it in and it's awesome, but the learning lesson for me was just like, okay, we've, the bigger it is, the bigger chance it's gonna end up having to be stale and like, wow, we can't, there's 50,000 lines of code, we can't review that just yet, we're gonna have to get to that later, and like then it becomes like irrelevant to the main branch.

[00:17:41] And some trick that Zach may not know that he taught me was, oh, you got a rebase. So I'm like, okay. So I'm like typing in Cursor, I'm like, can you rebase this branch? And then it did it, and I'm like, okay, we're rebased. so yeah, that was like a nice learning for me.

**Claire Vo** [00:18:02] Watch out, everybody, the designers are rebasing.

**Speaker 2** [00:18:06] I haven't had to resolve a merge conflict in a year now, so it's been great. I just have Codex do it.

**Claire Vo** [00:18:12] I love it. Zach, what else is in your AI engineering stack?

**Speaker 2** [00:18:16] We did this whole prototype, and that was great, and we shipped it in 6 weeks, and we're like, we don't know whether where this is going to go. We thought we were just building something to explore, and once we got the feedback after that period, people said, okay, great, when do we ship it to customers? So then we're like, oh, now we're in a different mode, we're going to keep working like we have been doing, now we have more internal users and stuff, and then we have to kind of close the gap for like, we have 12,000 people at Atlassian that may be using it and they're trying to do their work and we're trying to build this new app. So we built some other stuff like, after searching through Datadog logs a few times, I started building skills just to figure all this stuff out. So something I did like debug a recording. So I have like a purposely failed recording here and somebody says, hey, my recording failed, and that's something we just can't have. We have to keep our reliability as high as possible. So once something happens to recording, because there's so many varieties of environments and machines and OS versions and app versions, made just some simple skills to let the agents figure all this out.

[00:19:24] So somebody has a failure, they can give me the link to their Loom. It can dig in, and I can show this skill while that's working, but, it's pretty simple. Just have something that knows how to go through Datadog and just give it a few of the, tell it to use the CLI or the MCP, whatever people have hooked up, and just tell it what fields to extract and how to think about this. So now it's using the Datadog CLI, and it will go through and find that recording, and then it will load all the relevant logs and figure out what went wrong in this recording. So we've used this a ton. some other things we have, like I have a daily Sentry report running to go through Sentry and find out any crashes from the previous day to see if there's anything I need to be concerned about. I have another skill to triage recording failures for a particular version. So we want to ship a new version internally, we might want to say like, hey, are we increasing in recording failures? Like that's the kind of thing we are monitoring closely as we ship to production is, what's the recording liability?

[00:20:31] Are people hitting failures? What's going on there? So both of these skills are just tremendously helpful to let anyone, we're talking about having support be able to run these too, and they don't need to figure out how to look at every log and figure out what's the meaning of this line. Is it relevant, or is it like a red herring? So, yeah, these kinds of skills have been, super valuable as we've gone into production.

**Claire Vo** [00:20:58] On the other side of the rainbow, how is the response? How's the product going?

**Speaker 2** [00:21:04] No, it's been going great. Yeah, we've got a lot of great feedback. You know, obviously there's, we made massive changes from the, from the old version, so there's always some people that are, you know, struggle with that and stuff, but we've been able to build some brand new features. You know, like we didn't want to just make a carbon copy of the previous app, but have it be native. So really every feature we kind of looked at and says, why do we have this feature? Do we want this in the future? Maybe this is something that's no longer relevant. And then we also built, like, brand new features, like being able to record for agent, so you can record your screen and capture context and send that directly, to your agent from Illume. So yeah, it's been, and that's been really well received.

**Speaker 1** [00:21:47] To build a native app, like Zach said, like, we could have just kind of done a little copy pasta. Hey, here's the Electron app, make it Macy. but we didn't do that, and it was practical because we were able to build, like, the first version in, like, a number of days and not weeks. but what the awesome thing with that is, and I think maybe a good, like, thing to consider doing is just rebuild your app from scratch, and what would you put in there? What would you not put in there? Waiting through previously built features that have just been kind of dormant for a while, we were just like, "We don't need that. so it was really cool to think about what an MVP might look at at this point and then check the data on it and then, yeah, we don't need that, let's go forward with this or that.

**Claire Vo** [00:22:33] Well, Rick, Zach, this was really, really fun. I want to get to lightning round questions and then get you two out of here. You've been so generous with your time. My first question is, what is something you're still doing now that you did pre-AI that you think is important in your function? So, Zach, in engineering, like, what are you still doing now that you're like, it's the same?

**Speaker 2** [00:22:57] For now, we're still reviewing code. you know, like PRs are getting reviewed by humans. you know, like we have code reviewers too that automatically do that, you know, and hopefully surface those things. but we're still trying to look at it, still trying to maintain code quality. I'm still looking at like, people putting on various PRs and seeing, what better abstractions can we build for to make it easier for the agents so they're not reproducing. Agents would love to just take, we'll have 10 copies of the feature that are slightly different in the code, so they'll, not great at identifying that type of thing. So I do spend some time now just like going with agents through like, let's refactor some of this stuff that's getting a little bit, messy after a bunch of people are contributing to it. So yeah, that kind of thing. I'm still trying to keep the architecture clean and still reviewing code, but hopefully not before long that the agents will review code better than we can and catch more things, and hopefully we can stop reviewing the code as well. So.

[00:23:57] Rick, what about you?

**Speaker 1** [00:23:59] Yeah, I was thinking while Zach was talking about that, and yeah, we still do crit, design crit and things like that, which is super important, but I think the thing that I would, my answer would be, something that I've always loved doing, and now I'm enabled to do it even more, is say no to things. Like, we're not doing that, you know? Like, just because it can be quick doesn't mean it's actually going to be an overall value add, and it's like an important skill to, it's harder to say no to things than it is to say yes to things in general. So that's something I look forward to being like, it's not important. We don't have to do that. Let's say no and look at what we could do instead. I like saying no, I guess.

**Claire Vo** [00:24:39] I love it. Okay, very last question we ask everybody. When AI is not listening, when it's not rebasing the way you want it to be rebased, how do you prompt? Are you a yeller? Rick, you don't strike me as a yeller, but I'm curious.

**Speaker 1** [00:24:54] Well, that- I- thank you. Oh my goodness. I am a yeller. I yell so much. I have banged my fist on this, uh, desk more times than I care, but I will say I do it so much less now, like, um, j- just because stuff has gotten so much better, and, um, the- I do yell, uh, I will probably continue to- to be a yeller, but as I get old, I may be an old yeller. Sorry, couldn't resist the joke, but truly my thing is when I really don't know what to do, that's when I go to Zach. Zach, this didn't work, man. What do I do? Yeah.

**Claire Vo** [00:25:35] You escalate. Okay, well then, Zach, what do you do?

**Speaker 2** [00:25:38] You know, I just put the tools against each other. I'm like, you know, if Codex says something, I'm like, Claude would never do this to me. I'll go back to Claude and Claude will fix it, or vice versa, and I'll tell them, you know, Claude messed this up, can you fix it? You know, usually I think just starting a new thread with new context, I'll reword it slightly different after I've seen their problem, so it'll avoid it, but it seems like it fixes it just by switching tools.

**Claire Vo** [00:26:01] I love it. Well, Rick, Zach, this has been super fun. Thanks for walking us through all the stuff you've done and how you two work together. You make a great pair. Where can we find you guys, and how can we be helpful?

**Speaker 1** [00:26:13] I am just Rick Musser, just my first last name on all the things, like the Instagram and the internets, so you can find me there. How about Mr. Zach?

**Speaker 2** [00:26:26] Yeah, I'm Zach Wall on Twitter and those things. It's still Twitter to me, not X, like just like it's going to be Cursor and not Grok build. They keep trying to push these name changes, but I'm not going to take. But yeah, Twitter, that's pretty much the best place. That's where I hang out the most.

**Claire Vo** [00:26:40] And try out this Loom native app. It's pretty, pretty classy work, you guys.

**Speaker 1** [00:26:47] Thanks. Thanks so much.

**Speaker 2** [00:26:48] Appreciate it.

**Speaker 1** [00:26:49] Awesome.

**Claire Vo** [00:26:50] Well, thanks for joining How I AI.

**Speaker 1** [00:26:52] Thanks.

**Speaker 2** [00:26:53] Bye. Thanks for having us.

**Claire Vo** [00:26:55] Thanks so much for watching. If you enjoyed the show, please like and subscribe here on YouTube, or even better, leave us a comment with your thoughts. You can also find this podcast on Apple Podcasts, Spotify, or your favorite podcast app. Please consider leaving us a rating and review, which will help others find the show. You can see all our episodes and learn more about the show at howiaipod.com. See you next time.
