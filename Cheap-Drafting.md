# Cheap drafting works, and it stops short

> Section 14 of the method. Where a cheaper drafter holds up and where it stops.

[Section 2](The-Cascade)'s cascade was not used for a whole day of work, which makes that day a clean no-cascade baseline. Then the same shape of task was given to a cheaper model. One change, two issues, an API addition and a module change with tests.

| | Expensive, same day | Cheaper |
| --- | --- | --- |
| Tokens for comparable work | 197k to 493k | 342k |
| Wall clock | 1 to 8 hours | 30 minutes |

The token count is the same. The saving is entirely in the rate, so it is real but it is not visible in any token number, and measuring tokens alone will tell you nothing happened. Measure cost, as [section 7](Measure-Every-Batch) says, not volume.

The quality held. It caught that a sibling checkout was six commits behind and pulled it before reading the parser it was documenting against. It left a field out of the documentation because the parser no longer reads it, although the issue text still mentioned it. It bumped the module version the release gate requires without being reminded. When a holdout binding matched zero tests it found the cause, that the binding takes a class name rather than a class and a method, and fixed the declaration instead of deleting the check.

**What it did not do is finish.** It handed back twice without pushing the branch or opening the pull request, each time with an accurate list of what was left. The work was right and the job was not done, and the difference cost the coordinator a full gate run to finish.

So one line goes in every brief, and it is worth more than any instruction about quality:

> You are not done until the pull request URL exists. If you hand back without one, the first line of your report says so and names exactly what remains.

The second fix from the same day is not about models at all.

**Run the script that runs every gate, not the gate you are thinking about.** Thirteen module versions had to move for a release. The module version gate demanded a bump to the template package; making that bump broke a different gate that wants the core package, the template package and the version a scaffolded module targets to move together. That landed on the default branch, so every branch then failed its own preflight at a step none of them had touched.

The gate that catches this already existed and runs everything in order. It was not run, because the one gate that seemed relevant had been run and passed. That mistake happened twice in one day, on the same branch, from the same reasoning.

A check that demands a change and a check that consumes it are different checks, and the second one is the one nobody thinks of. That is the whole argument for having a single entry point that runs all of them, and for using it even when you are confident you know which one matters.

---

Previous: [Every finding is an interaction](Interaction-Surface)  |  [Home](Home)  |  Next: [Field notes from parallel agents](Field-Notes)
