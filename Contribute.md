## Building the plugins

Once you have cloned the repository you need to:

1. Generate the additional sources by running `generate-cucumber` and `generate-jbehave` eclipse build configurations which can be found in _Run > Run Configurations... > Mwe2 Launch_
2. Refresh the `src-gen` plugins folders within Eclipse

## Testing the plugins

You need to create an Eclipse Application Run Configuration from _Run > Run Configurations... > Eclipse Application_, select the plugins and the adding the required dependencies by clicking on the _Add Required Plug-ins_ button

## Publishing new version

### Private distribution
Just right click on the feature project and select _Export... > Plug-in Development > Deployable features_, then follow the wizard.

### Official release
You need to clone the `gh-pages` branch and use it as an Eclipse Update Site project. Once you have rebuilt the plugin and when you want to publish a new version you need to:

1. add the feature to the site
2. rebuild the site
3. commit the changes
4. push the changes to the `gh-pages` branch