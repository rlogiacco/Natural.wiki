## Building the plugin

Once you have cloned the repository you need to:

1. Generate the additional sources by running `generate-cucumber` and `generate-jbehave` build scripts
2. Refresh the `src-gen` folders for the plugins

## Publishing new version

You need to clone the `gh-pages` branch and use it as an Eclipse Update Site project. Once you have rebuilt the plugin and when you want to publish a new version you need to:
1. add the feature to the site
2. rebuild the site
3. commit the changes
4. push the changes to the `gh-pages` branch