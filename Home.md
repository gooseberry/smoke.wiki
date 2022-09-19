Welcome to the smoke wiki!

Smoke started as a collection of small bash scripts to automate the installation of a couple of gog.com games on crostini.  Adapting my work to the ChromeOS environment, I found that power-washing my laptop or deleting and restarting the Linux Development Environment (LDE) became something that happened more often than what I was accustomed to.

There are a number of tools out there that can perform everything I need: from Lutris to the ChromeOS' own Linux backup and restore functions.  None of these appealed to me and I sought to automate the installation of a few choice games on my Chromebook in a stable, repeatable way.

I started with some bash scripts to install Quake and started copying the script and modifying it for other games.  They worked well, but there was a lot of copied code between scripts and I quickly realized that this was not sustainable because whenever I needed to change one script, I needed to change them all.  I knew I had to change my tactics to make this whole process more sustainable and scale-able.

Enter Ansible, a tool designed to automate the deployment of infrastructures.  I ported some of my scripts to Ansible tasks and playbooks and found some quick successes.  This is how the Smoke project was born.  I continue to explore Ansible and look for innovative ways to handle different situations I face while trying to automate the different installation tasks.

Thank you for taking the time to read this page.  You are more than welcome to try these Ansible functions yourself.  Feel free to fork the project and adapt it to different environments.

Check out the [Getting Started](Getting-Started) Page for instructions on how to get your first game running.