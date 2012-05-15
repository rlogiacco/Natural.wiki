This project aims to build a set of Eclipse plugins to provide a smooth experience in editing and maintaining BDD files.
The currently supported languages are [Cucumber (Gherkin syntax)] (http://cukes.info/) and [JBehave](http://jbehave.org/), the latter still in early development stage.

## Install
**This plugin requires Eclipse 3.6 or above and Xtext 2.1 or above.**

1. Download the latest feature archive from the [downloads section](https://github.com/rlogiacco/bdd-eclipse/downloads). 

2. In Eclipse open the plugin installation dialog **Help** > **Install New Software...** and add the Xtext update site to your list **Add...** using `http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/` as location.
![Install dialog](https://lh5.googleusercontent.com/-2tQqyZoJ_kM/T57egSvhJHI/AAAAAAAALvU/8l8K9jjnPK0/s800/install.png)
3. In the same installation dialog **Help** > **Install New Software...** add the Ecplise BDD archive **Add...** > **Archive...** and select the downloaded file. 

4. Select the features you want to install from the only available category and make sure the _Contact all update sites during install to find required software_ option is ticked

5. Restart Eclipse when prompted and then answer `Yes` when prompted to add the Xtext nature to your projects hosting BDD definition files.

## Main Features
All you need for a smooth experience is there! Feel free to have a look at our [screenshots](wiki/Screenshots) if you like.

### Syntax highlighting
Keywords are highlighted so that it will be much easier to follow through your files and explain them to your business partners.
### Auto completion 
This is far to be completed, but type CTRL-space and you will be prompted with a list of grammar valid options.
### Outline navigation 
Your files are becoming complex and long? No worries, use the outline view on your right to quickly find what you are looking for!
### Grammar validation
Your grammar is being validated while you type, which means no more unnecessary executions just to check your files.
### Hyperlink to Java mappings
This is the coolest: hover onto a step definition, hit the CTRL key and it will probably get highlighted in blue and underlined  which means there's a Java method annotated to map to your step definition. It doesn't get hyperlinked? No worries, it means you do not have a mapping for it yet! Do you have multiple mappings for the same definition (which is probably bad)? You will get a list of options when you CTRL-hover over your step!
### Step definition validation
Another cool feature: while you are editing your feature files a warning will be created if no definition can be found for a step or multiple matching definitions can be found! No more weird runtime behavior due to multiple matches! 