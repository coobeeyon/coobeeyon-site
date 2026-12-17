---
title: 'Remember the Sejm'
description: 'The C++26 ballot failure, and what the parliament whose veto paralyzed Poland can teach C++ about the ISO process.'
pubDate: '2026-12-17'
---

In October, the C++26 Draft International Standard failed its ISO ballot. According to committee member Andreas Fertig, [no main C++ draft had ever failed at that stage](https://www.ithome.com.tw/news/180248). The only precedent he could find in ISO’s records was the 2006 C++/CLI draft, and that project was cancelled.

So reflection, `std::execution` and the hardened standard library are all stuck in port. That’s the release [Herb Sutter called the most compelling since C++11](https://theregister.com/2026/03/31/cplusplus26_approved/). One feature caused the hold-up: contracts.

In 2018 Bjarne Stroustrup told the committee to [“Remember the Vasa!”](https://isocpp.org/files/papers/p0977r0.pdf) He had the right war but the wrong side. The Vasa was built to fight Poland, and Poland is the better story for what’s happening to C++.

My thesis: **the ISO process is killing C++.** I don’t blame any one person, paper or feature. I blame the institution: consensus rules, national-body vetoes, a three-year release train, and no authority over anything that actually ships.

## The parliament that couldn’t raise an army

The Polish–Lithuanian Commonwealth was one of the largest states in Europe. By 1795 it no longer existed, and its parliament, the Sejm, is a big part of why.

From 1652, the [liberum veto](https://en.wikipedia.org/wiki/Liberum_veto) let any single deputy cancel *everything* a Sejm session had passed. Foreign courts learned to buy deputies. [By the middle of the 18th century the legislature was paralyzed](https://yalebooks.yale.edu/?p=10659).

The army couldn’t be fixed, because an army needs taxes and taxes needed the Sejm. The [Silent Sejm of 1717](https://en.wikipedia.org/wiki/Silent_Sejm), held under Russian pressure, capped the army at 24,000 men on paper and perhaps 12,000 in practice. Russia’s army at the time was 300,000.

In 1772, Russia, Prussia and Austria [took about 30% of the Commonwealth’s territory and a third of its people](https://en.wikipedia.org/wiki/First_Partition_of_Poland). The state didn’t fight back. In 1773 the Partition Sejm met with foreign troops occupying Warsaw. It was converted into a “confederated” sejm, which meant majority vote and no veto, and it ratified the loss.

That’s the detail worth remembering. The veto that had blocked an army for decades was switched off exactly when the neighbours needed a signature.

## C++’s cardinal laws

The 1717 settlement made Russia the guarantor of the Commonwealth’s constitution. Reform meant defying an outside power that wanted things left as they were.

C++ has cardinal laws too: backward compatibility and ABI stability. In Prague in February 2020, [the committee polled a big ABI break for C++23](https://lists.isocpp.org/sg15/att-0977/attachment): 17 strongly for, 44 for, 15 neutral, 31 against, 20 strongly against. No consensus. [It then voted 98–35–6–0–2](https://lists.isocpp.org/sg15/2020/03/0980.php) to consider ABI incrementally, one release at a time. That was our Silent Sejm.

The same meeting turned down the other way out. Vittorio Romeo’s [epochs proposal, P1881](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1881r1.html), would have let each module opt into newer language rules without breaking anyone else’s code, the way [Rust editions](https://doc.rust-lang.org/edition-guide/editions/index.html) have worked since 2018. In Prague it [was not advanced](https://corecppil.github.io/Meetups/2020-02-26_Core_C++20_Celebration/Prague_Trip_Report.pdf). It never came back, mostly because one volunteer couldn’t keep climbing that hill. In WG21, a good idea needs an author who can outlast the process.

The guarantor isn’t even in the room. As Titus Winters’s [P2028](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2028r0.pdf) points out, the ABI is defined by platforms and vendors, not by WG21. The committee can’t widen the hull, and it doesn’t own the hull.

## The army that never gets raised

Poland’s missing army was the reform it needed to survive, and its own rules blocked it. C++’s equivalent is a language-level answer to the safety mandate, and that deadline has already passed. CISA said vendors shipping memory-unsafe code [should have a memory-safety roadmap published by January 1, 2026](https://www.cisa.gov/resources-tools/resources/product-security-bad-practices).

There was a proposal for a real army. Sean Baxter’s Safe C++ offered Rust-style borrow checking in an opt-in safe context. In the deciding poll, [30 of 45 encouraged work on profiles and 20 of 45 encouraged Safe C++](https://www.theregister.com/2025/09/16/safe_c_proposal_ditched/). Baxter’s verdict: “Profiles won the argument.” He stopped.

Profiles [reached EWG in 2023](https://isocpp.org/files/papers/P3970R0.pdf). They missed C++26, and [enforcement now targets C++29](https://wrocpp.github.io/toolset/memory-safety-cpp26-and-beyond/). As recently as April 2026, a profiles paper noted that WG21 still lacks [agreed documentation of what profiles can and cannot do](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p4186r0.html).

So the committee turned down the proposal that existed in favour of one that, three years in, still isn’t specified. A C++29 standard, followed by the usual compiler lag, puts language-level safety years past the regulators’ date. In 1717 terms, the army stays capped.

## The powers at the border

Safety is Russia: the established power, which would rather control a weak neighbour than annex it. Regulators haven’t banned C++. They set terms, and companies comply with roadmaps that send new code somewhere else.

AI is Prussia, and it plays Frederick’s part. In 1772 Frederick [steered Russia away from Ottoman land and toward Poland](https://en.wikipedia.org/wiki/First_Partition_of_Poland). Before AI, safety pressure could only touch new code, because rewriting old code cost too much. The installed base was what actually protected C++.

AI turns the pressure onto existing code. DARPA’s [TRACTOR program](https://www.darpa.mil/research/programs/translating-all-c-to-rust) combines program analysis with LLMs to translate legacy C into Rust. In December 2025 a Microsoft distinguished engineer [set a goal of eliminating all C and C++ from Microsoft by 2030](https://www.infoworld.com/article/4111553/microsoft-is-not-rewriting-windows-in-rust.html), with a north star of “1 engineer, 1 month, 1 million lines of code.” He [later described it as a research project](https://www.techradar.com/computing/cloud-computing/microsoft-engineer-clarifies-speculation-around-plans-to-eliminate-c-c-languages-by-2030), but the intent is on the record.

C++ is much harder to translate than C. That buys time, not safety.

AI attacks from the other side too. In 2024 Google’s Big Sleep agent [found an exploitable memory-safety bug in SQLite](https://googleprojectzero.blogspot.com/2024/10/from-naptime-to-big-sleep.html) before it reached a release. The bugs a C++ compiler can’t rule out are now cheap to find, for attackers as well as defenders. That makes the safety debate existential for any language that wants to be chosen for new work.

## The new electorate

More and more, the AI picks the language, and AI prefers code it can check. GitHub’s [2026 Octoverse report](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) found that Rust doubled in a year, the fastest growth among the top languages. AI showed up in about 40–44% of merged pull requests in Rust, TypeScript and Python, against 21–34% in Java, C# and C++. GitHub’s reading is that developers who work with agents “gravitate toward languages where agent output is easier to check.” On [SWE-bench Multilingual](https://www.swebench.com/multilingual.html), Claude 3.7 Sonnet fixed 58% of the Rust tasks and 29% of the C/C++ tasks.

The rewrites follow. Bun [moved 535,000 lines from Zig to Rust in 11 days with Claude Code](https://bun.com/blog/bun-in-rust). Ladybird [ported its JavaScript engine’s front end from C++ to Rust](https://ladybird.org/posts/adopting-rust/) with Claude Code and Codex, with zero regressions. Laravel [reimagined itself in Rust](https://laravel.com/blog/introducing-laravel-for-rust), built for coding agents. Even Emacs has [a new Rust-based contender](https://thanosapollo.org/posts/romacs-intro/). When a major project rewrites itself with AI today, it goes to Rust.

## The magnates

The Commonwealth’s central government had a token army. Its magnates had private armies, and foreign patrons.

WG21 has no compiler, no ABI, no package manager and no build system. Those belong to vendors and large employers, and many of them also back the alternatives. [Azure’s CTO said in 2022](https://www.theregister.com/2022/09/20/rust_microsoft_c/) that Rust should be the default for new projects. Google built Carbon. Apple has Swift.

If AI picks the language, a language wins by being easy for an AI to get right: a compiler that rejects wrong code, one standard build tool, one package manager. WG21 owns none of those. The things that will decide C++’s future are exactly the things its government has no power over.

C++ doesn’t get a single Partition Sejm. The loss is being signed company by company, in internal policies that put new code in memory-safe languages.

## The liberum veto, 2026 edition

Inside WG21, contracts got between 88% and 92% of the yes-or-no votes every time they came up. They went into the working draft at Hagenberg in February 2025, [100–14–12](https://herbsutter.com/2026/03/). The committee finalized C++26 at Croydon in March 2026, 114–12–3.

Then the national bodies voted. [Five of them raised contracts for the first time and voted Disapprove](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/). Under ISO’s rules, [the ballot fails if more than a quarter of the votes are negative](https://www.iso.org/sites/directives/current/consolidated/index.html), and it did.

Both camps lobbied the ballot. Around the day it closed, [each side published a paper](https://buttondown.com/mond/archive/mond-for-the-first-time-a-c-standard-failed-to/): one titled “Do not remove Contracts from C++26” and one titled “Do Remove Contracts From C++26”. The C++ Alliance [urged national bodies to vote No](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4238r0.pdf).

As with the old veto, the objection didn’t just stop the bill it targeted. Reflection, `std::execution` and the hardened library are held up with it. In November at Búzios, the committee refused to remove contracts, added an extension (P4451, an always-enforced label), and [voted 111–9–8 to try again](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/). A second ballot is pending.

This is where the Sejm parallel stops. Nobody bought a vote. Both sides asked for votes in the open, which the process allows, and nobody broke a rule. The process worked as designed, and that’s the indictment. A design can pass with close to 90% support inside the committee and then fail outside it on objections the committee had already heard. That isn’t a check on the design. It’s a veto.

## The machinery

Google’s Carbon team put the diagnosis in writing. Their README says improving C++ incrementally is extremely difficult, partly because of [“challenges with its evolution process.”](https://github.com/carbon-language/carbon-lang) The veto is only one piece of that process. The rest of it is arcane, expensive, slow and secret.

### Arcane

Very few C++ programmers could tell you how WG21 picks its leader. In 2025 there were two nominees: Jeff Garland, backed by the US, and Guy Davidson, nominated by the UK. [An SC22 rule](https://shape-of-code.com/tag/convenor/) gives a vacant convenorship to the nominee whose national body holds the fewest SC22 convenorships. The US held several and the UK held none, so Davidson got the job.

Nobody disputes that both candidates were capable. The point is that nobody voted on them. The US asked to change the rule before the selection, and SC22 declined to change the rules in the middle of an election.

The Commonwealth had the same structure. Regional assemblies called sejmiks elected deputies to the Sejm, [sometimes with binding instructions](https://en.wikipedia.org/wiki/Sejmik), and those instructions [could stop a deputy from supporting a measure at all](https://en.wikipedia.org/wiki/Sejm_walny). National bodies are C++’s sejmiks. They send delegates, and as October showed, they can sink a standard WG21 has already approved.

### Expensive

WG21 meets in person three times a year, in places like Varna, Wrocław, Hagenberg, Croydon, Brno and Búzios. When meetings resumed after COVID, [the first in-person meeting since Prague in February 2020](https://herbsutter.com/2022/11/) was in Kona, Hawaii, at a [beach hotel](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2022/n4912.pdf). The committee has gone back to Kona since, including [Herb Sutter’s last meeting as convenor](https://open-std.org/JTC1/sc22/wg21/docs/papers/2025/n5031.pdf) in 2025.

One committee member wrote after the 2022 meeting that [Hawaii is far away wherever you live, and not cheap](https://cor3ntin.github.io/posts/kona22/). A long-time observer of ISO language committees calls WG21 [its attendees’ gravy train](https://shape-of-code.com/tag/wg21/). For employees of large companies, it’s paid travel to a resort. For an independent, it’s thousands of dollars and a week of unbilled time, three times a year.

Remote participation has existed since 2022, but consensus is built in the room, and Kona runs 11 hours behind Central Europe. The process favours people whose employers will pay, which brings us back to the magnates. The Polish nobility went the other way: they [kept adding sejmiks, up to 104](https://en.wikipedia.org/wiki/Sejmik), so they could meet closer to home.

### Slow

The Sejm usually [sat for six weeks every two years](https://en.wikipedia.org/wiki/Sejm_walny). If it couldn’t reach a unanimous decision in that time, [everything it had passed that session was void](https://en.wikipedia.org/wiki/Sejm). Over three centuries, [about 240 Sejms added up to 44 years of debate](https://www.wikiwand.com/en/Sejm).

WG21 ships a standard every three years, and its big features take decades. Thorsten Ottosen’s [N1613](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2004/n1613.pdf), proposing Design by Contract for C++, is dated March 2004. Contracts made it into the C++20 draft and [were removed before it shipped](https://www.infoq.com/news/2025/06/cpp-26-feature-complete). They came back for C++26 in 2025, and in October 2026 they sank the ballot.

That’s 22 years without a published standard that includes them. Rust went from 1.0 to the Linux kernel in less time than that. AI tools change every few months. A process that needs three years to ship a standard and 22 to settle a feature isn’t in the same race.

### Secret

WG21’s own rulebook, [SD-4](https://isocpp.org/std/standing-documents/sd-4-wg21-practices-and-procedures), lists its “protected materials”: subgroup meeting records, meeting wikis and the committee’s internal mailing lists. All are password-protected, and “it is not allowed to quote from these publicly.” The only exceptions are straw-poll questions with their vote counts, and a named person’s words if that person agrees first.

So the public can see that contracts entered the draft 100–14–12, but not why the 14 objected.

This is a choice. ISO keeps most committee documents private by default, but the ban on quoting is WG21’s own. Vinnie Falco [calls it](https://www.vinniefalco.com/p/the-empty-chair) “an arrangement that is anomalous among ISO working groups.” The ISO committees for C, Fortran and Ada publish their minutes. JavaScript’s committee [publishes its meeting notes](https://github.com/tc39/notes) for anyone to read.

The secrecy has consequences. On the October ballot, five national bodies “raised contracts concerns for the first time” and voted Disapprove. At Búzios the committee’s answer was to provide “[a detailed rationale and timeline](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/) to inform national bodies of the history and process by which contracts were developed, concerns heard repeatedly, and decisions made.” Twenty-two years of reasoning had been sealed from everyone who wasn’t in the room, including the national-body members who had to approve the result. They voted without it, and the standard failed.

It isn’t the first time. C++0x concepts were pulled in 2009. They checked a template’s own code against its concept, a feature Rust’s traits have and one that is arguably mandatory once AI is writing the templates. What came back in C++20 was “concepts lite”, which checks only the callers: syntactic sugar for SFINAE. Why the originals were pulled is still disputed. [Stroustrup](https://accu.org/journals/overload/17/92/stroustrup_1576/), [Sutter](https://herbsutter.com/2009/07/21/trip-report/) and the [isocpp.org history](https://isocpp.org/wiki/faq/cpp0x-concepts-history) give different accounts, and what was said in the room can’t be quoted.

Only the esteemed committee can know.

## Remember the Vasa, properly

Stroustrup’s 2018 paper, [P0977](https://isocpp.org/files/papers/p0977r0.pdf), warned that enthusiasm and “design-by-committees” were taking C++ toward disaster. He [listed 43 proposals](https://www.theregister.com/2018/06/18/bjarne_stroustrup_c_plus_plus/) as evidence.

The Vasa was Gustavus Adolphus’s ship for [his war against Poland-Lithuania](<https://en.wikipedia.org/wiki/Vasa_(ship)>), named for the arms of his dynasty, the House of Vasa. Poland’s king, Sigismund, was [his cousin, a deposed king of Sweden who still claimed the throne](https://www.medievalists.net/2018/06/the-vasa-gustav-ii-adolfs-warship/). The two cautionary tales in this post come from opposite sides of the same 1620s war.

The popular version of the story, where the king added a second gun deck partway through the build, doesn’t hold up. Fred Hocker’s measurements of the wreck [found no evidence the dimensions changed after construction began](https://www.wgbh.org/news/2016-10-11/new-clues-emerge-in-centuries-old-swedish-shipwreck). The problem was weight up high: the king [overruled lighter guns on the upper deck and insisted on 24-pounders on both decks](https://the-past.com/shorts/ideas/back-to-the-drawing-board-vasa/). That’s the better lesson for C++. The trouble isn’t too many features. It’s heavy features stacked on a hull nobody is allowed to widen.

Before the launch, Admiral Fleming had thirty men run back and forth across the deck. [The ship rolled so badly he stopped the test](https://www.irishtimes.com/world/europe/2023/05/16/the-vasa-was-one-of-the-most-powerful-ships-in-the-world-for-about-20-minutes), then let the voyage go ahead anyway. The Vasa Museum explains why: [the king was pushing after construction delays, and the first leg only went to Älvsnabben, not Poland](https://faq.vasamuseet.se/category/45/article/1261?lang=en). It only had to get that far.

That’s the minimum-viable-product argument. P2900 [describes itself as an MVP](https://theregister.com/2026/03/31/cplusplus26_approved/), with gaps such as contracts on virtual functions left for later. It only has to make it to C++29.

In 2026 the test did stop the ship. In August, Stroustrup and colleagues called P2900 and its extensions [“an existential threat to C++”](https://theregister.com/devops/2026/11/13/c26-stumbles-at-finish-line-over-contracts-dispute/5309526). But the thing that held the ship in port was a veto, not a redesign.

Both sides can quote the Vasa paper. Stroustrup later [named the two sins](https://www.theregister.com/2018/06/18/bjarne_stroustrup_c_plus_plus/) as over-enthusiasm for new features and perfectionism that delays real improvements. To him, contracts are the over-enthusiasm. To contracts’ supporters, profiles are the perfectionism, and profiles haven’t had a stability test either. Vinnie Falco’s [PAVE paper](https://www.open-std.org/JTC1/SC22/wg21/docs/papers/2026/p4137r0.pdf) points out that nobody has measured how much real code falls inside the verifiable subset.

The 1628 inquiry [found no exact cause and blamed no one](https://www.chiefscientist.gov.au/sites/default/files/vasacasestudy.pdf). Design by committee ends the same way.

## The objection

The fair objection is that WG21 isn’t paralyzed. It ships a large standard every three years, and vendors don’t wait for ISO: [GCC 16.1 already implements contracts](https://gcc.gnu.org/gcc-16/changes.html).

Both points support the thesis. Shipping features was never the problem. The committee can keep adding weight to the upper deck. What it can’t do is widen the hull, make the one structural change safety requires, or get its own work published once a blocking minority objects.

Vendors shipping ahead of the standard isn’t a sign of health either. It’s the magnates acting without the centre. Once the vendors don’t need ISO, ISO is left with the only power the Sejm had at the end: the power to say no.

A second objection is that governments, procurement rules and safety-certified industries need an ISO standard. Rust doesn’t have one, and its Ferrocene compiler is [qualified for ISO 26262 and IEC 61508](https://ferrous-systems.com/blog/officially-qualified-ferrocene/), the car and industrial safety standards, anyway.

A third is that WG21 can be fixed from inside ISO. Vinnie Falco [makes the same diagnosis](https://www.vinniefalco.com/p/c-safety-crisis-governance-analysis) and proposes a technical director, term limits and working compilers before a vote. Those would help. Almost any other form of governance would help more.

## Not 1772, but 1795

After 1795 the land and the people were still there, living under someone else’s rule. That’s what COBOL and Fortran status means. The code keeps running and keeps being maintained, nobody picks the language for new work, and its future gets decided somewhere else.

That’s where C++ is heading. AI is what turns a slow decline into a partition, because it moves the population: existing code, not just new projects.

The Commonwealth did reform eventually. The [Constitution of 3 May 1791](https://en.wikipedia.org/wiki/3_May_Constitution) abolished the liberum veto, and within a year Russia had invaded with the backing of anti-reform magnates, while Prussia walked away from its alliance with Poland. Reform that comes after the first partition comes too late.

C++ has had its Silent Sejm in Prague, and its first partition is underway as new projects move to memory-safe languages.

Every language C++ is losing ground to — Rust, Go, Swift, Kotlin, Python — changes through an open proposal process and ships on a short, fixed schedule. Even JavaScript, which goes through a standards body, publishes a new edition every year. The other major languages still bound to ISO ballots are C, Fortran and COBOL. That’s the company C++ is keeping.

C++ doesn’t need a better C++29. It needs a process that can act: one that ships a feature when it’s ready, not when a ballot allows it. Abolish the veto before the next partition, not after.

Remember the Vasa, sure. But remember the Sejm.

## Sources

**History**

- [Silent Sejm](https://en.wikipedia.org/wiki/Silent_Sejm), Wikipedia
- [First Partition of Poland](https://en.wikipedia.org/wiki/First_Partition_of_Poland), Wikipedia
- [Constitution of 3 May 1791](https://en.wikipedia.org/wiki/3_May_Constitution), Wikipedia
- [Vasa (ship)](<https://en.wikipedia.org/wiki/Vasa_(ship)>), Wikipedia
- [Why was the ship so important to Sweden?](https://faq.vasamuseet.se/category/45/article/1261?lang=en), Vasa Museum
- [New clues emerge in centuries-old Swedish shipwreck](https://www.wgbh.org/news/2016-10-11/new-clues-emerge-in-centuries-old-swedish-shipwreck), GBH
- [Back to the Drawing Board: Vasa](https://the-past.com/shorts/ideas/back-to-the-drawing-board-vasa/), The Past
- [Why the Vasa Sank: 10 Lessons Learned](https://www.chiefscientist.gov.au/sites/default/files/vasacasestudy.pdf), R. Fairley

**C++**

- [P0977R0: Remember the Vasa!](https://isocpp.org/files/papers/p0977r0.pdf), Stroustrup, 2018
- [P2028R0: What is ABI, and What Should WG21 Do About It?](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p2028r0.pdf), Winters, 2020
- [Carbon Language README](https://github.com/carbon-language/carbon-lang)
- [P3970R0: Profiles and Safety: a call to action](https://isocpp.org/files/papers/P3970R0.pdf), Directions Group, 2026
- [P4186R0: A proposed plan for profiles in C++](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p4186r0.html), Bindels, 2026
- [P4137R0: Profile Analysis and Verification Evidence](https://www.open-std.org/JTC1/SC22/wg21/docs/papers/2026/p4137r0.pdf), Falco, 2026
- [C++26 is done! Trip report, March 2026](https://herbsutter.com/2026/03/), Sutter
- [C++26 is done (again)! Trip report, November 2026](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/), Sutter
- [P1881R1: Epochs](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/p1881r1.html), Romeo, 2020
- [SD-4: WG21 Practices and Procedures](https://isocpp.org/std/standing-documents/sd-4-wg21-practices-and-procedures), WG21
- [The Empty Seat](https://www.vinniefalco.com/p/the-empty-chair), Falco, 2026
- [C++ Safety Crisis: Governance Analysis](https://www.vinniefalco.com/p/c-safety-crisis-governance-analysis), Falco, 2025
- [No ‘Concepts’ in C++0x](https://accu.org/journals/overload/17/92/stroustrup_1576/), Stroustrup, 2009
- [Trip Report: Exit Concepts](https://herbsutter.com/2009/07/21/trip-report/), Sutter, 2009
- [C++0x concepts history](https://isocpp.org/wiki/faq/cpp0x-concepts-history), isocpp.org
- [C++26 stumbles at finish line over Contracts dispute](https://theregister.com/devops/2026/11/13/c26-stumbles-at-finish-line-over-contracts-dispute/5309526), The Register
- [Rust-style safety model for C++ ‘rejected’ as profiles take priority](https://www.theregister.com/2025/09/16/safe_c_proposal_ditched/), The Register
- [TRACTOR: Translating All C to Rust](https://www.darpa.mil/research/programs/translating-all-c-to-rust), DARPA

**AI and Rust**

- [Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), GitHub
- [SWE-bench Multilingual](https://www.swebench.com/multilingual.html)
- [From Naptime to Big Sleep](https://googleprojectzero.blogspot.com/2024/10/from-naptime-to-big-sleep.html), Google Project Zero, 2024
- [Rewriting Bun in Rust](https://bun.com/blog/bun-in-rust), Bun, 2026
- [Ladybird adopts Rust, with help from AI](https://ladybird.org/posts/adopting-rust/), Ladybird, 2026
- [Introducing Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust), Laravel, 2026
- [Officially Qualified: Ferrocene](https://ferrous-systems.com/blog/officially-qualified-ferrocene/), Ferrous Systems
- [TC39 meeting notes](https://github.com/tc39/notes), Ecma TC39
