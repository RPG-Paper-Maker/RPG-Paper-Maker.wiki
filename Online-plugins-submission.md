## Getting started

**/!\ First, be sure that your plugin respect the RPG Paper Maker plugins Standard. After sending your plugin, the team will evaluate it and approve or reject it with the reasons.**

You will have to send a PR on github. First, be sure to be familiar with **git**, how to **fork a project** and how to **submit a pull request**.

That means that you should:

- Click on the fork button.
- Clone your fork.
- Add a remote to the original project in order to always have access to the `develop` branch:

```bash
git remote add rpm https://github.com/RPG-Paper-Maker/Game-Scripts.git
```

Before wanting to change anything, you should first pull the develop progress in order to be sure that you have the most recent version of development:

```bash
git pull --rebase rpm develop
```

After that, you should create a branch for your plugin:

```bash
git checkout -b <choose_a_branch_name>
```

## Plugin content

In RPG Paper Maker, in your plugin export tab, choose to export the plugin in your fork in `Plugins`.
Your should also edit the `Plugins/package.json` and add your plugin name in the correct category.

## The pull request

When your edit is done, push it (always in your branch). Finally, just propose you branch as a new pull request in the original project.

The pull request name should be `[PLUGIN REQUEST] MyPluginName`.

The pull request should absolutely contain the following description:

Plugin description: `<describe here>`

Plugin tutorial (how to use): `<describe here>`

You should also send the `YourExampleProject/resources/app/Content` folder so we can quickly follow the plugin steps here.