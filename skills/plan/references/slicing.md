# Shape delivery slices

## Choose a useful unit of work

A slice should deliver one result that can be accepted and reviewed as a coherent change. It normally includes the code, tests, migrations, and documentation needed for that result. A platform capability or compatibility step can be useful even when it has no immediate UI.

Ask whether part can be accepted independently, or whether reviewing the whole requires switching between unrelated contracts, risks, or rollout strategies. Prefer a vertical slice when it exposes real integration behavior. Splitting by “backend,” “frontend,” and “tests” is little help if none can be verified on its own.

Keep an atomic contract change together. For example, if a writer changes its format before its readers can handle it, landing the writer alone breaks the system. Updating readers and writers together may be the smallest coherent change. If old and new versions must coexist during rollout, reader compatibility can instead be a meaningful first slice with its own acceptance condition.

Judge size by coupling, acceptance, deployability, and review effort, not lines of code, file count, or agent capacity. Thousands of mechanical edits may be easy to review; a small change to who may access an account may need careful scrutiny.

## Preserve a coherent intermediate state

Assume only the slice's actual prerequisites have landed. Can it leave the system in a coherent state under those conditions? Name any required rollout constraint; don't add a feature flag merely to make a split possible. If a later slice needs to change a guarantee an earlier slice relied on, surface the design conflict.

Keep routine verification and delivery mechanics with the outcome they support. If a person or another system must take action, name the action and how completion will be recognized. That does not automatically make it a separate slice.

## Describe real dependencies

For each proposed dependency, complete the sentence: “This slice needs that slice to land because it provides ___.” If the reason is only convenience or list order, describe a preferred sequence instead. Distinguish work that can start against an agreed contract from work that can land only after its prerequisite.

Name direct prerequisites; don't repeat a whole chain of indirect dependencies. A cycle is a reason to revisit a contract or slice boundary. Group slices around a milestone when their combination delivers a meaningful result. That grouping alone does not make everything in a later milestone depend on everything in an earlier one.
