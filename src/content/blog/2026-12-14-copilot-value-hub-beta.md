---
title: "Copilot Value Hub is in beta: my try at measuring what AI coding tools are worth"
date: 2026-12-14T09:00:00+01:00
description: "I wanted to write a recommendation doc on measuring the value of GitHub Copilot. I ended up building a website instead. Here's the story, how it works, and how you can try the beta."
tags: ["GitHub Copilot", "AI adoption", "DevEx", "Metrics", "Side project"]
---
**TL;DR:** I built [Copilot Value Hub](https://mohamedsahbi.com/copilot-value-hub/), a free and open-source website that helps developers, teams, departments and projects see what GitHub Copilot brings them. It's based on 28 KPIs from research and from people who have done this before, and it runs completely in your browser. This is a beta version, so I'd really like your feedback.

## The question I kept getting

As the (former) product owner of GitHub Copilot at work, I heard the same questions from team leads and directors almost every week. How many people use it? How do they use it? And how can we measure the added value?

The first two we could answer, step by step. We started with an internal Power BI dashboard. Then we adopted the [Copilot user-level statistics viewer](https://asizikov-demos.github.io/copilot-user-level-statistics-viewer) that Anton Sizikov built, and connected it to Entra ID for our users and teams (I wrote about [pulling the usage metrics with a GitHub App](/2026/10/27/copilot-usage-metrics-with-a-github-app/) before). And since Rob Bos launched his [AI Engineering Fluency](https://xebia.com/blog/ai-engineering-fluency-tracking-ai-coding-habits/) extension, we've recommended it to our developers, so each of them can see how they actually work with AI.

The third question was harder. What value does Copilot add? I didn't want another "hours saved" number. I wanted something a team lead can use in a retro, and a director can show to finance without being torn apart.

## GitHub Universe and after

That was my personal mission at [GitHub Universe '26](/2026/10/31/github-universe-26/). I went to every session I could find about adoption and measuring value, and I asked the speakers and other experienced users how they do it. My notes are in [Making Copilot work at scale](/2026/10/31/making-copilot-work-at-scale/). Short version: nobody has the magic number, and teams that chase one metric usually regret it.

After Universe, Rob and I had a call on the same topic to see what other companies are doing. By then I had a long list of tips.

The problem was that most of the advice assumes GitHub is your one platform. For us it isn't, and most of our code isn't hosted there yet. I'm pretty sure we're not the only ones.

## From a document to a website

My first idea was to write a recommendation toolkit. What to measure, how to measure it, what to do with the results. Then I stopped and thought: it's 2026, do people really want another doc or PowerPoint to follow? Probably not. So why not put it in a website people can just use?

I tried it quickly with Microsoft Copilot Cowork, and the first demo looked promising. So I kept going, and two weeks later here we are with a beta.

This was a very different way of working than [Buzzword Bingo](/2026/12/04/building-buzzword-bingo-with-agentic-ai/), which I mostly built from my phone. Here I worked from my laptop on a full solution, with AI agents as my team and me in the driver's seat.

It took a lot of research and discussion, millions of tokens, plenty of coffee and late nights, almost 60 ADRs and a plan to get to the first alpha. I tested it, threw out what didn't work, and that became the beta you can try today.

## How it changed in two weeks

The first version (the alpha) was very different. It had tabs for a self-assessment, a team board, investment, fluency and your data. The self-assessment alone had 42 questions, because I tried to cover everything users had told me they wanted. When people tried it, it was simply too much to ask.

The beta asks much less. You start with six quick questions, about a minute, and get a first result. If you want a sharper picture you can answer eight more, plus four that the KPIs need (time saved, whether you feel safe to experiment, how much time goes into managing AI output, and how much time you get to learn) and a few optional ones where you describe your situation in your own words. Everything else comes from files you probably already have. And the tabs turned into four boards, one per question.

The old version is still online as [the classic version](https://mohamedsahbi.com/copilot-value-hub/classic/#/explore) until the beta feedback is in. If you see something there that you'd like back, let me know.

## One solution for everyone

When you open the site, it asks what you want to know, and sends you to one of four boards:

![The start page: four questions, one board each, and a Try the demo button](/images/posts/copilot-value-hub/start.png)


| Board | For | What you get |
| --- | --- | --- |
| Where am I with AI? | Developers | Where you stand and tips for your next step, from your answers and your files |
| How is my team doing? | Team leads | How the team uses AI, how people feel about it, and whether reviews are slowing down |
| Is AI paying off? | VPs and directors | What you spend, what you get back (as a range), and the break-even point |
| How is AI helping my project? | Project leads | Output and quality for the repositories of one project |

Each board has a "Try the demo" button with invented data, so you can look around before loading anything of your own. Here's the team board with the demo loaded:

![How is my team doing? with demo data: the team's phases at the start and now](/images/posts/copilot-value-hub/team.png)

## The 28 KPIs, and why numbers aren't enough

Behind the boards are 28 KPIs. I took them from studies, industry reports (DORA, DX, Gartner, Atlassian and others) and four Universe sessions, and graded each source by how strong the evidence is. They follow one chain, from investment to adoption, depth of use, output and finally outcome, with a separate view on how people experience it.

Honestly, getting numbers was never the hard part. Exports and APIs give you plenty. The hard part is reading them. A number on its own tells you very little about a person or a team, and it's way too easy to judge people on it. So when I put the KPIs together, I made sure empathy and the human side are part of it. A few examples of what that means in practice:

- Numbers come in pairs. If merged pull requests go up, you see right next to it how long they wait for review and how big they got.
- Each number tells you how sure it is: straight from an export, calculated, or estimated by people themselves.
- A team is compared with itself over time, never ranked against other teams.
- Return on investment is shown as a range, and only after you say how much of the saved time really turns into delivered work. Saved time alone isn't value.
- People's own words are shown next to the data. It's meant for coaching, not for performance reviews.

![Is AI paying off? with demo data: work delivered, time to ship, failed releases and time saved, each with how sure it is](/images/posts/copilot-value-hub/value.png)

Privacy was a big one for me too. Developers are careful about being measured, and I get why. Everything runs in your browser and nothing gets uploaded. Teams share their files in a Circle, small teams are grouped together so nobody stands out, and I don't host anyone's data.

## One phase scale for every tool (up for discussion)

This one took me the longest to think through, and it's the part I'd most like people to challenge.

To say how deep people go with AI, you need some kind of phases. But everyone defines them differently. GitHub has its own adoption phases, only for GitHub Copilot. Microsoft's Frontier Firm phases describe whole organisations, not people. JetBrains Research has levels of delegation per task, and GitLab has a maturity ladder for teams. Claude Code and Cursor give you usage data but no phases at all. And most companies use more than one tool.

So I tried to come up with one scale that works for any tool. It describes how much work a person hands to AI, not how skilled they are:

| Phase | What it means |
| --- | --- |
| 0 Not engaged | Hasn't really used it in the last 28 days |
| 1 Assist | Completions or chat: AI suggests, you write |
| 2 Pair | An agent edits files in your editor, step by step |
| 3 Delegate | You hand off a whole task: the CLI, the cloud agent or code review |
| 4 Orchestrate | Several agents or surfaces working for you |

Each tool's own labels are translated to this scale and shown next to it, never instead of it. A few choices are deliberately different from GitHub's: people who only use chat count as Assist, and agent mode in the editor is its own phase (Pair) instead of being lumped together with completions, because the two feel very different in practice. Phases are never averaged, and a higher phase isn't automatically better for every task. That's why it always sits next to output, quality and how people feel.

Is this the right split? I honestly don't know yet. It's my best attempt with what's out there today, and I'd love to hear how you define it.

## How it's built

```
 Your computer                                  Your browser
 AI agent (GitHub Copilot or Claude Code)              Copilot Value Hub (static site)
   + skill kit                                    checks each file
     ├─ AI Fluency CLI ──► fluency.json ──┐       calculates the KPIs in memory
     ├─ Azure DevOps / GitHub ──► delivery.csv ─┼──► four boards
     └─ your profile files                │       nothing is uploaded or stored on a server
 GitHub usage export (from an admin) ─────┘
```

The site itself is a small React and TypeScript app built with Vite. It's just static files, so it runs on GitHub Pages or any web server you like. There's no backend, no database and no login.

Instead of connecting to your systems, it reads files you load: GitHub's Copilot usage metrics export, the AI Engineering Fluency export, profile files from your team, and a delivery file. Each file is validated before anything is shown.

To make those files, there's a skill kit for your AI agent. It works with GitHub Copilot and Claude Code, and it has two jobs. "Gather my files" runs Rob's fluency command and puts your files in one folder. "Make my delivery file" counts merged pull requests, their size, how long they wait for a first review, how many were merged without one, and production deployments, per team and per week. It works with Azure DevOps and GitHub, uses your own login, and only writes counts, no names.

I did look at doing the counting through MCP servers. For thousands of pull requests it's slow, it burns tokens and it sends raw data to the model. So the agent asks the questions and runs a script, and the script does the counting.

If your company wants to host it, every release comes as a zip with checksums. The public site counts page views with GoatCounter (no cookies, no names, no numbers from your files). Self-hosted copies count nothing.

## How to start

1. Open [the site](https://mohamedsahbi.com/copilot-value-hub/) and click "Try the demo" on any board.
2. Read the one-page [tester guide](https://mohamedsahbi.com/copilot-value-hub/#/beta). It explains which files each board needs.
3. If you're a developer, answer the questions on "Where am I with AI?". If you want more, install the skill kit from that page and ask your agent to "gather my files for Copilot Value Hub".
4. If you lead a team, collect your team's profile files in a Circle and ask your agent to "make my delivery file".
5. If you're responsible for the budget, add the GitHub usage export and type your costs on "Is AI paying off?".
6. Then tell me what you think with the feedback button in the app. It opens a [GitHub issue](https://github.com/MohamedSahbi/copilot-value-hub/issues), so please don't paste names or real numbers.

The code is on [GitHub](https://github.com/MohamedSahbi/copilot-value-hub) under the MIT licence.

## Limitations

It's a beta, and some things are simply not there yet:

- **Files move by hand.** There's no shared storage on the public site. Each developer fills in their part and sends their profile file to their team lead. The lead loads the team's files, saves a team pack and sends it on to their director or VP. It works, but it's manual, and history only exists in the files people keep.
- **Nothing is saved in the browser.** Close the tab and your data is gone, so save your files.
- **The usage export needs an admin.** GitHub's Copilot usage export comes from an organisation admin. A developer who wants their own rows has to ask for them.
- **Delivery data comes from Azure DevOps and GitHub only.** No GitLab, Bitbucket or Jira yet.
- **GitHub Copilot first.** Other AI tools aren't read yet (see below).
- **Some numbers are self-reported.** Time saved and how people feel come from their own answers, so they're labelled as estimates, and small teams are grouped together.
- **English only** for now.

## What's next

Your feedback comes first. What's unclear or missing gets fixed before any new board. After that:

- Support for other AI tools. Most companies I talk to use a mix, and so do I (GitHub Copilot and Claude).
- A privacy pack for works councils and privacy officers.
- A self-hosted version, where a company keeps its Circles in its own Azure storage, later with Entra ID login.

## Thanks, Rob and Anton

I wouldn't have started this without Rob Bos and Anton Sizikov. Anton's statistics viewer gave our leads their first real view of usage. Rob's AI Engineering Fluency extension showed developers how they actually work with AI, and he also took the time after Universe to talk this through with me. They both built something for a problem everyone knew about, at a time when nothing else was out there. That's what pushed me to build the next piece. Thank you both!

## Want to help?

The code is public, and I'd be happy to get help and new contributors. If you have an idea, found a bug, or know a study or a metric I missed, open an [issue](https://github.com/MohamedSahbi/copilot-value-hub/issues). If you want to build something, like a reader for another AI tool or support for GitLab or Jira in the delivery file, have a look at the [repository](https://github.com/MohamedSahbi/copilot-value-hub). The decisions are written down as ADRs, so you can see why things are the way they are before you start.

If you try the beta, I'd love to hear from you, good or bad: [try it here](https://mohamedsahbi.com/copilot-value-hub/) and [leave feedback here](https://github.com/MohamedSahbi/copilot-value-hub/issues).
