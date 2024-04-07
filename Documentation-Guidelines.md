Welcome to the 23-24-Production wiki!

# Using the Documentation
## Editing on your Local
### Prerequisite
- Be able to use the git cli (not necessarily the gh cli, though that's a valuable skill too)
	- If you're not sure if it's installed, run `git --version`
	- If it's not installed, you can follow the [instructions to install it](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
### Steps
1. Open your preferred command line
2. `cd` into the directory that you want to clone the wiki into 
3. Run `git clone https://github.com/CSG-4013/23-24-Production.wiki.git`
## How does the custom sidebar work?
The custom sidebar is generated using the [github-wiki-sidebar package.](https://github.com/adriantanasa/github-wiki-sidebar) It solves the issue of GH Wiki not supporting directories out of the box. 
### Edits made on the web
If you're only editing the wiki from the **GH website**, here is what you need to know:
- If you're adding a new file that needs to show up in a "directory," name it as follows:  `Top Level Directory Name_Sub Directory Name_File Name`
	- For example: `Development_User Guides_Dialogue System`
- It won't show up in the sidebar until the sidebar is regenerated using the plugin. This only happens when the wiki is cloned and edited locally. This means that you have two options:
	- Clone the wiki and [Generate the Sidebar yourself](Home#Generate-the-Sidebar)
### Generate the Sidebar
#### Prerequisites
- Have the wiki [cloned for local editing](#Editing-on-your-Local)
- **Have [Node.js and npm installed](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)**
#### Steps
1. Open your preferred terminal
2. Run `npm install github-wiki-sidebar -g` to install the package
3. Run `github-wiki-sidebar --silent` to generate the sidebar using the preconfigured settings 
	- If preferred, you can generate the sidebar **and push the changes** by running `github-wiki-sidebar --git-push`
#### Recommended Next Step
- [Set up a pre-commit hook to automatically generate the sidebar](#Automatically-Generate-Sidebar-before-Committing)
### Automatically Generate Sidebar before Committing
Git hooks are a useful way to automate tasks such as linting (formatting) and running tests. 
#### Prerequisites
- Have the wiki [cloned for local editing](#Editing-on-your-Local)
- Be able to manually [Generate the Sidebar](#Generate-the-Sidebar)
#### Steps
1. Navigate to the directory that you cloned the wiki into
2. Open the `.git` folder. You may have to show hidden files first.
3. Open the `hooks` directory
4. **Optional**: Take a look at the `pre-commit.sample` file for an example of what a pre-commit hook with more steps might look like
5. Create a file called `pre-commit` in the hooks directory. **Important**: the file should **not have an extension**. You are creating `pre-commit` **not** `pre-commit.txt`
6. Copy the following into the file.
```
#!/bin/sh

# generate the sidebar
github-wiki-sidebar --silent

echo "Successfully completed pre commit hook!"
```
7. Commit and push some changes to the documentation and make sure the sidebar updates! Congrats!