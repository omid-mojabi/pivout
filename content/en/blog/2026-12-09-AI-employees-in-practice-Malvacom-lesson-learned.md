---
title: "AI Employees in Practice"
date: 2026-12-09
draft: false
thumbnail: "/images/blog/2026-12-09-Mobilix-Agentic-AI-Emplyees-thumbnail.png"
tags:
  - AI
  - Agentic AI
  - Software Governance
  - IT Governance
  - Mobilix
---
## Lessons learned from Malvacom

![Malvacom team's presentation on working with intelligent agents as colleagues](/images/blog/2026-12-09-Mobilix-Agentic-AI-Emplyees.png)
On Wednesday, November 4, 2026, at an event organized by [**Blue Science Park**](https://www.bluesciencepark.se/) in Karlskrona, **Eric Anderbjörk**, together with two colleagues from [**Malvacom**](https://malvacom.com/), gave a presentation about AI colleagues, how they use them internally and how they sell them to customers. He introduced their group of companies, which includes an innovation holding company, Malvacom as the software consulting firm, [**Mobilix**](https://mobilix.io/) (software and payment solutions for public transport in Sweden) and a lab for selling AI colleagues. In the presentation he explained that working with chats like **ChatGPT** or **Claude** is in fact acting inside a static window: you ask a question, get an answer and carry on with the next steps yourself using the answers. An AI colleague, by contrast, is placed in a working context, acts autonomously, picks up tasks on its own and sees them through.


## Onboarding an AI colleague like hiring a new employee

To bring in an agentic AI colleague the way you would new employees, you first need to onboard it into the context of the work it is going to do. Typically this covers the following:
- **Triggers:** for example, how it should pick up a ticket or task from communication channels or digital work systems.
- **Role:** a job description and limits, covering what the agent can do and what it is not allowed to do.
- **Tools:** introducing and giving access to the tools it needs, such as project management, storage spaces and other internal systems.
- **Memory:** giving the agent data it can use to manage its tasks and to learn from successes and mistakes along the way.
- **Supervisor:** connecting the AI colleague with a person who guides and controls its work.

## Meet the AI colleagues and how they work

They introduced several AI colleagues they work with on a daily basis. A personal assistant named **Aida** manages meeting notes and the calendar in the company's internal work, coordinates meetings and drafts replies to emails. A company lawyer agent follows up on and reviews contracts, an internal web management agent runs the company's websites, and an AI developer has recently taken over the role of a programmer. Aida also works on a bus stop inventory project in northern Sweden and, in addition, acts as a travel guide and customer support, talking with travelers over chat and phone. She has another AI colleague named **Bella**, who finds booking requests in emails and drafts replies, but a human approves what is finally sent. After a month in operation, all messages and emails have gone out to customers without needing any changes.

## Two new products from Mobilix

The presenters then went into more detail about Mobilix's two new products, **Kompass** and **Aida**. Kompass is the trip search service, implemented base on [**OpenTripPlanner**](https://www.opentripplanner.org/) and covering all Swedish public transport, where the user decides during use what a good trip is, for example in terms of the number of transfers, the walking distance to the stop, or the choice between train and bus. Aida is the conversational assistant available around the clock, which the traveler can talk to via chat, voice and phone. She knows the rules and skills needed to deal with customers, shows the source of her answers, sees where the bus is right now and accompanies the traveler all the way to buying the ticket. The next step is for Aida to also live inside ChatGPT and Claude as an integrated part of them, so that users can use her through those chats as well.

## Lessons learned from working with the developer agent

This part of the presentation offered interesting experiences of working with intelligent agents for an audience with a software development background. Based on the presenters' experience, defined processes usually turn into repeating loops when working with agents, which are agentified step by step. The maintenance process is one example and follows this cycle: the ticket comes in, is analyzed, a fix is proposed, gets approved and goes to production. The agent has the same access as a human and also sits in on team meetings, but cannot tamper directly with the code. Its behavior is governed by some instructions that can be considered as a **"constitution"** for agentic activities: the agent must not invent anything itself, should only carry out approved items in the backlog, should not guess unnecessarily but ask, and should work calmly so it does not stress the team. Results are saved in a log and memory, and a lock prevents two clones from working on the same ticket at the same time. To avoid becoming too dependent on parties outside the company, different models are used for different tasks, and the company's technical team has also developed a control station that monitors and trains the agents. Throughout, security and regulatory compliance are priorities, and a human must always be in control.

## Q&A with the audience

At the end of the presentation, the speakers answered some questions from the audience. Asked **how they sell the new products**, they said that you usually start by building a prototype in their own lab, after which the customer can take it over into their own infrastructure and run it themselves. Most of the time needed for such a deployment goes into review and alignment with regulations and regulatory matters, not into technical adaptation or development.

On the question of **acceptance among customers**, they answered that in their experience people with a technical background and developers are skeptical of this kind of collaboration and these products, while non-technical customers are more positive and do not see it as a threat, because they get a tangible experience of repetitive tasks being removed.

Another question concerned **maintenance versus building from scratch**. The answer was that, unlike human developers, who usually don't want to fix bugs in old systems and are always looking to build something new, developer agents perform better on legacy systems. However, the challenge of getting an overall view of a large system, and of documenting and changing it, still remains.

The last question was about the **cost of product development** compared with traditional approaches that rely on human developers. The presenters explained that to make working with agents cost-effective, they use cheaper models for simpler tasks and stronger ones for more complex ones, and that some of these frameworks even switch between cheaper and more expensive models automatically.