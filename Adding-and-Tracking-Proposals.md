As an open source project, it is important that all contributors are able to observe substantive proposals, comment on them, and be able to discover historical discussions. This preserves important historical context for decisions, reduces load on duplicated proposals, and enables the broad community to suggest and execute large scale changes.

It is important for the community to keep the proposal process light-weight, clearly documented, and executed within a reasonable and advertised timeline.

Proposals can cover all types of proposed changes, including:

- Design proposals
- Repository change requests
- Process proposals
- and more

The Magma community is using [GitHub Issues in the main Magma repository](https://github.com/magma/magma/issues?q=is%3Aissue+label%3A%22type%3A+proposal%22+) to propose and track proposals. This chapter will provide you with important information to be able to find and manage existing proposals and open new ones.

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
