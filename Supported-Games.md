*This install method was last tested on 2022-10-02 on Chrome 105.*

# Requirements
If you haven't yet installed smoke, head on over to the [[Home]] page for instructions on how to get Smoke running on your Chromebook.  You'll find instructions on how to get your ChromeOS device ready to install this game.  After you've done that, follow the instructions below to get the game installed.

# Instructions
After smoke is installed, you can install any of the supported games by following the steps below.  

1. Open the Chrome browser App and go to your [GOG Library](https://www.gog.com/en/account)
1. Select *The Ultimate Doom* from your library to expand the download options.
1. Click on the link under *DOWNLOAD OFFLINE BACKUP GAME INSTALLERS*.  This will download **setup_the_ultimate_doom_1.9_(28044).exe** to your **Downloads** folder.
1. Once the download completes, open the **Files** app and browse to the **Downloads** folder.
1. Drag the installer into the **Linux files** folder to copy it to your **crostini** home directory.
1. Start the Terminal App.
1. Copy and paste the following two commands onto the terminal to install **The Ultimate Doom**.

~~~bash
cd ~/git/smoke
ansible-playbook -i hosts doom.yml
~~~

## Supported Games

| Game | Install File | Ansible command | Game Engine | ChromeOS App |
|:--|:--|:--|:--|:--|
| Descent II | setup_descent_2_1.1_(16596).exe | `ansible-playbook -i hosts descent2.yml` | [[DXX-Rebirth]] | D2X-Rebirth |
| The Dig | the_dig_en_gog_2_20100.sh | `ansible-playbook -i hosts dig.yml`| [[ScummVM]] | The Dig |
| Doom II | setup_doom_ii_with_master_levels_1.9_(28044).exe | `ansible-playbook -i hosts doom_2.yml` | [[GZDoom]] | Doom II |
| Epic Pinball: The Complete Collection | epic_pinball_the_complete_collection_en_1_0_16760.sh | `ansible-playbooks -i hosts epic_pinball.yml` | [[DOSBox]] | Epic Pinball |
| Final Doom | setup_final_doom_1.9_(28044).exe | `ansible-playbook -i hosts final_doom.yml` | [[GZDoom]] | Final Doom - TNT:Evilution *and* Final Doom - The Plutonia Experiment |

The installation script will take a few minutes to complete.  Once the it's done, you can start the game by clicking on the *The Ultimate Doom* from the ChromeOS Application Launcher.  The icon will be located in a group labelled *Linux apps*.  Have Fun!

# Additional Information
This game runs on the GZDoom game engine.  Check out the GZDoom section of this site to see how *Smoke* integrates these games with your system. Also have a look at the official GZDoom website to get more information about how this game engine works.

[GZDoom](https://zdoom.org/downloads)



## [[Descent II]]
Descent 2, like its predecessor, brings the idea of 6 degrees of freedom (6dof) to the first person genre.  Fast-paced 3 dimensional mazes that are filled with traps and robots intent on killing anything that moves create an environment designed to leave you lost and wondering which side is up while frantically fighting to stay alive.

## [[The Dig]]
The Dig is a brilliant experience that dives us masterfully in a strange, but beautiful alien world, full of secrets and surprises.  The game with such an amazing soundtrack that it was released on CD and is available in record stores as we speak.  The Dig is a masterpiece in gaming, and a work of art.

## [[Epic Pinball]]
This game rocks, starting with the awesome music, through the graphics and the great collection of intuitive tables such as the tribute to Epic's first game, Jill of the Jungle, with a table called 'Jungle Pinball'.  They would later develop Extreme Pinball which is a fast paced, surrealistic pinball game.

## [[Gabriel Knight: Sins of the Fathers]]

## [[Indiana Jones and the Fate of Atlantis]]
Indiana Jones and the Fate of Atlantis stands out as an example of how an adventure game should be made.  With multiple paths to complete the game, adding a ton of replay value.  A plot better than any of the movies, and some of the best puzzles in the whole genre.  A well used licensed game.

## [[Quake 2]]
Coming out only 1 year after the original, Quake 2 introduces the concepts of stories and purpose to level designs.  Combined with an amazing adrenaline pumping heavy metal soundtrack composed by Sonic Mayhem, the game pulls you into the center of a war between humanity and the Strogg.

## [[Quake]]
ID software's followup to the Doom series.  Quake set the new standard for first person shooters introducing fully 3D environments.  With tight controls, an endless supply of monsters to shoot down, and an atmospheric soundtrack from Nine Inch Nails, Quake is the pinnacle of FPS games from the 1990s.

## [[Sam and Max: Hit the Road]]
A classic point-and-click adventure game with great humour, excellent voice acting, and a beautiful art style.  Sam and Max provide a near endless supply of one-liners and puns each one more crude than the last.  In a collection of adventure games, Sam and Max: Hit the Road fun and funny at an unparalleled level.

## [[Theme Hospital]]
A variation on the business management style game, Theme Hospital put you in charge to building and running a hospital, to hysterical results.  There's strategy involved to running a successful hospital, but the focus here is on having fun.  Tackle the challenges through 12 different hospitals in a game that stands the test of time.

## [[Tie Fighter Collector's CD-ROM (1995)]]


## [[Torchlight II]]
Casual, fun, and addictive.  A rewarding game with an endless supply of increasingly powerful loot to deal with increasingly powerful monsters.  The game world is beautiful and the leveling system is perfectly matched in this amazing action role playing game created with a timeless yet fresh art style.

## [[XCOM: UFO Defense]]
Turn-based tacticle combat was perfected with X-COM: UFO Defense.  The quality and depth of play in this game is a masterpiece on it's own.  Be prepared to sink hours into this game with a steep learning curve and a rewarding system that keeps players engaged to the very end.

## [[XCOM: Terror from the Deep]]
