Smoke is a collection of [Ansible](https://docs.ansible.com) deployments roles, variables, and playbooks to automate the installation of various [GOG.com](https://gog.com) games on the Linux Development Environment (LDE) of a ChromeOS device.

## Description

The project sets up an Ansible control node within the Linux Environment of a Chromebook and applies the modules from this repository locally to install and configure various games from GOG.com installers. Game configurations are stored as modules within the roles section of this repository and are applied to the local system through Playbooks from the base directory of the Smoke repository. I started this project to quickly recover games on my Chromebook following powerwashing.

## Features

* **Ready to run games**.  All attempts are made to configure the games to run optimally on your Chromebook, often with modern or tweaked keyboard configurations to get your playing as quickly as possible.
* **ChromeOS Support**.  Smoke is designed to run on ChromeOS hardware, bringing support to some much beloved games to your Chromebook.
* **No Launcher Software**.  Install the game and play the game.  All the supported games will show up in the built-in Chrome App launcher, there is no additional software that tries to manage your library for you.
* **Optimized Versions**.  When available, a more recent open-source port of the game engine will be installed to replace the old engine for improved user experience.

<dl>
  <dt>Next:</dt>
  <dd>[[Getting Started]]</dd>
</dl>