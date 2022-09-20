Installation procedures in Smoke are written as Ansible roles.  Each role are separated into three different components, variables (vars), templates, and tasks.  This page explores how each of these components are written to support games.

# Vars
Dedicated variables for every game are stored in the vars/main.yml file within the games specific roles directory.

## Format

### Install file *Required*
#### Sample

```yaml
installer: { 
    path: "{{ home }}/setup_quake_the_offering_2.0.0.6.exe",
    sha1sum: 482866072af20cd730b3ce7fc69606a63db83cad,
    convert_filename_lowercase: True
    }
```

### Dependencies *Required*

### Base Directory *Required*

### Directories *Required*

### Sanity File *Required*

### Game Files *Required*

### CD Images *Optional*

### Additional Resources *Optional*
