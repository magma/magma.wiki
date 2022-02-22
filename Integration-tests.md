# Access Gateway (AGW)

There is additional documentation about S1AP integration tests [in the docusaurus](https://docs.magmacore.org/docs/next/lte/s1ap_tests#s1ap-integration-tests).

## Some classification of integration tests within Magma

According to [the documentation](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) mermaid diagrams should render in Github. Use a [Browser plugin](https://addons.mozilla.org/en-US/firefox/addon/github-mermaid/), if they do not.

```mermaid
graph TB
    it(integration test) --> st(sanity test)
    it --> nst(non-sanity test)
    st --> pct(pre-commit test)
    st --> et(extended tests)
```

# Orchestrator (Orc8r)