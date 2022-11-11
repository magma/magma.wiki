## Source code

The DocuSaurus source code can be found in the [`docs/` folder](https://github.com/magma/magma/tree/master/docs).

## Deployment

### https://docs.magmacore.org

- The official documentation at `https://docs.magmacore.org` is deployed via Netlify (https://app.netlify.com/sites/competent-euler-513227/).
- ~~The Netlify CI is triggered via a webhook trigger from from the Github repository upon changes.~~
  - The Netlify webhook trigger was removed November 2022 as the Netlify pipeline for deployment failed.

### https://magma.github.io/magma

- There is another deployment to `https://magma.github.io/magma`.
- :warning: Accessing `https://magma.github.io/` will result in a 404.
One point where this is configured is in the respective [`docusaurus-workflow.yml`](https://github.com/magma/magma/blob/5d3041e8001d72c767ab90e2b376411744df4117/.github/workflows/docusaurus-workflow.yml#L26). However, there might be more duplicated configurations somewhere in the JavaScript code.
- The deployment seems to have the base URL hard coded somewhere, because the search always provides links to https://docs.magmacore.org/ and not itself. However, "normal" navigation works fine.

#### Github action workflows

- https://github.com/magma/magma/blob/master/.github/workflows/docs-workflow.yml:
This workflow is only a code analysis workflow doing a markdown lint check and an insync check for auto-generated files. It does not deploy anything.
- https://github.com/magma/magma/blob/master/.github/workflows/docusaurus-workflow.yml:
This workflow will prepare the DocuSaurus for deployment. I.e. it will
  - change the directory structure according to the needs of DocuSaurus and
  - execute a JavaScript yarn command to build the page and copy it over to root of the [`gh-pages` branch](https://github.com/magma/magma/tree/gh-pages/).
- https://github.com/magma/magma/actions/workflows/pages/pages-build-deployment
  - This workflow will finally deploy the content from the [`gh-pages` branch](https://github.com/magma/magma/tree/gh-pages/) to the production environment at `https://magma.github.io/magma`.
  - This is an automatic workflow managed by Github. There does not exist any yaml file for this workflow in the repository. The configuration for this workflow can be found at https://github.com/magma/magma/settings/pages.

