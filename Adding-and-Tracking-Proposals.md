# Proposals Process

This document describes the process by which interested parties may propose changes to the Magma project. Proposals can be any size and cover any topic, e.g. process updates or architectural changes.

To start, consider skimming the existing [Magma project proposals](https://github.com/magma/magma/issues?q=is%3Aissue+label%3A%22type%3A+proposal%22+).

## Overview

```
        ┌────────────────────────────┐                                                 
        │ Issue with `proposal` tag  │                                                 
        │   created by contributor   │                                                 
        └───────────┬────────────────┘                                                 
                    │                                                                  
        ┌───────────▼────────────────┐                                                 
        │ Discussion in public venue ◀──────────────────────┐                          
        │    by TSC (TSC meeting,    │                      │                          
        │  #governance-tsc slack or  │                      │                          
        │magma-tsc-voting@lists.magma│      ┌───────────────┴─────────────────────────┐
        │core.org). Notes on outcome │      │await one or more of:                    │
        │  are posted to GH Issue.   │      │- PR merge of new or updated design doc  │
        └───────────┬────────────────┘      │- reply on GH Issue by proposer          │
                    │                       │- community comment on GH Issue          │
                    │                       └───────────────▲─────────────────────────┘
                    │                                       │                          
                    │                                       │                          
                    │                           ┌───────────┴──────────────────────┐   
                    ▼                           │TSC notes need for:               │   
                    Λ                           │- a design doc or                 │   
                   ╱ ╲                          │- revision to design doc or       │   
                  ▕   ▏────────────────────────▶│- further community discussion or │   
                   ╲ ╱                          │- proposer response               │   
                    V                           │                                  │   
                    │                           └──────────────────────────────────┘   
           ┌────────┴─────────────┬───────────────────────┐                            
           ▼                      ▼                       ▼                            
┌────────────────────┐ ┌─────────────────────┐ ┌────────────────────┐                  
│ label: `proposal:  │ │       label:        │ │       label:       │                  
│     accepted`      │ │`proposal: withdrawn`│ │`proposal: rejected`│                  
│  and close issue   │ │   and close issue   │ │  and close issue   │                  
└────────────────────┘ └─────────────────────┘ └────────────────────┘                              
```

### Acceptance

To be accepted, proposals must receive a majority vote from the TSC (these votes occur in TSC discussion in any of `TSC Meetings` (recorded), 
`#governance-tsc slack channel`, or `magma-tsc-voting@lists.magmacore.org` email group).

### Tracking

Proposals are tracked as GitHub Issues, using the [`type: proposal`](https://github.com/magma/magma/issues?q=is%3Aissue+label%3A%22type%3A+proposal%22+) label. Note that once resolved (`proposal: accepted`, `proposal: withdrawn` or `proposal: rejectd`), the associated Proposal GitHub issue is `closed` but remains [discoverable](https://github.com/magma/magma/issues?q=is%3Aissue+label%3A%22type%3A+proposal%22+is%3Aclosed) in order to document the conclusion.

The `#proposals` Slack channel receives notifications when new proposals are created.

## Submit a proposal

### Submit an Issue

[Submit a GitHub Issue](https://github.com/magma/magma/issues/new/choose) following the "Proposal" template. The proposal contents should be clear and concise. Aim for a "one-pager" style.  **Some more complex proposals may merit a `Design Doc`** (either by determination of the proposer, or as requested by the Magma `TSC`).  Design docs if authored are submitted by Pull Request (PR) to [docs/readmes/proposals](https://github.com/magma/magma/tree/master/docs/readmes/proposals), the PR description should reference the parent Proposal GitHub Issue for tracking purposes.  Review of the design doc PR should be restricted to grammar, formatting, and the like - not the contents of the design doc. Content oriented discussion should instead happen on the associated proposal GH Issue (for tracking).

In many cases, the TSC will delegate their decision to one of the [approvers teams](https://github.com/orgs/magma/teams?query=approvers-). To expedite this process, you can [label your proposal with the applicable component](https://github.com/magma/magma/labels?q=component%3A), which will help the TSC identify domain experts.

### Receive feedback

The TSC, and relevant project maintainers, will discuss the proposal and make comments on the Issue. One of four outcomes will be communicated via labels

- [`status: accepted`](https://github.com/magma/magma/labels/status%3A%20accepted) proposal was accepted
- [`status: rejected`](https://github.com/magma/magma/labels/status%3A%20rejected) proposal was rejected
- [`status: withdrawn`](https://github.com/magma/magma/labels/status%3A%20withdrawn) proposal was withdrawn by the author
- [`status: needs design doc`](https://github.com/magma/magma/labels/status%3A%20needs%20design%20doc) proposal needs a design document

If your proposal is accepted, ensure actionable next-steps have been outlined and initiated.

### Optional: needs design doc

If your proposal is labeled as needing a design doc, this means your proposal is nominally accepted, but needs to progress from the one-pager GitHub Issue into a fleshed-out design.

This design doc can start as e.g. a Google Doc or Quip Doc, but needs to eventually make its way into a pull request to add it to the project's Docusaurus.

When writing your design doc, consider following this [standardized design doc template](https://www.industrialempathy.com/posts/design-docs-at-google/).

- Example design doc: [Scaling Orc8r Subscribers Codepath](https://magma.github.io/magma/docs/next/proposals/p010_subscriber_scaling)
- Example design doc PR: [APN Refactoring](https://github.com/magma/magma/pull/7191)

### Resolution

A proposal Issue will be closed when no further discussion is needed. This occurs after one of the following

- Acceptance, rejection, or withdrawal of the Issue
- Acceptance of a requested design doc

## Conclusion

Please direct process-related questions to the `#governance-tsc` Slack channel.
