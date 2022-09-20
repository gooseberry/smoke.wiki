Installation procedures in Smoke are written as Ansible roles.  Each role are separated into three different components, variables (vars), templates, and tasks.  This page explores how each of these components are written to support games.

# Vars
Dedicated variables for every game are stored in the vars/main.yml file within the games specific roles directory.

## Format

### Installer

```yaml
installer: { 
    path: "{{ home }}/setup_file_name.exe",
    sha1sum: #####,
    convert_filename_lowercase: True
    }
```

### Dependencies

```yaml
dependencies:
    - package-1
    - package-2
```

### Base Directory

```yaml
base_dir: "{{ home }}/.game_base_directory"
```

### Directories

```yaml
directories:
    - "{{ base_dir }}/data/music"
    - "{{ base_dir }}/videos"
    - "{{ icon_dir }}"
    - "{{ app_dir }}"
```

### Sanity File

```yaml
sanity_file: "{{ base_dir }}/data/file1.txt"
```

### Game Files

```yaml
game_files:
  - { src: "app/data/file1.txt", dest: "{{ base_dir }}/data/file1.txt" }
  - { src: "app/music/", dest: "{{ base_dir }}/music/" }
```

### CD Images

```yaml
cd_images:
  - { bin: "app/cd1.bin", cue: "app/cd1.cue", dest: "{{ base_dir }}/game1/music/" }
  - { bin: "app/cd2.bin", cue: "app/cd2.cue", dest: "{{ base_dir }}/game2/music/" }
```

### Additional Resources *Optional*
