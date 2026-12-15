---
title: "Should I learn the legacy tool when I can build my own?"
date: 2026-12-15
draft: false
tags: ["agentic-ai", "tooling", "r&d"]
---

I bet your R&D team has a few tools that nobody outside your company has heard of. There is hardly any documentation, forget YouTube tutorials. You cannot put them on your resume. Still, these tools can get the real work done, maybe with some discomfort.

So in the age of agentic AI, should you learn these legacy tools, or simply code one yourself?

Earlier, this was an easy question. You HAD to learn the tool. Maybe you complained, maybe you developed some clever workarounds, but you eventually learned it. Building your own tool meant weeks of work for something only YOU would use.

Now you can build a tool in matter of hours. But should you? I use five questions to decide.

### **1. How long does learning take, compared to building my picture-perfect version?**

Learning has a fixed one time cost. Building the tool is recurring cost, which increase with time. Agents give the first 80% almost free, but maintenance becomes expensive. If you do this work twice a year, neither option pays back. If it is in your daily workflow, a tool fitting your intuition can return the investment quickly.

### **2. Do I know why it works this way?**

Legacy tools are full of safety nets. [Chesterton's fence](https://fs.blog/chestertons-fence/) says: don't remove a safety net until you know why it was built. Some of these safety nets come from real physics, some from one customer incident in 2014. When you rebuild the tool, you loose these safety nets. Eventually you have to rebuild these safety nets, and congratulations on reinventing the wheel.

### **3. Does anyone else depend on it?**

[Hyrum's law](https://www.hyrumslaw.com/) says that with enough users, every observable behaviour will be depended upon by somebody. Your coworker's script may need the behavior you call a redundancy. If you are the only user, replace freely.

### **4. Does it still fit the requirements it serves?**

This one is quite common. My team has a 1.4 GB repository, out of which only        20 Mb is relevant to me. You see, if legacy tools are shaped around requirements that expired years back, then a rewrite makes sense. But if the requirements are still alive, the awkwardness may be the price of covering them.

### **5. Am I sure about the future ROI of my tool?**

Your version fits you perfectly today. Will it still fit after two years, when your role changes? Who maintains it when you move on? Be careful, you may not be building an asset. You may be building the next legacy tool.

#### **Bonus: does the old tool create conversations?**
"Ask Neeraj, he knows the in and out of this tool."

That sentence is not only about a tool. It is people talking to each other because the tool is complex and full of unexplainable things, and those conversations spread context. If everybody builds a personal tool, the conversations stop, and we get many flavours of the same tool, each understood by one person only. [Conway's law](https://www.melconway.com/Home/Conways_Law.html) works here too: the tools mirror how little the team talks.

## So, learn or build?

Learn when others depend on it, when you don't yet understand its reasons, or when the need is occasional. Build when requirements have moved on, usage is daily, and nobody else is affected. Either way, write down why the old tool behaves like it does. That knowledge is what walks out of the door when people leave.

## References

- [Chesterton's Fence: A Lesson in Thinking](https://fs.blog/chestertons-fence/), Farnam Street
- [Hyrum's Law](https://www.hyrumslaw.com/), Hyrum Wright
- [Conway's Law](https://www.melconway.com/Home/Conways_Law.html), Melvin Conway
- [The WyCash Portfolio Management System](https://c2.com/doc/oopsla92.html), Ward Cunningham, on technical debt
- [Malleable software](https://www.inkandswitch.com/essay/malleable-software/), Ink & Switch
- [Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/), Joel Spolsky
