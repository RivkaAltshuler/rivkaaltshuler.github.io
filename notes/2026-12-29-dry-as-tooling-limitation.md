# Is DRY a Tooling Limitation?

*Published: December 29, 2026*  
*Author: Rivka Altshuler*

The DRY principle (*Don't Repeat Yourself*) grew out of a limitation in our development tools. The main reason to avoid duplicating code is straightforward: when something needs to change, we want to update it in one place so we don't lose consistency.

In the age of AI, this tension is becoming sharper. The common debate today is when to choose DRY and when to choose AHA (*Avoid Hasty Abstractions*). But to me, the more interesting question lies one layer deeper: is this an unavoidable trade-off, or simply a limitation of our current tools and languages?

In theory, if a mechanism automatically propagated changes to every dependent location, the primary motivation for DRY would largely disappear. In practice, automated change management and consistency across code remain a hard, largely unsolved problem in today's AI coding tools.

This problem sits close to Functional Reactive Programming (FRP), where the language declares variables and dependencies (e.g., `A := B + C`), and the runtime maintains consistency (in the example, by updating `A` whenever `B` or `C` changes).

Since code is also data, applying this paradigm to code itself could remove the core rationale behind DRY—and potentially eliminate all the guidance built on top of it.

Following my research on reactive models (RIVar, presented at Onward! 2026), this is one of the open questions I find worth raising: is it actually possible to maintain consistency and dependencies across code automatically, moving beyond what I think of as the *DRY Dogma*?

---

**Related Work & Further Context**
* Research note on reactive runtimes as error-correcting protocols: [`rivkaaltshuler/dry-dogma`](https://github.com/RivkaAltshuler/dry-dogma)
* *Escaping the DAG Dogma: Toward Modular Reactive Architectures* (Onward! 2026): [ACM Digital Library](https://doi.org/10.1145/3840586.3843206)


## Follow-up notes from the discussion

Following a lively discussion across LinkedIn and developer groups, a few practical nuances stand out:

- **Current AI realities:** With today's LLM-based tools, the practical reasons to avoid duplication are clear — token cost, context window limits, and the risk of inconsistent updates due to non-determinism.
- **Why duplication still happens:** In practice, duplicates still arise — both because AI agents sometimes introduce them, and because teams intentionally avoid abstractions (e.g., to prevent hasty abstractions or keep modules/teams decoupled).
- **Knowledge vs. artifacts:** Several commenters rightly pointed out that DRY originally refers to a *single authoritative representation of knowledge*, not necessarily avoiding generated artifacts. Even from that angle, keeping derived representations (like code and specs) consistent points to the same underlying challenge.
- **A theoretical framing:** One commenter linked DRY to Minimum Description Length (MDL) and Occam's razor. This highlights a clear open research question: can we realistically achieve maximal DRY so that propagation mechanisms like FRP are unnecessary, or is some degree of duplication unavoidable in practice—making deterministic reactive mechanisms (e.g., FRP) a worthwhile direction for managing consistency?
