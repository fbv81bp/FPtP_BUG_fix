# FPtP B.U.G. fix

## Ballot Unity Generator

*Patch the bug. Keep the system. Unity without uniformity.*

This project explores two ideas:

- How individual voters can cooperate in a First-Past-the-Post electoral system while respecting their different political preferences.
- How people can agree on a common technical standard without needing a central authority to make that decision for them.

The first idea is called Coordinated Tactical Voting (CTV).

The second idea led to the development of the Metastable Standardization License (MSL), which may also be useful in areas that have nothing to do with elections.

## 1. Why keep First-Past-the-Post?

First-Past-the-Post (FPTP) is one of the easiest electoral systems to understand.

Each constituency elects a representative. The candidate who receives the most votes wins. There is no need for a complicated calculation to determine the winner.

The system has several advantages:

- Most people can easily understand how their votes are counted.
- Every constituency has its own elected representative.
- The system often helps to create stable governments.
- It is usually clear which political party is responsible for the government's decisions.

These are valuable properties. We should not necessarily give them up just because the system also has some weaknesses.

One of these weaknesses is that a party can win a large majority of seats without receiving a majority of the votes.

This can happen when the voters who support other parties are divided between several candidates.

But what if voters could address this problem themselves, without changing the electoral system?

That is the basic idea behind FPtP B.U.G. fix.

## 2. Political stability and the ability to replace a government

A stable government can be good for a country. Political stability allows governments to make long-term decisions and carry out their plans.

However, stability should not make a government impossible to replace.

Imagine that several groups of voters have very different political views. Under normal circumstances, they may have little reason to cooperate. Each group simply votes for its preferred candidate.

But if enough voters become dissatisfied with the government, their priorities may change.

For some of them, replacing the government may become more important than voting for their favourite candidate.

They may become willing to vote for another candidate in their own constituency, provided that voters with different political preferences are willing to make similar compromises elsewhere.

The willingness to make such a compromise may itself be an important democratic signal.

The greater the dissatisfaction, the more people may be willing to cooperate.

When voters are satisfied with the government, there may be little demand for such cooperation.

The idea is therefore not to encourage tactical voting all the time. It is to make cooperation possible when voters themselves decide that it has become necessary.

The electoral system remains unchanged.

### Voter cooperation does not require party cooperation

Political parties may be unable or unwilling to cooperate, even when many of their voters would benefit from cooperation.

Years of political conflict, mutual distrust, competition and conflicting strategic interests may make an agreement between party leaders extremely difficult.

But voters do not necessarily have to share these conflicts.

A voter may prefer one political party while still being willing to help the voters of another party achieve a shared goal.

FPtP B.U.G. fix explores cooperation directly between individual voters.

It does not require negotiations between political parties, agreements between party leaders or the withdrawal of competing candidates.

The parties can remain competitors while their voters voluntarily cooperate.

**Political parties do not have to unite for their voters to cooperate.**

## 3. Coordinated Tactical Voting (CTV)

Tactical voting means deliberately voting for a candidate other than your preferred candidate in order to achieve a more important electoral goal.

However, tactical voting does not have to be a one-sided sacrifice.

Imagine that a voter supports Party B but votes for a candidate of Party C in their constituency as part of a common coordination arrangement.

Meanwhile, voters who support Party C may make similar compromises in other constituencies.

These voters are not necessarily changing their political preferences. They are changing how they express those preferences through their votes.

Instead of every group of voters trying to win every constituency, different groups may help each other win different constituencies.

This is the idea behind Coordinated Tactical Voting (CTV).

### Traditional tactical voting vs. CTV

Traditional tactical voting usually focuses on the outcome of a single constituency.

Coordinated Tactical Voting, as proposed in this project, considers the combined outcome of many constituencies.

The difference is important: an individual voter may accept a local compromise while the algorithm aims to respect the political preferences of the cooperating voters across the country.

Traditional tactical voting can be understood as local optimization, while CTV aims at global optimization through coordinated local decisions.

**Traditional tactical voting focuses on individual constituencies. CTV treats them as parts of a larger system.**

### Why having many constituencies matters

Imagine a country with four political parties and twenty constituencies.

Suppose that the parties have the following levels of support:

| Party | Voter support |
|---|---:|
| A — Grey | 40% |
| B — Blue | 30% |
| C — Yellow | 20% |
| D — Purple | 10% |

If these proportions are the same in every constituency, Party A can win all twenty seats with only 40% of the votes.

The remaining 60% of voters may receive no representation at all.

The existence of multiple constituencies creates opportunities for cooperation that do not exist when electing a single representative.

A voter cannot divide a single seat between several parties. But a large number of seats can be shared between them.

![The principle of electoral coordination](fptp_coordination.svg)

The first square shows the original political preferences of the voters. Party A is the largest group in every constituency and therefore wins all twenty seats.

The second square illustrates a hypothetical result of voter coordination.

Party A still wins two constituencies where coordination is unsuccessful. This number is chosen for illustration only.

The remaining eighteen seats are distributed between candidates of Parties B, C and D in proportion to the original support of these parties within the cooperating voter community.

| Party | Seats without coordination | Illustrative result with coordination |
|---|---:|---:|
| A | 20 | 2 |
| B | 0 | 9 |
| C | 0 | 6 |
| D | 0 | 3 |

The aim of the project is not to introduce proportional representation for all political parties.

Instead, it explores how voters who share the goal of changing a government can cooperate while respecting their different political preferences.

The rotated constituency lines are only a visual analogy. No actual constituency boundaries are changed.

The second square represents a hypothetical distribution of electoral outcomes, not a change in the original political preferences of the population.

## 4. What does the algorithm do?

The purpose of FPtP B.U.G. fix is to explore a common computational method for electoral coordination across multiple constituencies.

The algorithm takes the relative political preferences of participating voters into account across many constituencies, rather than treating every constituency as a completely separate problem.

![The FPtP B.U.G. fix coordination mechanism](fptp_illustration.svg)

The algorithm is deterministic. This means that two people using the same version of the algorithm with the same input data should receive the same result.

There is no need for a central server to perform the calculation.

People can independently perform the calculation and check its result.

Every voter remains free to make their own electoral decision.

The algorithm is not a guarantee of any particular election result. Its effectiveness depends on how many voters participate, how accurate the input data is, and how political support is distributed across constituencies.

The implementation and its technical explanation can be found in [FPtP_BUGfix.html](https://fbv81bp.github.io/FPtP_BUG_fix/FPtP_BUG_fix.html).

## 5. A new problem: how do we agree on the algorithm itself?

Imagine that thousands of people want to cooperate using the same algorithm.

Someone then creates a slightly modified version of it.

The modified version may look almost identical to the original. It may have the same name, the same interface and the same description.

However, it may produce different results.

If half of the community uses one version and the other half uses another, they may no longer be able to cooperate effectively.

This creates a new problem.

We have an algorithm designed to help people cooperate, but people must first cooperate in choosing the algorithm itself.

This problem is not unique to elections.

Communication protocols, distributed computer systems and many other technologies face similar problems. They become more useful when more people use compatible versions of them.

One possible solution would be to appoint a central authority that decides which version everyone should use.

But this project explores a different possibility.

Can a common standard emerge naturally, without giving anyone permanent control over it?

This question led to the Metastable Standardization License.

## 6. The Metastable Standardization License (MSL)

*Compete to coordinate.*

The basic idea behind the MSL is to give people both the freedom and an economic reason to distribute a common standard.

People should be free to copy, distribute and modify the software. They should also be free to earn money by distributing it.

There is no need for all distributors to belong to the same organisation.

They may even compete with each other commercially while distributing compatible versions of the same algorithm.

### A possible economic model

Imagine that someone starts promoting a particular technical standard.

To reach more people, they raise money from individuals who want to support the spread of that standard.

Before collecting any money, they publicly announce what percentage of the funds they will spend on advertising and what percentage they will keep as personal income.

Supporters can then decide whether they consider this arrangement worth funding.

If the campaign is successful, the promoter can earn an income while helping the standard reach more people.

Other people may notice this opportunity and start their own campaigns.

Under the MSL, they are free to do so. They do not need permission from the original developer or from any existing promoter.

They can choose their own advertising methods, raise their own funds and offer different terms to their supporters.

For example, one promoter may keep 20% of the money raised as personal income, while another may offer to keep only 10%.

These percentages are examples, not requirements of the license.

They can compete for funding while promoting exactly the same technical standard.

What started as the effort of a single individual may therefore grow into a large number of independent campaigns, all contributing to the spread of a common standard.

The more successful this activity becomes, the more people may have an economic reason to follow the same example.

Not only the standard itself, but also the economic activity behind its distribution can be copied.

### A self-reinforcing process

A larger community may have more resources available to promote its standard.

At the same time, a coordination algorithm becomes more useful when more people use compatible versions of it.

This creates a possible feedback loop:

1. More people use a particular standard.
2. The standard becomes more useful because more people can cooperate through it.
3. More people have a reason to use and distribute it.
4. More resources may become available for its promotion.
5. The standard reaches even more people.

The process can then repeat.

The hope is that this feedback loop will make it increasingly attractive to use and distribute a common standard.

## 7. Why is it called metastable standardization?

The idea was inspired by the gossip-based consensus protocols of the Avalanche cryptocurrency.

In Avalanche, participants repeatedly obtain information from other participants. Under the assumptions of the protocol, a small initial advantage can grow until the network strongly favours one common decision.

The MSL explores whether a similar effect could occur through the copying and distribution of technical standards.

Instead of network nodes repeatedly exchanging protocol messages, we have people repeatedly copying, using, recommending and promoting different versions of a standard.

As one version becomes more widely used, its growing community may make it even more attractive to new users.

The balance may therefore move increasingly towards one common standard.

### What happens if someone deliberately tries to divide a community?

Imagine that a malicious actor wants to prevent a community from agreeing on a common technical standard.

There are two different ways to approach this problem.

**Option A: Promote one competing version.**

The actor concentrates their resources on a single alternative version.

If that version becomes the most widely used standard, the identity of the dominant standard may change.

However, promoting one common alternative may also help create the very thing the actor originally wanted to prevent: a community using a common standard.

Winning the standardization competition is not the same as preventing standardization.

**Option B: Promote many incompatible versions.**

Alternatively, the actor promotes several different versions, hoping to divide the community into smaller groups.

If promotional resources are limited, these resources must now be divided between the competing versions.

Meanwhile, users who value compatibility have a reason to adopt common standards.

The MSL hypothesis is that, under certain conditions, this difference may favour convergence rather than permanent fragmentation.

Whether this actually happens depends on many factors, including the available resources, the behaviour of users and the strength of the network effect.

The goal is not necessarily to ensure that the original version wins.

The goal is to investigate whether agreement on a common version can become more likely than permanent fragmentation.

### How is this different from blockchain consensus?

The MSL does not implement a blockchain or an Avalanche consensus protocol.

There are no network nodes counting votes, no shared ledger and no formal proof that a majority has reached an agreement.

Instead, the MSL explores whether similar self-reinforcing effects can emerge from human behaviour, economic incentives and the distribution of software.

This is a hypothesis, not a proven consensus mechanism.

It is also important to recognise that a widely used version is not necessarily a correct or trustworthy version.

An attacker may distribute a harmful version, and advertising alone cannot prove how many people actually use it.

Agreement on a standard and the correctness of that standard are two separate problems.

## 8. How can users identify compatible versions?

If different versions of the algorithm look identical, users need a simple way to distinguish them.

For this reason, the project uses the idea of a test hash.

A test hash is a digital fingerprint calculated from reproducible test results.

Users can compare these fingerprints to check whether their versions produce the same results for the tested inputs.

This allows people to discuss compatibility without having to compare the entire source code manually.

It also gives distributors a simple way to identify which version they are promoting.

A matching test hash does not prove that two implementations behave identically under every possible condition.

However, it can provide a useful and easily accessible compatibility check.

## 9. Possible applications beyond elections

The Metastable Standardization License is not limited to FPtP B.U.G. fix.

The same basic problem exists wherever a technology becomes more useful when many independent people use a common standard.

Possible examples include:

- Communication protocols.
- Data formats.
- Distributed computer systems.
- Decentralized applications.
- Other algorithms that require independent participants to produce compatible results.

The MSL explores whether people can remain free to compete, modify and distribute technology while still having a shared interest in maintaining compatibility.

Both the electoral algorithm and the MSL are experimental ideas.

Their mathematical, economic and practical limitations require further research.

## Repository

- [FPtP_BUGfix.html](FPtP_BUGfix.html) — Self-contained implementation and technical explanation.
- [fptp_illustration.svg](fptp_illustration.svg) — Illustration of the coordination mechanism.
- [fptp_coordination.svg](fptp_coordination.svg) — Illustration of electoral coordination.
- [LICENSE](LICENSE) — Metastable Standardization License, v0.1, Discussion Draft.
- [Traditional_Tactical_Voting_vs_CTV.pdf](Traditional_Tactical_Voting_vs_CTV.pdf) — Novelty search and comparison with older methods.

---

*Freedom to copy. Freedom to fork. Freedom to profit. Freedom to converge.*
