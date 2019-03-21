Two types of files have a special meaning for Sunstone:

* Value files contains values hierarchy that can be later used to tune resource manifests generation
* Input files contains component definitions as well as helpers and resource initializers

All types of files should reside inside the `<input directory>` specified in the command line.

## Value files

These are normal YAML files. Default values file, named `values.yaml` is loaded by default, other files must be specified by `-f <file name>` command line options. The order of files matters, since the content of each file is merged with the content of previous files, overriding the values at the same paths.

## Input files

Input files are Ruby scripts with the file extension 'rb', such as `backend.rb` or `_macros.rb`. Files are loaded and processed in alphabetical order, so if you want to define helpers that are available for the rest of files, you have to put them into the files whose names starts with underscore.

Only files from the input directory are processed automatically. If you have large number of files and would like to organise them into subfolders you can tell Sunstone to process additional folders with `require_folder` command, which is available at the top level of any input file. `require_folder` (or `require_folders`) receive a list of paths, relative to the input directory, that will be loaded and processed. Folders are processed in the order they have been passed to `require_folders` and files within each folder are processed alphabetically. Here is the example, instructing Sunstone to load and process of folders 'b2b' and 'backoffice/services' folders:

```ruby
require_folders :b2b, 'backoffice/services'
```
