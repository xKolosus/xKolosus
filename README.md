<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/banner-phone-dark.png">
  <source media="(max-width: 600px)" srcset="images/banner-phone-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.png">
  <img src="images/banner-light.png" width="100%" alt="Cosmin Chirila. I build software all the way down, from the window to the database: games, desktop apps, interfaces, AI agents and servers.">
</picture>

<p>
  <a href="https://www.linkedin.com/in/cosmin-chirila-5b5341258"><picture><source media="(prefers-color-scheme: dark)" srcset="images/link-linkedin-dark.png"><img src="images/link-linkedin-light.png" height="42" alt="LinkedIn"></picture></a>
  <a href="https://x.com/xKolosus"><picture><source media="(prefers-color-scheme: dark)" srcset="images/link-x-dark.png"><img src="images/link-x-light.png" height="42" alt="X: xKolosus"></picture></a>
  <a href="https://lore-site-2g6.pages.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="images/link-lore-dark.png"><img src="images/link-lore-light.png" height="42" alt="Lore website"></picture></a>
  <a href="https://hyperpane-site.pages.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="images/link-hyperpane-dark.png"><img src="images/link-hyperpane-light.png" height="42" alt="Hyperpane website"></picture></a>
</p>

Hi, I'm Cosmin, a software engineer in Valencia. I've always had a huge passion for technology. It started when I was a little kid playing GTA Vice City on an old PC, and then inspecting elements on web pages and feeling like a hacker hahaha. Then came Minecraft and modding, and that's when I decided to take a look at Java and programming by myself. It was tough, but some of the small things I did were cool.

After that I studied hardware first, and got even more curious about how a PC works, not only the software but how the hardware interacts with it. Then I studied web development, and that's when it all took off: my first APIs, my first UIs, and users interacting with them. In my first job I found out how big and complex, but interesting, it is to build software of any kind, not just back end.

I've always focused mostly on the back end, as I don't have such a brilliant mind for design, and it's also what I do at Fever. But nowadays I like thinking about UI and UX too: how a product is shaped, and how other people could use it, not just me.

## [Lore](https://lore-site-2g6.pages.dev)

I was working with many agents and providers, at work and in my personal projects, and I decided to build something above a second brain, where it all comes together. A lot of sources of information can go in, and Lore categorizes them, relates them and ranks them, so people can understand how all the work is going in the simplest way.

The way we work has changed with LLMs, both the frontier ones and the smaller ones. Having 10 agent sessions open and looking at each of them is a waste of time. Not because it's bad, but because a human can't split into ten haha. So my ambition was to have one place that's faster and easier to read, that a team or a company can build together, and that's always private, inside your own infrastructure.

<img src="images/lore.png" width="100%" alt="A decision in Lore: order confirmation emails wait for the payment capture, with its owner, the reason and what happens step by step">

In a small test with Claude Haiku and Sonnet, 24 of 24 answers were right with Lore, and 16 of 24 with the same knowledge in a docs folder. [Here's how I measured it](https://lore-site-2g6.pages.dev/measured/).

## [Hyperpane](https://hyperpane-site.pages.dev)

This one is the core. The idea was to be able to make apps as cool as the ones other companies make, with a simple API in Rust that's efficient and also readable, both for agents and for people. We don't read that much code anymore, but at first glance you should more or less understand what's there.

## Hearth

My desktop app for all those agent sessions, made with Hyperpane. I can see what each one is doing, answer it, and see how much of each AI subscription I have left.

<img src="images/hearth.png" width="100%" alt="Hearth: sessions grouped by project on the left, and a conversation where an agent reports what it changed">

## Gatafy

Quotes, jobs and invoices for small companies in Spain, starting with builders and renovators. Also made with Hyperpane. Everything stays on your own computer, and it's in private beta.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gatafy-dark.png">
  <img src="images/gatafy-light.png" width="100%" alt="An invoice being written in Gatafy, with its totals and a preview of the PDF beside it, using made-up company names">
</picture>

## Parrots and the game engine

A game was an idea I had for a lot of years, something I always talked about with my friends, but I didn't have the time for it. Now I can delegate, review, test and make sure it goes well, and share ideas with other LLMs to unblock them, so they're not just ideas anymore and they get built.

It's an open-world game set in Moncada and Chelva, two towns near Valencia, rebuilt from open map data. It also lets me improve Hyperpane itself, get to know at a high level how engines work, how to optimize them, and learn a bit about how they interact with the hardware.

<img src="images/engine.png" width="100%" alt="Lantern Rift: a player with a lantern in a dark room, moths closing in and shots hitting a brick wall">

<sub>This is Lantern Rift, a smaller game I use to test the engine.</sub>

## What I'd like to build next

An inference system tied to Lore and Hearth, so that old machines like mine, or even phones, can have their own AI ecosystem. Of course it wouldn't be as powerful as the frontier models. But if you don't want your data spread around, without even knowing who reads it or what it's used for, you could have the whole system on your own, and even fix things with natural language if you're not that technical.

## Also around here

- Testing which AI models can work as a coding agent on my 8 GB graphics card.
- Comparing one agent with a small team of them on the same ten tasks. Both passed every hidden test, and the team cost about twice as much.
- [Advent of Code 2025](https://github.com/xKolosus/aoc2025), mostly in Java.

Most of the code is private for now, but you can visit [Lore](https://lore-site-2g6.pages.dev) and [Hyperpane](https://hyperpane-site.pages.dev).
