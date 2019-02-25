Three types of files have a special meaning for Sunstone:

* Values files contain values hierarchy that can be later used to tune resource manifests generation
* Helpers files contain helpers and resource initializers, providing common, well, helpers, for the components
* Components files contain actual components definitions, using both values and helpers

All types of files should reside in the `<input directory>` specified in the command line.

## Values files

These are normal YAML files. Default values file, named `values.yaml` is loaded by default, other files must be specified by `-f <file name>` command line options. The order of files matters, since the content of each file is merged with the content of previous files, overriding the values at the same paths.

## Helpers files

Helpers files are loaded right after values files are processed and values context is built, but before actual component files are processed. Helper files can define global helper methods, set up resource initializers and define resource helpers. The Helpers file name should start with underscore sign and have `rb` extensions, so `_helpers.rb` is the valid Helpers file.

## Components files

Components files contain components definitions and executed in the context of *Release*. They are loaded when values hierarchy (available through `V`) is built, all resource initializers and helpers are configured and do not require any additional initialization. Components files can start with any character, except underscore and should have `rb` extension.