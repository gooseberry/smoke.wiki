This page will help you set up your chromebook to use the ansible playbooks provided in this repository.  

# Step by step Guide

---
<dl>
  <dt>ℹ️ INFO</dt>
  <dd><i>Follow the instructions in this section to get your system up and running.  Below the instructions, you will find the details what each step in this guide does.</i></dd>
</dl>

---

## Part One: Set Chrome flags
1. Open the Chrome browser.
1. Click on the address bar and type `chrome://flags`, then hit the Enter key.
1. Click on the search bar and type `exo-pointer-lock`.
1. Click on the drop-down menu next to the *Pointer lock for Linux applications* flag and select **Enabled**
1. Click on the search bar and type `crostini-gpu-support`.
1. Click on the drop-down meny next to the *Crostini GPU Support* flag and select **Enabled**
1. Click on **Relaunch** at the bottom of the Chrome flags window to apply the changes and restart your Chromebook.

## Part Two: Enable and Launch Linux Development Environment (LDE)
1. At the bottom right, click on the time.
1. Click on the settings Icon ⚙️.
1. Expand the **Advanced** option and click on **Developers**
1. Next to Linux development environment, Click on Turn On.
1. Follow the steps on the screen.

<dl>
  <dt>✔️ TIP</dt>
  <dd><i>The default space setting for LDE is 10G.  You may need more hard drive space if you intend to install many games.</i></dd>
</dl>

Some of the most powerful features of your Chromebook are hidden behind something called Chrome flags. A large number of these flags are designed for testing purposes and could leave your Chromebook in an unusable state. To get the best gaming experience out of your Chromebook, this section will guide your the process of setting a couple of these flags that will help avoid some of the common problems users encounter while playing games on their Chromebooks.

# Linux Development Environment - Codename: Crostini

Chromebooks have undergone significant changes in recent years, both in terms of hardware options and operating system features. Thanks to many of these changes, you can now find the Google Play Store on many Chromebook models. You can also turn on a beta option to run a linux virtual machine within your Chromebook called Crostini

Most of the instructions from this website will have you installing your games via Crostini to the Linux virtual container.