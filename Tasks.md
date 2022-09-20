Each game task should contain three separate sections: the game engine, the installer, and the configuration files.

# Game Engine Block
This section should only be filled for special instructions to install a game engine.  Possible tasks in this section includes:
* Adding *contrib* or *non-free* repositories
* Installing the latest version of *ScummVM* from the [ScummVM 🔗](https://scummvm.org) website.
* Installing a specific game engine not included in the Debian repository (e.g. QuakeSpasm-Spiked)

# Install Game Block
This section consist only of including the appropriate install role.

### Example

```yaml
- name: Installing...
  ansible.builtin.include_role:
      name: install
```

# Configuration Block
This section will include steps for the following tasks:
* Deploy custom configuration files from the template file.
* Create a Desktop Entry file