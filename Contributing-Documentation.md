This page will describe how to contribute changes to the Magma documentation including the contributor guide

# Overview of Documentation Structure and Sources

The Magma documentation website is generated through the [Docusaurus](https://docusaurus.io/) tool and is hosted under the Linux Foundation's Magma [page](https://www.magmacore.org/). Changes to the documentation made within the Magma Github repository will be reflected on within the Magma documentation [website](https://docs.magmacore.org/docs/basics/introduction.html). 

In order to modify or add new documentation, users will need to navigate to the proper location within the Github. For edits to any versioned documents, users should navigate to the `magma/docs/docusaurus/versioned_docs/` parent directory and select the appropriate subfolder or file. For edits to master, users should navigate to the `magma/docs/readmes/` directory. Finally, for any general changes such as updates to the sidebars, packages, or Docker components, users should utilize the `magma/docs/docusaurus/` folder. 

# Styling and Writing Conventions

The end-goal is uniform, approachable documentation, especially in the Docusaurus.
- Write in plain English
    - Short sentences
    - Active verbs
    - Use "you" and "we"
    - Avoid nominalisations
    - Use lists
- Use descriptive hyperlink text
    - Don't use "here" as the text for a hyperlink
- Consistent capitalization and spelling
    - Magma-specific
        - Orc8r, Orchestrator
        - NMS
        - Magma
        - Mconfig
    - Magma-adjacent
        - K8s, Kubernetes
        - Helm
        - gRPC
       - eNodeB
    - Everyday words
        - metadata
        - use-case
    - Magma service names
        - state, subscriberdb, lte, etc.
- Use long form of CLI flags
    - --deployment rather than -d.

# Versioning Documentation

All versioned documentation is located under the `magma/docs/docusaurus/versioned_docs/` folder. Prior to creating or editing documentation, ensure that the changes you are making are applied to the right versioned docs. If they are for an upcoming release, they can be placed within the master `magma/docs/readmes/` directory.  

## Versioning Conventions

Each major release (Ex. 1.1.0, 1.2.0, 1.3.0, etc.) has its own corresponding documentation as part of the release. If any changes are made to a release update (Ex. 1.2.1, 1.2.2) then those changes will be updates to the initial X.X.0 release rather than creating a new documentation version. 

### Versioning Scheme

Major releases will all follow the X.X.0 convention while minor releases and updates will follow X.X.1, X.X.2, X.X.3 convention. Any release whether major or minor will be accompanied by corresponding [release notes](https://github.com/magma/magma/releases) which will detail the latest changes to the Magma codebase. 

### Versioning Process

# Untitled

If you want to cut a new versioned documentation release, bring up the Docusaurus container

```
`cd ${MAGMA_ROOT}/docs/docusaurus
docker-compose down
docker build --tag magma_docusaurus .
docker-compose -f docker-compose.yml -f docker-compose.publish.yml up --detach
docker-compose exec docusaurus bash`
```

From inside the container, build the site

```
`yarn install
yarn build`
```

Now you can create a new versioned release

```
`yarn run version X.Y.0  # e.g. version 1.5.0`
```

Commit all the new generated files and tweak the sidebars if you need to. Run `make dev` to preview your changes.

## Versioning Workflow
Roles and steps (https://docs.magmacore.org/docs/next/docs/docs_overview)