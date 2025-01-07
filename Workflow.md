Things begin in the hands of the design team. They create style variables, components, mockups, and more on Figma. Developers have access to this Figma file and follow it for interface integration.  To do this, they begin by integrating the components into our Storybook and then use them when creating the different interfaces.

We use GitHub action as CI/CD tools. We have two workflows:

- The first one, push the changement of the storybook on our chromatic app. In this place the design team can check and validate that all new integrations or changes are done correctly. This is done on any new git push.

- The second workflow builds and deploys any updates made on branch main to the [GitHub page](https://oomaxime.github.io/DesignSystem/). This workflow is triggered when a new push is done on the main branch. 