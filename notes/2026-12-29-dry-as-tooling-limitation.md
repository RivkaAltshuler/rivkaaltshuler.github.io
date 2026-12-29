# Is DRY a Tooling Limitation?

*Published: December 29, 2026*  
*Author: Rivka Altshuler*

The DRY principle (*Don't Repeat Yourself*) grew out of a limitation in our development tools. The main reason to avoid duplicating code is straightforward: when something needs to change, we want to update it in one place so we don't lose consistency.

In the age of AI, this tension is becoming sharper. The common debate today is when to choose DRY and when to choose AHA (*Avoid Hasty Abstractions*). But to me, the more interesting question lies one layer deeper: is this an unavoidable trade-off, or simply a limitation of our current tools and languages?

In theory, if a mechanism automatically propagated changes to every dependent location, the primary motivation for DRY would largely disappear. In practice, automated change management and consistency across code remain a hard, largely unsolved problem in today's AI coding tools.

This problem sits close to Functional Reactive Programming (FRP), where the language declares variables and dependencies (e.g., `A := B + C`), and the runtime maintains consistency (in the example, by updating `A` whenever `B` or `C` changes).

Since code is also data, it is worth asking what happens when we apply this paradigm to code itself—and whether a principled approach here could relax some of the long-standing constraints around DRY.

Following my research on reactive models (RIVar, presented at Onward! 2026), this is one of the open questions I am thinking about right now: what would a development environment look like if it maintained consistency and dependencies automatically, moving beyond the familiar "DRY Dogma"?

---

**Related Work & Further Context**
* Research note on reactive runtimes as error-correcting protocols: [`rivkaaltshuler/dry-dogma`](https://github.com/rivkaaltshuler/dry-dogma)
* *Escaping the DAG Dogma: Toward Modular Reactive Architectures* (Onward! 2026): [ACM Digital Library](https://doi.org/10.1145/3840586.3843206)
