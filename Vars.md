Dedicated variables for every game are stored in the vars/main.yml file within the games specific roles directory.  The structure of this file must follow this outline for the installer tasks to properly interpret the information and perform the correct actions.

## Installer

<dl>
  <dt>⚠️ REQUIRED</dt>
  <dd><i>If the installer is not defined, the installer will fail.</i></dd>
  <dd><i>If the file indicated does not exist, the install task will skip extracting the game contents.</i></dd>
</dl>

Dictionary entry describing the installation file.  The attributes listed in this sections provide special instructions on how to handle the setup file.  

### Parameters
| Key | Value | Comment |
|:--|:--|:--|
| **path** | /full/path/to/file.exe | ***Required*** <br />Enter the full path of the setup file.  The install will fail without this field. |
| **sha1sum** | *string of characters* | ***Not Used***|
| **convert_filename_lowercase** | True/False | ***Required***<br />If true, all filenames will be converted to lowercase during extraction.  Otherwise, the filename cases will be preserved. |

### Example

```yaml
installer: { 
    path: "{{ home }}/setup_file_name.exe",
    sha1sum: #####,
    convert_filename_lowercase: True
    }
```

## Dependencies

<dl>
  <dt>✔️ OPTIONAL</dt>
  <dd><i>If dependencies is not defined or there are no packages listed, the ansible playbook will proceed without installing or verifying any packages on the system.</i></dd>
</dl>

List of Debian packages required for the game to work or to be installed.  Each package name in this list must match exactly the Debian package name.

### Example 

```yaml
dependencies:
    - package-1
    - package-2
```

## Base Directory

<dl>
  <dt>💡 QUICK TIP</dt>
  <dd><i>Base Directory is not used in the install task.  This field is provided to simplify the variables and reduce potential repetition.</i></dd>
</dl>

Defines the root path on the system where the game files should be installed.  For a typical installation, the game file structure will be replicated in this directory.

### Example 

```yaml
base_dir: "{{ home }}/.game_base_directory"
```

## Directories

<dl>
  <dt>✔️ OPTIONAL</dt>
  <dd><i>If dependencies is not defined or there are no packages listed, the ansible playbook will proceed without installing or verifying any packages on the system.</i></dd>
</dl>

### Example

```yaml
directories:
    - "{{ base_dir }}/data/music"
    - "{{ base_dir }}/videos"
```

## Sanity File

<dl>
  <dt>⚠️ REQUIRED</dt>
  <dd><i>If the installer is not defined, the installer will fail.</i></dd>
  <dd><i>If the file indicated does not exist, the install task will skip extracting the game contents.</i></dd>
</dl>

### Example

```yaml
sanity_file: "{{ base_dir }}/data/file1.txt"
```

## Game Files

<dl>
  <dt>✔️ OPTIONAL</dt>
  <dd><i>If dependencies is not defined or there are no packages listed, the ansible playbook will proceed without installing or verifying any packages on the system.</i></dd>
</dl>

### Example

```yaml
game_files:
  - { src: "app/data/file1.txt", dest: "{{ base_dir }}/data/file1.txt" }
  - { src: "app/music/", dest: "{{ base_dir }}/music/" }
```

### CD Images

<dl>
  <dt>✔️ OPTIONAL</dt>
  <dd><i>If dependencies is not defined or there are no packages listed, the ansible playbook will proceed without installing or verifying any packages on the system.</i></dd>
</dl>

### Example

```yaml
cd_images:
  - { bin: "app/cd1.bin", cue: "app/cd1.cue", dest: "{{ base_dir }}/game1/music/" }
  - { bin: "app/cd2.bin", cue: "app/cd2.cue", dest: "{{ base_dir }}/game2/music/" }
```

### Additional Resources 

<dl>
  <dt>✔️ OPTIONAL</dt>
  <dd><i>If dependencies is not defined or there are no packages listed, the ansible playbook will proceed without installing or verifying any packages on the system.</i></dd>
</dl>


# Examples
