# Description
Smoke is a project with the goal to automate and configure the installation of various [GOG.com](https://gog.com) games on a ChromeOS device.  The project aims to remove the need for interaction and will take extra steps to configure game assets to work with modern open-source engines when available.

Smoke calls a series of automation task through a platform called [Ansible](https://docs.ansible.com) to setup the Linux Development Environment (LDE) of a Chromebook to a known working state for the selected game.  While similar to other projects like [Lutris](https://lutris.net/), this project's focus lies strictly in getting the games installed and running.  There is no plan to build a launcher or a gui around these scripts.

## Features

* **Ready to run games**.  All attempts are made to configure the games to run optimally on your Chromebook, often with modern or tweaked keyboard configurations to get your playing as quickly as possible.
* **ChromeOS Support**.  Smoke is designed to run on ChromeOS hardware, bringing support to some much beloved games to your Chromebook.
* **No Launcher Software**.  Install the game and play the game.  All the supported games will show up in the built-in Chrome App launcher, there is no additional software that tries to manage your library for you.
* **Optimized Versions**.  When available, a more recent open-source port of the game engine will be installed to replace the old engine for improved user experience.

| *Previous* | *Next* [[Getting Started]] |
|:-:|:-:|