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

### Base Directory *Required*

### Directories *Required*

### Sanity File *Required*

### Game Files *Required*

### CD Images *Optional*

### Additional Resources *Optional*
