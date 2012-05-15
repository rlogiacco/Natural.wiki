This project aims to build a set of Eclipse plugins to provide a smooth experience in editing and maintaining BDD files.
The currently supported languages are [Cucumber (Gherkin syntax)] (http://cukes.info/) and [JBehave](http://jbehave.org/), the latter still in early development stage.

## Install
**This plugin requires Eclipse 3.6 or above and Xtext 2.1 or above.**

If you need instructions to install the plugin please have a look at the [installation guide](https://github.com/rlogiacco/bdd-eclipse/wiki/Installation-Guide) otherwise go straight into the [downloads section](https://github.com/rlogiacco/bdd-eclipse/downloads).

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