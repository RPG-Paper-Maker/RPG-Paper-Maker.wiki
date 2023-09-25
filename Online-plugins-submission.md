**/!\ After sending your plugin, the team will evaluate it and approve or reject it with the reasons. It is highly recommended to include a picture to your plugin (see in the edit plugins options).**

## First method: using RPG Paper Maker Discord server

You should join the Discord server here: [https://discord.com/invite/QncEnCE](https://discord.com/invite/QncEnCE). There is a channel named `#submit-plugins` were you can submit your plugins. The only thing that you need to put is a `.zip` containing the plugin folder with all your files:
* `code.js`
* `details.json`
* (optional) `pic.png`

If your plugin is rejected, you will receive a PM as soon as possible with a description of the problem. If all is OK, your plugin will be added and message will appear in the `#new-plugins` channel (and Facebook + Twitter) to promote your fresh plugin!

## Second method: Send a PR on Github

You will have to send a PR on github. First, be sure to be familiar with **git**, how to **fork a project** and how to **submit a pull request**.

That means that you should:

- Click on the fork button.
- Clone your fork.
- Add a remote to the original project in order to always have access to the `develop` branch:

```bash
git remote add rpm https://github.com/RPG-Paper-Maker/RPG-Paper-Maker.git
```

Before wanting to change anything, you should first pull the develop progress in order to be sure that you have the most recent version of development:

```bash
git pull --rebase rpm develop
```

### Plugin content

In RPG Paper Maker, in your plugin export tab, choose to export the plugin in your fork in `Plugins`.
Your should also edit the `Plugins/package.json` and add your plugin name in the correct category.

### The pull request

When your edit is done, push it (always in your branch). Finally, just propose you branch as a new pull request in the original project.

The pull request name should be `[PLUGIN REQUEST] MyPluginName`.

If necessary, you should also send the `YourExampleProject/resources/app/Content` folder so we can quickly follow the plugin steps here.