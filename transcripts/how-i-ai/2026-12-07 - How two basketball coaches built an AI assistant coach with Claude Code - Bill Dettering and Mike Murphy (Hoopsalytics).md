---
podcast: "how-i-ai"
podcast_title: "How I AI"
title: "How two basketball coaches built an AI assistant coach with Claude Code | Bill Dettering and Mike Murphy (Hoopsalytics)"
date: 2026-12-07
url: "https://podcasters.spotify.com/pod/show/pen-name/episodes/How-two-basketball-coaches-built-an-AI-assistant-coach-with-Claude-Code--Bill-Dettering-and-Mike-Murphy-Hoopsalytics-e3tge7v"
guid: "a8072df8-0345-4e4d-bd67-9c52d8ceea21"
host: "Claire Vo"
guests: ["Bill Dettering", "Mike Murphy"]
format: "interview"
level: 1
length: "00:40:29"
categories: ["coding", "work"]
featured: ["Claude"]
mentioned: ["OpenRouter"]
transcript_source: "azure-asr"
transcribed_by: "MAI-Transcribe-2"
---

# How two basketball coaches built an AI assistant coach with Claude Code | Bill Dettering and Mike Murphy (Hoopsalytics)

**Claire Vo** [00:00:00] Every now and then on the podcast, I'd like to bring on a surprising use of AI. We've seen the vibe coders, we've seen the software engineers, we've seen the product managers and the designers. I like to bring on guests that are a little surprising. We've had John Blackman, the 91-year-old who taught himself software engineering. We had Jesse Jenae, who's using AI to help homeschool their kids in a really cool way. And today we have Coach Mike and Coach Bill, who are using data, stats, and AI to help coach their high school basketball teams a little bit better. Even though this episode is a lot about basketball, it's also about how to unlock data that was really expensive or hard to analyze before, democratize expertise by encoding what you know as an expert into AI, and how AI can make things accessible to everyone, yes, even my 9-year-old kid, that wasn't accessible before. Let's get to it.

[00:01:06] Well, Coach Bill, Coach Mike, welcome to How I AI.

[00:02:08] When I started this podcast, I honestly did not predict that one day I would be interviewing people about the use of AI in coaching basketball, but here we are in late 2026, and AI has gone into every part of our lives, and I have three boys, and that means that AI has gone into basketball in our lives. So I just have to hear, I know that this company started before AI, but tell us, just very short version of how you got to where we are today with this product.

**Speaker 1** [00:02:43] Yeah, I mean, I've been a lifelong software entrepreneur and developer and sort of a later in life basketball coach, and we saw some of the other things that were out there, especially Video Link stats, and I was like, wow, that's really cool. So I was like, I think I can build that. So I went ahead and did the first version of it and then brought Mike on, who's been a lifelong friend and basketball teammate. And Mike's got a lot of basketball chops, and he's been a great partner in this. And we've just kind of evolved this over time, getting more and more coaches on board, getting a lot of feedback, building it in MySQL and PHP and everything. and then in the last year or so, we've discovered that Claude Code could really help us out. and this is kind of a cool use case for Claude because a lot of the infrastructure was there, and Claude basically was able to go through and learn how we do things.

[00:03:43] And I can communicate to Claude now and vibe code things and say, okay, add this statistic to this report or make this chat thing work this way. And it's pretty remarkable how well it does that. Like everything else with AI, it's a collaboration. There are some back and forths, but obviously it's been a big game changer for us.

**Claire Vo** [00:04:08] Explain to those of us who are not basketball coaches, although with the amount of basketball being played in my house, I feel like I'm maybe a part-time basketball coach. So tell us, just taking a step back, you know, what problem were coaches or players having before? What was hard about this? And what was the solution that you wanted before we got to the PHP and the SQL and all that kind of stuff?

**Speaker 1** [00:04:33] Yeah. So, I mean, I think, you know, speaking as a coach, you know, you're always trying to make the best decisions, right? And, again, running a business is kind of the same deal. And, you know, if you've got, you know, good data behind your decisions, it gives you like a whole other level of insight of things that, you know, you might miss or just other ways to kind of justify what you're doing, you know, both with kids and with, you know, parents that are always asking about playing time. But, you know, I was kind of inspired by Moneyball, which obviously came out like 20 years ago, but it's sort of the same principle. We take all the play-by-play data in a basketball game, and we mark all the assists and turnovers and rebounds and shots and inbounds plays and such, and we get a really deep analysis into what happened during each game and what each player has done and player combinations and lineups and that sort of thing. Again, the real problem is, how do you make the best possible decisions as a coach? Who do you play? When do you play them? What do you do in special situations? And having good data really gives you an edge over coaches that are just kind of winging it with their preconceived biases or whatever.

**Claire Vo** [00:05:41] Yeah, so for the founders and the product people out there that are maybe like, oh, you know, I don't play sports or I don't have kids, why is this episode relevant to me? I think what you said is really valid, which is all good businesses, all good teams, all good products make decisions based on data. And what I think is really interesting about this moment right now with AI in particular is you can mine data from sources that were very challenging or expensive to mine data from before, and you can put that to work in your business. And so it's not just us, like, enterprise software folks out here where we're, don't tell anybody, where we're tracking every click and every button. You know, we, of course, have very easy structured data that we can query and figure out and make decisions about our business or our team. But with something like a basketball game or a sports team, that data is a little harder to pull out because it's not structured, it's in videos, you have to combine it with kind of your experience and know, and there's a lot more variables actually in what you have to analyze.

[00:06:49] And so how has AI helped you crack this data problem in the past couple years?

**Speaker 2** [00:06:57] You know, before AI, we produced such great in-depth stats, insightful stats and analytics that we would tell coaches who are interested in the platform, the Hoopsalytics platform is like getting another assistant coach that specializes in stats and analytics that can whisper in your ear and say, hey, this kid, when he's on the floor, our steal percentage goes up. We need to get a steal right now. Maybe we should put him in the game. And the coach might not think of that. And that same idea, carries over into the AI. So now, not only do you get the deep stats and analytics, but you get the AI to compress and synthesize all that information and then present it to the coach and give another angle that the coach may not have looked for and be able to use the AI to explore the angles that the coach is interested in. My best player is out. What's my next best lineup rotation? You know, we're playing a team that is really aggressive, you know, within transition.

[00:07:58] You know, how do we defend them? Who are my best, you know, defensive players per points per possession? And the AI is then able to synthesize all that information and present a scouting report to a coach in minutes, whereas prior to that, you'd have to watch 3 games. There's 3 hours. You'd have to break it down. There's another 3 hours. You know, coaches have lives, you know, they have families, you know, they have other responsibilities. To be able to wake up in the morning and, you know, see the stats and analytics and then ask your AI assistant, you know, we've got this upcoming game, what's a good practice plan for us, you know, to get ready for it? You know, it's just, it's so efficient.

**Speaker 1** [00:08:35] You know, and to Mike's point too, a lot of the coaches don't understand a lot of the analytics that we produce, but the AI can interpret it for them and say, okay, you know, this is, you want to play these five guys, and here's why. And again, we generate 120 different data points in our box scores, and we've got full play-by-plays and that sort of thing. And, you know, it's kind of just a way of mining the diamonds in the rough, if you will, and just making it accessible to people that are less, savvy with, you know, analytics and stats and that sort of thing.

**Claire Vo** [00:09:05] Well, let's take a look at it. And while you're gonna walk through this, one of the things that I am really interested for you to talk us through is this opportunity I do feel like exists for entrepreneurs and for subject matter experts right now, which is using AI or combining AI into a product to encode your own expertise into a system. And so not only is this interesting from a technical point of view, but you two as coaches had to like tune this system to say this is what a great coach should look at or think about. And so as you show it to us, I'm just curious, if you can talk us through places where your personal expertise intersected this product. But I'll hand it over to you, Bill, to kind of walk us through a little bit of what you're talking about.

**Speaker 1** [00:09:52] You know, one of the things that makes us special is sort of how we formulate the prompts. You know, a coach can maybe, take a boxcar from something and ask something and get some sort of idea from it. But as we've been working with this, our prompts, that's sort of our secret sauce again. It's what we'd ask the AI to look at and how it's supposed to look at things is another way that you get better results. And again, anyone using AI, as you know, well know, prompts are sort of the black art to this, right?

**Speaker 2** [00:10:26] You know, there's another way that we do it as well, where you can be very custom in your approach to your teaching. And so for me, like one of the things that I really emphasize with shooting is the three R's. and we talked about this at Tiger Camp a little bit this summer. you need room, you need rhythm, and you need to be in your range. So the three R's. So when I break down shot analysis, I talk about, shots in my clips and comments that I create for a player, and we talk about the three R's. And then the AI breaks down the analysis, not only of the shot on, the attributes that we include with our Hoopsalytics packages in terms of catch and shoot off the dribble, you know, step back, you know, really basketball-centric terms. but then it uses the, personalized vocabulary that I use and creates a scattering point and a shooting evaluation for a player, you know, with the coach's terminology, which is a real, you know, unique way to, to teach and to coach, because you're not just getting, stuff that's pulled, you're using the stuff that, you use every day in lang- in your practices and in games.

[00:11:46] So that, to me, is like a maximum game changer.

**Claire Vo** [00:11:49] Well, and I'm gonna give everybody listening a reason to stick around to the end because we are going to have a guest appearance from my oldest son, my 9-year-old, who has been at Tiger Camp and plays basketball. And while you were saying that, let me tell you such an interesting downstream effect of what you just said, which is, yes, in our house we also use Hoopsalytics, and we analyze, we do secondary analysis of this data with AI, which is what my oldest is going to talk about. And we were looking at his stats, and we were saying, wow, Henry's shooting percentage is really high compared to some people on his team. And you know what we realized? He gets in range. That's- that was the trick. It wasn't that he was necessarily better, but it was that he was better at getting in shooting range. And so, there is this like very, I see Henry backstage smiling, but there is this applied science that you can do. And I love what you say about teaching because so much of what AI, I tell everybody AI is right now is such an awesome moment to learn, whether you're learning to code or play basketball or do algebra or make movies, whatever it is, you have this sort of like infinitely patient, highly tunable tutor that can speak your language.

[00:13:05] It doesn't have to speak this person's language or that person. It can speak your language, it can speak your team's language. And I think that general framework is a really good one to bring to any way you use AI, which is explain this to me, make this data work for my team, make this data work for us or how we operate as a business. And I think that is a very, very good insight in how to prompt and use AI. But let's take a look at it. So tell me kind of like a couple workflows that you think are very high impact for a coach, for a team that they can do and where AI intersects that.

**Speaker 1** [00:13:41] Yeah, and just to your point too, all uses of AI that we do and what people, I think people should do is just collaboration, right? It's not just, you know, giving up to the AI and having it tell you what to do. And you'll see as some of the examples here, you know, the AI gives us some insights, but really it's not a replacement for the coach. It's a, like Mike says, it's an assistant for the coach. So I think that's really important.

**Speaker 2** [00:14:04] You know, it doesn't always have to just be that, right? AI should be fun too. And Bill, why don't you share, that Bill and I were watching a game together at his high school where he coaches, and he had done a little thing with his AI for his team. And I, go ahead, Bill, about the comps.

**Speaker 1** [00:14:23] Yeah, so one of the things that, actually, this is one of the examples I have, but we did an NBA player comp for all of our players. So, you know, one kid thought he was Luka Doncic, and he was Luka Doncic. The other kid also thought he was Luka Doncic, and he turned into be Buddy

**Speaker 2** [00:14:39] Heald. And you should have seen the kids' faces and the reactions. We were in the stands, and as soon as they opened up their phones and they were looking at what Bill had created for them, the smiles and like, you know, just like the ribbing and, it just was a really cool moment, and that's all part of it, right? You know, basketball's supposed to be fun, and if you can use the AI to even make it more fun, why not?

**Claire Vo** [00:15:03] Well, you all are, at least Mike, you know my middle child. I think I have a Draymond Green in my house.

**Speaker 2** [00:15:09] Let's go.

**Speaker 1** [00:15:09] Even better.

**Claire Vo** [00:15:11] All right, so let's, let's dive into it.

**Speaker 1** [00:15:14] Yeah.

**Claire Vo** [00:15:15] Let's show a little bit of what we're talking about.

**Speaker 1** [00:15:16] All right, so I'm screen sharing here, and I'll try to talk through it. so the first one is just a simple game analysis, right? A lot of the insights we get are based upon the deep box score data that we produce. So here's an example of some of the things we do. You know, you've got your opportunities, assists, turnovers, turnover percentage. one of the important things is points per possession, or PPP. So you can see for each player how productive the team is offensively. You're looking at this guy, Jev, you know, when he's on the floor, the team scores 1.11 points per possession every time he's on the floor. And then likewise, defensively, how much they give up. And then the net is, you know, are they making more points or less points than the opponent? Sort of like a plus minus. And again, the AI can take all these things. You know, a coach may not really completely understand net PPP and why it's valuable, but when you ask our AI assistant about different players, we tell it, okay, here's why Net PPP is important, and it uses that information to come up with a better analysis and insight.

**Claire Vo** [00:16:23] I have a question for you, which is how, we're going to make basketball bench soon, but my question was how much were was AI out of the box good at this analysis versus how much you really had to tune and instruct this particular system.

**Speaker 1** [00:16:41] Yeah, I mean, initially we just sort of gave it these things and, it would sort of let it run with it, and it needed a little bit more explanation on why certain things were important. For example, initially we measure pace, right, how many, how fast you get a shot up. and initially it thought that a higher number was faster pace, but it turns out a higher number is slower pace. So that's an example of something where we had to explain to the AI, okay, when you're measuring, the speed of play, looking at this, this is how you interpret that. For all these different things, there's usually an explanation about why it's important. And again, you know, Mike and I as coaches, we kind of know what to look for. We've sort of added that expertise into the prompts so that you get a better idea of, or the AI gets a better idea of how to interpret the data that we provided.

**Claire Vo** [00:17:34] And then I have to ask this question because people love this, but is there a model that's better at basketball analysis than the other? Do you all have a favorite?

**Speaker 1** [00:17:42] Yeah, so and we've changed over time. We started with Gemini, and we continually test. We use OpenRouter to test different models. right now, I think it's a OpenAI model, but that may change in the future. Yep. But OpenRouter has been really good about letting us just try different things and see the results and kind of pick and choose, what looks the best to us as coaches from our own biases.

**Claire Vo** [00:18:09] And so for folks that are running their own, we call them evals, are you just, you know, because this is how I do my evals, so there's no shame in it, which is you run it, you look at it, you say good, not so good, worse, and you're just kind of doing that over a couple different example prompts, or do you, have you all gotten to the place where you've built a more structured system around this?

**Speaker 1** [00:18:31] It's more just kind of looking at the examples and, you know, and, you know, we kind of know, I mean, I'll coach a game and I'll have a pretty good idea of what happened, and then, you know, I'll look at the game summary and we'll just make sure that the model is giving accurately what we think. And sometimes it'll show insights. It's like, oh yeah, maybe we better look at that. And so there's a, you know, a cost performance analysis. I would not using Fable for this because it would be prohibitively expensive, but you don't really need to use Fable for it too. You can use, some of the other models, which are really just as good and faster and just more economical.

**Claire Vo** [00:19:08] Okay, I'm gonna, I am gonna work with you all to build Sports Bench, and we're gonna figure out definitively and scientifically which model is the best at this over time. And every time OpenAI or Anthropic releases a model, they're gonna say, we're gonna look at the Hoopsalytic Sports Bench and see which one outperforms.

**Speaker 1** [00:19:25] Yeah, and actually one of the tests I did is I had it, the different models predict the final score of a game, without feeding it the data of the game, which was kind of interesting. And, different models did go better. Again, it was just sort of a one-off, kind of a fun experiment, but I think that's one way to benchmark it, right, is if you can tie it to real data.

**Claire Vo** [00:19:47] This podcast has taken me lots of places, but synthetic basketball predictions was not the place I expected. Okay, so you start with all this data and you pull it in, and then AI can give you, as a coach, a couple insights. Can you walk us through, like, what do you think the top 2 or 3 insights that you're getting out of all this data are and how you make it actionable for a team?

**Speaker 1** [00:20:08] Sure. So, one of the reports I'm showing on screen here is a win impact ranking for different players on the team. So which players are more likely to help us win games by playing? so that's obviously a good one. starting lineups, right? It's like, who should be in my starting lineup? so the example on screen that I'm showing is, here's a starting lineup analysis, areas for improvement. and again, there's, it's not necessarily your five best players, but also the chemistry. I don't always go with this, but it does give me another way to look at it and just kind of, if I'm going to overrule the AI, I've usually got a good reason, but sometimes it's like, hey, actually this kind of makes more sense, and let's try it this way.

**Claire Vo** [00:21:56] I did, and I found it really eye-opening. That's givedirectly.org/howiai. I have to call out something as a technology executive and somebody that's run large teams is, y'all, my fellow like CTOs, CPOs, VPs, whatever out there, these basketball coaches are smoking you in terms of running the performance of their team based on data. I was looking at this, I was like, oh man, I want this for my engineers. I want this, like, who should I put on this project based on their team performance, their chemistry, all this kind of stuff. What I love about this is you're just, you have, we have the data, we have the data, and we can drive insights. And I think what is, put like AI aside, inspiring about how you all think about it is you're unafraid to bring the data to help you make decisions about these human systems that ultimately help everybody win together. And so I'm just quick sidecar on this.

[00:22:58] How do your players feel about all this, all this data? I mean, you all coach some tough kids and some strong players, so I'm sure they're into it, but how do they kind of like think about these stats and these insights that you're driving out of AI?

**Speaker 1** [00:23:10] Yeah, I think Mike has a good insight because he's done this with his players a lot.

**Speaker 2** [00:23:16] Let me share my screen for a moment, Bill.

**Claire Vo** [00:23:17] Yeah.

**Speaker 2** [00:23:18] So here we are in a box score that we generate, you know, so this is an offensive box score, so, you know, you can customize the view for other offensive box score stats, and then there's multiple other box scores. And then once we do that, then we go to a screen where we can add comments. So this comments are hands are out, footwork is good, balance, body alignment, shoulders square, release looks good, but drift to the left is not ideal. And then I go to my AI assistant, and I use all of those comments, and here's what it tells me, an executive summary, shooting statistics, the shot profile, and it uses my terminology in the analysis so that when the player is looking at it, he knows that he needs to have room, rhythm, and range. Is there enough room? What's the rhythm? What's the range? And here's his development priorities, and here's the recommended practice plan, footwork series, target hands, coach's conclusion. So, it not just gives you, an evaluation of the shots and just video link stats, but now you're getting into this is professional level.

[00:24:23] Like, if you were to hire a, a coach, a personal coach, even they would have a hard time, breaking down the shot like this because they don't have the data behind it. We have the data, and then we have the AI assistant, which completely makes the analysis phenomenal, just beyond what anybody else would normally get.

**Claire Vo** [00:24:47] What I love about this generally is there there's maybe 2 things that I say a lot about AI that this really demonstrates. One is, especially when it comes to kids or younger adults, people are like, I don't want my kids sucked into the Borg with AI. And I say, do you the best people that I know are using AI relative to kids are using it to get their kids off screens. They're giving them reason things to do away from the computer. So for us, I mean, that is things like what kind of drills can our kids do, or can they do a math worksheet on a piece of paper? AI does not have to be used simply to sit somebody in front of a screen and look at things. There can be pieces of that, of course, but you can use AI to get you offline and doing something in the real life a lot better. And I think my friend Jessie Janae, who homeschools her kids, who's been on the podcast before, and we'll link to her episode. She does this great job. People are always stressed out that she's using AI to school her kids, and I'm like, no, she's using AI to get her kids outside and do interesting things, and I think that's really powerful.

[00:25:49] The other thing is, look, not everybody can afford a personal basketball coach. Not every- and even very talented people cannot afford it. And so, you know, even very good teams, not every team can afford everything that other teams can afford. So being able to democratize some of this expertise and some of this insight and let people access expertise in a cost-effective way, I think it's really powerful, and I think it lets people do better work and reach their potential and make things more accessible in a way that maybe wasn't before. And that's why I'm pretty optimistic about all this stuff. I don't find it very dystopian. I actually find it really empowering for folks.

**Speaker 1** [00:26:31] Yeah, and it's cool your point too about using AI to get the kids off their screens, right? Because they can come back and they, get some insights. It's like, no, they go back on the basketball court and they practice shooting more because they've got more of a direction to go.

**Claire Vo** [00:26:44] Okay, so with that, I'm going to bring our backstage guest, on stage. So we've got my oldest son, Henry. Welcome to your first episode of How I AI. folks in the comments, I'm playing with the idea of How I AI kids, so let me know if that's something you'd be interested in. But, but Henry, tell me a little bit about what you do with the stats from your basketball games and how you use Claude.

**Speaker 3** [00:27:13] I save the stats from some of my basketball games and give them to Claude and ask, and ask Claude to analyze it. So it comes up with like, scored 103 points, your opponent scored 31.

**Claire Vo** [00:27:35] This was not a very balanced league on this.

**Speaker 1** [00:27:39] That's a lot of points for a youth league.

**Speaker 3** [00:27:41] It comes up with, like, these charts.

**Claire Vo** [00:27:43] And so what kind of things are you looking for? What kind of information do you want out of Claude?

**Speaker 3** [00:27:47] I look at it more once I make the presentation.

**Claire Vo** [00:27:52] Okay, so, so you get, let me just explain for folks. So you put your stats in and you ask, analyze our data, and it tells you stuff like this, like your superpower is defense, you guys outscore your opponents by a significant amount. When you shoot, you shoot. See, I told you guys, when you shoot, you shoot smart, close to the basket, you're getting in range. scroll down. So Claude tells you all this information, but you don't want to keep it just in Claude, right? Who do you want to give it to?

**Speaker 3** [00:28:21] I want to give it to my coach.

**Claire Vo** [00:28:24] And why do you want to give it to your coach? When do you give it to him?

**Speaker 3** [00:28:26] During our practices.

**Claire Vo** [00:28:28] During practice, and what is your goal to give it to coach?

**Speaker 3** [00:28:31] To help him.

**Claire Vo** [00:28:32] To help him with what?

**Speaker 3** [00:28:33] Coaching.

**Claire Vo** [00:28:35] Coaching. To help him with coaching. Do you think that this information helps you guys pick what to practice or what to focus on or who to play?

**Speaker 3** [00:28:44] Yeah, like more how people can like practice.

**Claire Vo** [00:28:50] Yeah, so Henry's goal with all this stuff is to take this data and then tell his fellow teammates what they can work on and help his coach figure out what drills. So after you get this into Claude, how do you get into Gamma?

**Speaker 3** [00:29:03] I save the Claude response as a PDF

**Claire Vo** [00:29:08] Mhm.

**Speaker 3** [00:29:09] and give it to Gamma.

**Claire Vo** [00:29:11] Yep, and so you ask it, you give it to Gamma, and then can you walk through, can you show us the presentation, baby? So you put together a shot, chart analysis, and how you can learn from each other, and then you give each player, number 15, number 24, gets what they're doing great and what they can improve. And then this is my favorite part, Coach Bill and Coach Mike, what they can learn from each other. So the original version of this said you could really shoot a little bit more like Henry. I didn't think that was going to be an effective coaching technique.

**Speaker 1** [00:29:41] Especially coming from Henry.

**Claire Vo** [00:29:44] Especially coming from Henry. I said, Henry, I don't think that's really an effective way," but he said, "Oh, you know, number 57, you can teach number 24 and 23 how to do this, or number 15, you can learn from Henry how to do Y." And so, what I love about this, you all talk about, you know, bringing this into your own language. Henry really wanted to take this and bring this into language that his team could learn from each other, which is just another extension of how to customize this information for someone else. And then, Henry, what do you do with this? You print this out, right?

**Speaker 3** [00:30:23] Yeah, but like,

**Claire Vo** [00:30:24] So what do you-

**Speaker 3** [00:30:24] not in this color.

**Claire Vo** [00:30:26] Yeah, but you print it out, and then who do you give it to?

**Speaker 3** [00:30:29] My coach.

**Claire Vo** [00:30:31] And then what do you tell him before practice?

**Speaker 3** [00:30:33] Coach Ray, I made this to help us win.

**Claire Vo** [00:30:38] To help us win. So, thank you, Henry. Great guest appearance.

**Speaker 1** [00:30:42] Yeah.

**Claire Vo** [00:30:42] I know you're nervous. Very good job.

**Speaker 2** [00:30:45] Every

**Claire Vo** [00:30:45] I will

**Speaker 2** [00:30:45] every

**Claire Vo** [00:30:45] put

**Speaker 2** [00:30:45] coach

**Claire Vo** [00:30:46] you back.

**Speaker 2** [00:30:46] would love to have a player like Henry on their team.

**Speaker 1** [00:30:48] Yeah, seriously.

**Claire Vo** [00:30:49] Yeah.

**Speaker 1** [00:30:49] And you know what's

**Claire Vo** [00:30:49] Player

**Speaker 1** [00:30:50] really

**Claire Vo** [00:30:50] slash

**Speaker 1** [00:30:50] cool about this too is what you can teach teammates and what you can learn from teammates. Uh, and Henry, did you make that as part of your prompt, or did Claude do that for you, or how did that get in here?

**Claire Vo** [00:31:00] You came up with that. I remember that wasn't right out of Claude, right? You said, this

**Speaker 3** [00:31:04] Yeah.

**Claire Vo** [00:31:04] is how I want to do it.

**Speaker 3** [00:31:06] Yeah.

**Speaker 1** [00:31:06] Yeah, which is a really cool prompt. In fact, Henry, if it's OK with you, I'm going to steal that for my next practice.

**Speaker 3** [00:31:13] OK, that's fine.

**Claire Vo** [00:31:14] That's fine. And if you all need a assistant coach, and a intern for data analysis, you can borrow Henry.

**Speaker 1** [00:31:25] And actually, just really quick, what I noticed about Henry's thing too is he used one of our in-depth reports to generate all the stuff. So it's our game flow, which has, again, a lot of deep data like the at the rim shots, the short mid-ranges, and that all came into the analysis and, you know,

**Claire Vo** [00:31:41] Take it, take it even further.

**Speaker 1** [00:31:42] Take to the coach, yeah. Went all the way to Coach Ray.

**Claire Vo** [00:31:45] Yeah, and you know what, so this is funny. He takes the data, puts it into Claude, then he makes a presentation, and then, despite his, first podcast experience, a little nervous, he comes to mom and he says, "Mom, you're really good at public speaking. How would you tell coach how to do this?" So, part of it is not- again, like, getting kids to do things in person. People hear me say, "Oh, my kids use AI to analyze their basketball games," and they think I'm raising a bunch of nerds hunched over their computer watching tape. Yes, and also teaching them math and teaching them how to speak and be a leader and being creative and thinking about how can I communicate things to different people. And I just find that AI is a tool for all this stuff and

**Speaker 1** [00:32:32] Yeah, it's a resource you can bounce ideas off of too. I mean, I know a lot of people are using it as like therapists, for example, because they feel more comfortable not talking to a person to get ideas, and, I think that's legit to a certain degree, right?

**Claire Vo** [00:32:45] Exactly. Yep. Well, this has been super fun. I'm just, curious. We will wrap up with my lightning round questions, and we will- people don't know, we're recording on Thanksgiving, so we will get back to our cooking and our meals and our families in just a minute. But to wrap up, I want to kind of ask a couple lightning round questions. I think my first lightning round questions is let's put aside the stats and analysis, and let's put aside coding. What have, what is kind of your newest, latest, greatest kind of use cases for AI that maybe you didn't show us in this episode?

**Speaker 1** [00:33:19] As far as for like helping coaches improve better?

**Claire Vo** [00:33:22] Just in general.

**Speaker 1** [00:33:23] Yeah.

**Claire Vo** [00:33:23] In general, what's one that we maybe haven't thought of? Or that you think is cool?

**Speaker 1** [00:33:27] Yeah, so, you know, one of the things we're trying to do is we're trying to get more kids to crash the boards, so I wanted to come up with sort of a practice drill on how to do this, and we only have a half a court to use. So basically, I, you know, asked Claude to, you know, create a drill and came up with this beautiful thing with the diagrams and the court setup and the rules and everything, and I tweaked it a little bit, but it was, you know, pretty mind blowing that I could do this, especially with the diagram, which I thought was really cool.

**Claire Vo** [00:33:55] I'm gonna give you- I'm gonna give you a tip, which is next time ask it to make a video explaining the full drill, because Fable and Opus are very good at making videos. So you can say, use, this is the tool I use, Hyperframes

**Speaker 1** [00:34:11] Okay.

**Claire Vo** [00:34:12] to make a video from this drill, and I bet it'll do a good job. So, that's gonna be my little homework for you

**Speaker 1** [00:34:18] Oh,

**Claire Vo** [00:34:18] because

**Speaker 1** [00:34:18] cool.

**Claire Vo** [00:34:18] I've been using a lot of Claude Opus 5.5 and Fable 5.2 to do explainer videos, and I do think over the past 2 or 3 months, they've gotten much better at diagrams, and now they're much better at illustrating those diagrams and animating those diagrams, so I think you could probably do something pretty interesting.

**Speaker 1** [00:34:35] Yeah, initially when I did diagrams, it would just basically do like ASCII

**Claire Vo** [00:34:38] Yep.

**Speaker 1** [00:34:39] artwork. So I was really surprised to see it do this. Yeah, and we could actually try to do it with video too. That'd be kind of interesting to see if it can do like animated things, even with like for inbounds plays, if I can describe the inbound play and have it create a diagram and a video would be pretty awesome.

**Claire Vo** [00:34:55] Exactly, exactly. Amazing. Well, I love this. Michael, any fun use cases from you on AI, even not related to Hoopsalytics, that you think are fun or that you rely on on an everyday basis?

**Speaker 2** [00:35:08] A real fun thing for me is when I can impress my players with, my analytical and math skills. Because some of them are just blown away when I get into the wheat, down into the dirty deeds with, effective field goal percentage and why, we don't shoot these shots and I throw numbers at them and they're like, what are you talking about? And yet, you know, I feel like, you know, one of the smarter guys in the gym at that point. So that's always, kind of a, you know, and then, of course, explaining, it helps me explain why, you know, we do things. And, so, you know, we talk about, you know, the multiple ways that we're able to help kids learn now, whether it's through the AI assistant or, you know, through the video or, you know, showing them the plays and diagrams. So, to your point earlier, AI is just another tool that we use to help kids get better and to improve their basketball IQ.

**Claire Vo** [00:36:09] Well, I love that I have two coaches on the podcast because my last lightning round question that I ask everyone that comes on the pod, I'm very interested in your answer, which is when AI is not listening to you, when Claude is making you an ugly ASCII diagram, when you know it can do better, how do you prompt? Do you yell? Does your coaching mindset come into how you prompt when you're frustrated with AI? Bill, you're laughing, so you have to go first.

**Speaker 1** [00:36:39] Yeah, it's kind of funny because when I talk to Claude, I invariably am very polite. So I'll say, please can you, and I just think I don't really need to be polite, but I'll just do it anyway. And yeah, I don't know, I mean, I'm kind of a patient person, so I don't, I yell at Claude, but I do, feel like I'm talking to a person a lot because it is, it communicates in a very human-like way, kind of scary, but kind of cool. Michael, what about you?

**Speaker 2** [00:37:08] You know, I like it when I ask it for a scouting report, and it gives me back something that I know is not right, and I'm- the- I will then go back to it and say, "We don't wanna close out hard on this kid, we wanna keep him out of the paint, um, reevaluate, you know, the process again and- and give me another scouting report," and it does, and then I can tweak it again. So I just like that, you know, the- it never takes anything personal, right? It just comes back stronger and better every single time. and so, it just keeps speaking to the fact that we have these revolutionary tools that we can collaborate with, to get the outcomes we're looking for.

**Speaker 1** [00:37:52] Yeah, and to my earlier point too, again, using AI as a collaboration. I mean, you don't want to encounter a cognitive surrender when you're using this stuff, right? You got to look at what you get back from it, evaluate it, and sometimes you have to dig deeper and, you know, sort of redirect it to, your depth of knowledge. Especially when there's a human in a loop,

**Claire Vo** [00:38:12] especially when you're like, how do I then translate this

**Speaker 1** [00:38:15] Yeah.

**Claire Vo** [00:38:16] for another, another person? I think that's where a lot of the expertise comes in play, and that's why I think humans will have a very important role to play for a very, very long time.

**Speaker 1** [00:38:24] Absolutely.

**Claire Vo** [00:38:26] Well, Coach Mike, Coach Bill, this has been so fun. Thank you for joining the podcast. Where can we find you, and how can we be helpful?

**Speaker 1** [00:38:34] So our basketball system is at hoopsalytics.com. It's H-O-O-P-S-A-L-Y-T-I-C-S.com. And we also have other sports under the Sportsalytics moniker, which is sportsalytics.net. So we've got volleyball, soccer, flag football, and we'll be coming up with other sports in the future. but again, the same depth of knowledge we get for basketball, we can also do with some of these other sports too. So it's for coaches of just about anything, and we're going to keep plowing ahead, and thanks to Claude and AI, we've made to have some awesome tools for coaches to just make better decisions and get their players more engaged and have fun.

**Speaker 2** [00:39:18] Yeah, we just have coaches, now on the platform from all over the world, and, we're getting referrals from coaches in basketball to coaches in volleyball. We have a new club just signed up in Iceland. We've got teams in Australia. We're in, really, literally all over the world. We're working with really high level organizations as well as our Hawaiian AAU team and just every single type of basketball program, the 3x3 world, we've got a custom platform for that, that's growing, flag football's growing. So we're using our, what Bill said, our core, our foundation, and now we're being able to grow it quickly, with what we've been able to establish. So that's really exciting for us.

**Claire Vo** [00:40:02] Well, I'm going to send you all the Silicon Valley Claude-pilled 9-year-old basketball players, so that's going to be your next wave, your next wave of users. Well, you guys, this has been so fun. Thank you so much for joining How I AI and showing us how AI can fit into any team, any role, as long as you have some data.

**Speaker 1** [00:40:23] Yep, and some human expertise.

**Speaker 2** [00:40:27] Thank you, Claire.

**Claire Vo** [00:40:29] Thanks so much for watching. If you enjoyed the show, please like and subscribe here on YouTube, or even better, leave us a comment with your thoughts. You can also find this podcast on Apple Podcasts, Spotify, or your favorite podcast app. Please consider leaving us a rating and review, which will help others find the show. You can see all our episodes and learn more about the show at howiaipod.com. See you next time.
