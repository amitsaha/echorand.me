---
title: Aiming for non-duality when working with AI tools
date: 2026-12-11
categories:
-  software
---

This post is a follow up to my [previous post](https://echorand.me/posts/learning-and-current-software-development/) on how I am trying to 
understand my feelings towards AI tools for work and trying to figure out a way to co-exist while holding dear what I value about work. 
If you haven't read it, feel free to, but it is not needed to read this post or make sense of it.

- [Besides understanding](#besides-understanding)
  - [Verification as the new model of operation](#verification-as-the-new-model-of-operation)
  - [Dignity of work](#dignity-of-work)
- [Working with generated code while aiming for non-duality](#working-with-generated-code-while-aiming-for-non-duality)
- [How to learn or teach yourself to lead to understanding?](#how-to-learn-or-teach-yourself-to-lead-to-understanding)
- [Summary](#summary)

 
Today, as I am working with some code, I reached a realization that I am feeling a certain oneness with the program. I know what I am
currently doing, or trying to do, and i know what the surrounding code that is visible in my editor. A certain understanding
appeared to be present in me - a certain knowing of what I am looking to accomplish, and what is currently happening.
 
I reached this realization point as I was trying to understand certain parts of the code, inserting a debugging break point, 
printing out values, looking up some API documentation. This was not code I had written from scratch, but I had the first version 
generated from an AI tool. I, however, reached this point of understanding because I was trying to manually fix a new requirement I came up 
with it for this program. 
 
I am going to call this state of realization of oneness as the _non-dual_ state. Frequently used in spiritual literature to indicate
the state of complete immersion with whatever one is doing at that point or trying to reach some state of enlightenment, or when in
a conversation with someone - when there is a realization of the universal oneness of things. In this state, I felt like I am one
with the program I am working with. There is no feeling of - _I am not sure what this program is doing_ - or _how it is doing it_. Now,
the reason I am distinguishing this state of work from the frequently used phrases such as _flow state_ or _in the zone_ is that one of 
my challenges with adopting generative AI tools in my work is that I don't feel that sense of oneness - that comes when I am writing things from
scratch. What I am trying to get at here is not the quality of code, that my code's quality is better than AI, no that's not the point here.
 
The point here is of that a certain sense of familiarity - like people you know or your home or a place you have fondness for or non fond memories of
a certain familiarity. What I have been sensing is that a certain alienation is always at play when I am generating something from scratch and
I have not yet had any sense of how is the code doing what it's doing. There are various reasons to it I am sure, one is that I am not writing it.
So, I am now trying to understand an unfamiliar code base - which is similar to understanding any unfamiliar code base, really. However, what appears
to be happening for me is that since I know that this code is AI generated, I feel a certain resistance to try and understand the code, unless
I intentionally choose to spend the time to do it, as I decided to do when I started writing this post. Time is, I am beginning to feel a crucial
aspect in the whole story of using AI for coding (and everything else). And I think, what I am trying to figure out is how do I learn to work
with these tools, while also not sacrificing my understanding of what I am building and how I am building it.
 
Now, on a different day, I am currently trying to fix minor things in a generated code and it is proving really hard. The functions that has 
been generated to accomplish the task I had given it are requiring me to make too many jumps in my code and thus my brain. It's a simple 
task, and yet I feel like I am reading a program that is doing something way more complex than it is. And I don't feel like at this stage, 
I can either completely hand over stuff to the tool, to make these minor changes, or start from scratch myself. I don't like either state. 
 
So, what's the solution? I think for me the solution is to be completely intentional about every step I am taking when generating some code. 
How does that look like? I am not sure again. I persisted with the tool, and completely switched to English as my language and not deciding 
to do any change by hand and it's carrying on doing what i want it to do. So, where do I end up? In fact, i would say, since i am not 
writing the code, my brain can now focus on the analysis of the output of the program - not for understanding the program mind you - but for 
tweaking the output. I reason I am stating this is, I have completely done away with the idea that I am going to be making updates to this code by hand. A certain freedom then is felt.
 
I feel a certain anger when looking at this code generated. I am not saying that and I know that my code if i were to write it by hand would take me many hours and might end up looking like exactly what AI has created, but then because I created it, i would have an understanding of it. What
do they say - better the devil you know?
 
In fact, that is likely why my anger is at - the lack of understanding. The cognitive debt is high. And now, when my goal is to do something else, 
i am having to end up using that time for now understanding code that i have not written. Now, this is not very different from me working on 
an unknown code base - written by humans, as I have done over the years. So, perhaps, if I reframe this as someone else's code - the someone in this case just happens to be AI - which have been trained by other humans - may be that might help me? However, really, the issue that I am facing here 
or getting at i feel is that of time. If i budget for the time I need to understand an unknown repository of code into the time I allocate 
to achieving my goals, perhaps that might help here? Because the AI generation was undertaken by me, so that I could come up with a working 
system to validate some ideas, so perhaps, the trick really is a mind trick as with most things i suppose.
 
 
## Besides understanding
 
Since [writing my previous post](https://echorand.me/posts/learning-and-current-software-development/), I have come across two key ideas that 
other people have talked about that I resonated with and i think they stand alongside understanding as what gets taken away when the act of creation
is outsourced to AI tools.
 
 
### Verification as the new model of operation
 
The first idea that I want to dissect a bit is that of _verification_. It appears to be that the new idea of developing software 
(ignoring the whole thing about spec driven development, etc) is that:
 
1. Your favorite AI tool generates the feature or fix as the case may be, running its own checks that you may have defined/configured,
   your test suite, etc
2. You, human, verify it via manually looking at the change to make sure it makes sense
3. Go back to (1) when a new bug/feature request comes in
 
The idea appears to be that, that this workflow/process is _sufficient_ to ship the bug fix or feature and understand what's happening. I suppose 
if we didn't care about understanding, we would completely bypass (2) and not bother with code reviews, etc. But there appears to be some sort of
a realization and consensus in the broader industry that we need to at least perform (2), just in case and also continue to understand
the changes that are being made.
 
Overall, I think that's just a false sense of security we are trying to give ourselves. When I do it myself, I know that's what I am doing. 
I am not fooling myself that I am understanding what just happened. So, to summarize the point I am trying to make here is:
 
_verification is neither a gain of knowledge nor understanding_
 
Knowledge gain or understanding happens when one is actively involved in something, churning out the CPU that all humans are born with. 
Without that, we are just pretending that we understand something or know something. Peter Naur in his essay "Programming as theory building"
written in 1985 wrote:
 
> Accepting that programs will not only have to be designed and produced, but also modified so as to cater for changing demands, 
> it is concluded that the proper, primary aim of programming is, not to produce programs, but to have the programmers build theories 
> of the manner in which the problems at hand are solved by program execution.
 
According to Peter Naur, thus, "..but to have the programmers build theories of the manner in which the problems at hand 
are solved by program execution."  

I believe what Peter Naur is trying to convey here is the program is solving a real world problem
and the act of programming is how this program is solving the end problem. And the programmer, by building this program 
to solve the problem build a theory - an understanding of the problem that is being solved.
 
I do not think that verification is the way to build this theory, the theory is built when a programmer is an active participant in building the 
program. The full paper is viewable [here]( https://pages.cs.wisc.edu/~remzi/Naur.pdf) and there are various other aspects that are relevant to 
how I am viewing the onslaught of AI on Programming. I touch upon one of them later on around how a core fact
is that programs are written to be modifiable, and built upon incrementally.
 
Another article that I would like to refer to and touch upon is from the world of mathematics. This article, is titled 
[verification is not knowledge](https://blog.cosmos-institute.org/p/verification-is-not-knowledge) refers to an essay written in 
1994 [On Proof and Progress in Mathematics](https://arxiv.org/pdf/math.ho/9404236) among more contemporary resources.
 
From “Verification is not knowledge”, the following stands out as relevant to my post:
 
> Is science about humans achieving insight, or the archiving of verifiable solutions?
 
> One side prioritizes outputs. Progress is implied to be evident in verifiable proofs of longstanding 
> conjectures and cures for diseases, whether humans were involved in their making or not. The other side argues 
> that human understanding is paramount, because it drives integration of new findings into the canon, because it 
> shapes and inspires the next generation, and so on. But the first side, those who emphasize correct outputs, dismisses this 
> as gatekeeping or nostalgia.
 
> The problem is that if we all agree that outputs matter–that we do care about the solutions to longstanding conjectures, that 
> we do ultimately want to know how to cure diseases–then understanding appears as something separate. 
> It’s cast as a mental state that looks optional next to the cure or the proof itself, and becomes easy to dismiss as 
> a second-order constraint that we tack on because historically we’ve required it to arrive at the solutions in the first place.
 
> When defenders of understanding don’t dispute this separation, they immediately lose the argument. It becomes easy for the side that 
> prioritizes output to peg them as simply not trying hard enough to envision a new future. But the superficial framing of understanding 
> that we keep falling back on obscures deeper concerns that these examples share. They are less about anyone’s mental state than about 
> what happens when something goes wrong. Tao’s scenario turns on the possibility that the AI passed the trial by exploiting a 
> weakness in the trial itself. A paper whose authors can’t explain its claims leaves no one to consult if those claims fail.
 
 
"They are less about anyone’s mental state than about what happens when something goes wrong" – this is a statement that I see as the real crux 
of why I am really trying to understand my own focus on the loss of understanding when it comes to using AI tools for knowledge work of any kind.
 
 
> Where along the way did we come to believe that scientific value lies in correctness alone?
 
This again brings back to that specific point of current AI tools are fully capable of working software and perhaps even better than humans, 
but that’s not the point any more for me. I am not debating that, in my head, anymore. I have moved on and understood by trying out things that 
they are fully capable of generating correct work.
 
> This ideal feeds unrealistic expectations and keeps us from seeing that pushback against the rapid infiltration of AI output into 
> the scientific record is neither anti-AI nor anti-science. The stakes are bigger than any one debate or field. The value-free ideal 
> distorts how we go about seeking truth, causing us to mistake verified results for knowledge. It threatens the human capacities that 
> sustain science, causing us to see criticism and accountability as inconvenient overhead rather than the mechanics of knowledge production. 
> It leaves us confused about what understanding is, and consequently why it matters.
 
 
> Is what is true really so separable from understanding or accountability? 
 
> Can we trust the assertions of AI agents without obtaining direct understanding ourselves? 
 
> Assertions have social significance because we can hold the original author accountable for what was said. This is the sense of 
> understanding that matters most for science, that mathematicians want after the proof has been verified, and that Tao’s patient wants too: 
> results that can be interrogated and reconceptualized where needed, to avoid the perception of progress that fails to serve our goals.
 
 
> But when we rely on AI results we don’t understand, there is only the person whose name is on the result to turn to. This is the problem arXiv is 
> concerned with: no author can take responsibility for what they cannot understand, and hence they cannot respond to criticism by saying what it 
> rests on, or whether it should be withdrawn. In other words, formal authorship survives while substantive authorship weakens. And so we lose the 
> potential for transformative criticism, which is what sustains our notions of “objective” results in the first place.
 
> we continue to appeal to value-free ideals that frame correctness as all that matters, we will keep building tools that prioritize answers while neglecting the truth-seeking and understanding of the people who can make them count.
>

The above passages tie in to the accountability aspects of generated work. Who is accountable for it? I, when faced with very thorough analysis
from someone I know uses AI for his work, am in two minds - who should I ask the hard questions? Can I ask the hard questions to the person who i
know used AI to come up with the analysis? I guess I can, since he is the one presenting it to me.
 
 
### Dignity of work
 
In the lecture, [The Tyranny of Merit](https://www.youtube.com/watch?v=m65067cigHI), Michael Sandel refers to the concept of
"Dignity of work". He is referring to it in the context of if meritrocracy is good enough for a fairer society. One of the points
that stood out for me in it, is that, who makes it to the top of their field relies on a lot of factors, and one of them
relevant to my post is that of the environment that allows one to put their best foot forward - and the possibility of getting
a chance. A possibility to have a fair go at it. 
 
Forces of THE silicon valley and the drip machines that it feeds appears to be telling us all that AI is going to lead to an overall 
uplift in people's lives. That people are going to be spending more time building their own products, or anything else that they might 
want to be really doing with their time than what they are doing today. Besides the fact that they
appear to know what everyone wants, when it's hard to know even oneself, there is an inherent meaning in actually working, for most
people. I am one of those people. I like working for my results. So, I am not yet sold on the fact that "English" is the only
programming language we need. I am not sure if I would have felt differently had I not started programming 20+ years back, but
i am using myself as the laboratory - and that means, I take value and pride in my ability to work hard for my results. And AI
tools, if I am not intentional, can strip me off that dignity of working for my results.
 
This New Yorker article, titled [Shhould the classroom be like the gym?](https://www.newyorker.com/culture/the-weekend-essay/should-the-classroom-be-more-like-the-gym)
is more leaning towards this sort of idea of the process being what people are attracted to mostly. Why have a gym when you can have fork lifts to lift weights? 
Because the idea is the training, the lifting is the goal, the process of lifting is what people go to the gym for. So, when one goes into the classroom,
it is to learn the process - the method to solve problems, the method to find solutions, not the solution itself. 
 
I feel like I am not stretching this theme to my feeling about AI tools for programming or other knowledge work, the process of producing the output
is as important to me, as the output itself. I simply cannot value the output more than the process, without reaching a point of compromise with myself.
That compromise can sometimes me - what would I like to achieve now - is it the result or the process of producing the result? What would i like to focus
my learning on now - is it the UI design or the backend engineering? 
 
Andrej Karpathy, one of the key voices in this AI world for various reasons, has [this post on X](https://x.com/karpathy/status/1756380066580455557) about 
learning where he says:
 
> on shortification of "learning" There are a lot of videos on YouTube/TikTok etc. that give the appearance of education, but if you look closely they are really just entertainment. This is very convenient for everyone involved : the people watching enjoy thinking they are learning (but actually they are just having fun). The people creating this content also enjoy it because fun has a much larger audience, fame and revenue. But as far as learning goes, this is a trap. This content is an epsilon away from watching the Bachelorette. It's like snacking on those "Garden Veggie Straws", which feel like you're eating healthy vegetables until you look at the ingredients. Learning is not supposed to be fun. It doesn't have to be actively not fun either, but the primary feeling should be that of effort. It should look a lot less like that "10 minute full body" workout from your local digital media creator and a lot more like a serious session at the gym. 
 
> You want the mental equivalent of sweating. It's not that the quickie doesn't do anything, it's just that it is wildly suboptimal if you actually care to learn. I find it helpful to explicitly declare your intent up front as a sharp, binary variable in your mind. If you are consuming content: are you trying to be entertained or are you trying to learn? And if you are creating content: are you trying to entertain or are you trying to teach? You'll go down a different path in each case. Attempts to seek the stuff in between actually clamp to zero. So for those who actually want to learn. Unless you are trying to learn something narrow and specific, close those tabs with quick blog posts. Close those tabs of "Learn XYZ in 10 minutes". Consider the opportunity cost of snacking and seek the meal - the textbooks, docs, papers, manuals, longform. Allocate a 4 hour window. Don't just read, take notes, re-read, re-phrase, process, manipulate, learn. And for those actually trying to educate, please consider writing/recording longform, designed for someone to get "sweaty", especially in today's era of quantity over quality. Give someone a real workout. This is what I aspire to in my own educational work too. My audience will decrease. The ones that remain might not even like it. But at least we'll learn something.
 
I am tying this to the the heading on "dignity of work" here because really, it is me respecting myself when I choose to actually put in the work
to learn something, rather than feeling, like I am learning something, or actually achieving any kind of knowledge update/growth when I am not doing
it by putting in the minutes and hours to learn something.
 
Hence, I control my diet and eat healthy and also work out to stay healthy. The dieting and eating healthy needs intentional efforts everyday,
it requires intentional planning every day to achieve the final result, staying healthy. I am not looking for shortcuts there. Life is hard, but,
I choose to not take shortcuts in certain aspects of my life, and one of them is learning and claiming to know what I know, because I respect myself
more that way.
 
 
## Working with generated code while aiming for non-duality
 
So, for me I think I have zoned in on the following one line statements summarizing the issues, 
I have been mulling over:
 
1. The loss of understanding of what I am doing
2. The loss of inherent dignity of doing the work itself and playing a role in the result, and thus 
   not take an inherent pride and accountability of the work
3. The feeling of alienation with the system I am building
 
The third point I believe automatically results from (1) and (2). 
 
The [Your Brain on LLM](https://www.brainonllm.com/) study describes explicitly (2) and (3) being reported
by the participants who used LLM for their essay writing.
 
So, what am I trying to do to help me prevent (3), and feel a certain oneness with the work I am doing?
The oneness that results in understanding, a certain feeling of achievement at the result being a result of
my own work and a certain familiarity and participation in what I am spending a lot of my waking hours doing.
 
 
Going back to Peter Naur’s abstract from his paper:
 
> Accepting that programs will not only have to be designed and produced, but also modified so 
> as to cater for changing demands, it is concluded that the proper, primary aim of programming is, 
> not to produce programs, but to have the programmers build theories of the manner in which the 
> problems at hand are solved by program execution.
 
The kind of code bases I have in mind are those that are long lived. Throwing away the idea that humans are not going to be involved
at all in the code modification process, what can a human do to continue co-working with generated code? 
 
In [Making things hard on yourself, but in a good way: Creating desirable difficulties to enhance learning](https://psycnet.apa.org/record/2011-19926-008),
the authors propose that introducing "desirable difficulties" into the learning process might enhance the learning process. Bjork and Bjork refer to the
difference between performance and learning,  retrieval strength and storage strength. Perhaps the only relevance, a very key one that I found was
when I reflect back to my previous post on friction as a way to learn things, it was really informally stating what my own experience and
preference for learning things are - which Bjork and Bjork have formalized in a more pedagogical, controlled environment. 
 
I am exploring the idea of using a new requirement of my code or a bug I have come across to help me learn more about a code base. This is very
similar to how when someone joins a new project or team, the easy bugs, the good first issues are the ones that someone picks up to start
becoming familiar with the code base.
 
The other idea that I am exploring adjacently is that of ideas from "chaos engineering" to automatically introduce faults in a codebase and 
then manually force oneself to fix that issue.

## How to learn or teach yourself to lead to understanding?

One key aspect that's implicit in the proposals above is the proces of how does one approach learning of any new concept? This is nothing
specific to working with generated code.

I came across this paper [Cognitive Apprenticeship: Making Thinking Visible](https://www.psy.lmu.de/isls-naples/intro/all-webinars/collins/cognitive-apprenticeship.pdf).
It was published in the 1991 issue of the American Educator. Collins, Brown and Holum proposes an idea of learning
based on apprenticeship. They propose "Principles for designing cognitive apprenticeship environments":

1. Content
2. Method
3. Sequencing
4. Sociology

I feel like there is something in here that can be borrowed when learning in an AI assisted environment.

The suggestions for "Sequencing" especially stood out to me, because I have personally always approached my learning
and consequently educating/teaching. I wrote [On my learning style and a new book!](https://echorand.me/posts/on-my-learning-style/)
5 years back describing how i have without learning from someone, identified that i love learning about the big picture first:

> My approach to learning after the first 10-12 years of cramming in early schooling years to get good scores in exams have been 
> really to build things first and then seek out the finer details of what constituted the building

I feel the sequencing principle of "Global before local skills" really is describing this.

In "Method", "Exploration" is a principle proposed - where the teacher invites students to pose and solve their own problems.
I am thinking perhaps, one can be their teacher - when working with AI generated code and this ties to the idea of introducing
desirable difficulties.

## Summary

This post describes really a braindump, but hopefully some coherence is found. I am trying to reach a certain point of
co-existence, rather than a complete surrender or a complete dismissal.