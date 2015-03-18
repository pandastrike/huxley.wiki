## Init
The init function will get generate the foundational huxley.yaml and launch directories, allowing you to start using Huxley.

`huxley init` should be run in the root directory of your repo.

```shell
/projects/vanilla/ $ huxley init
```

## Scaffolding
`init` will generate a huxley.yaml file in the repo root directory, automatically setting the app_name to that of the repo directory's.  For example, if your repo path is `/home/vanilla/`, the file generated will be at `/home/vanilla/huxley.yaml`, and the app_name will automatically be set to `vanilla`.  This value should not be changed.

<br>
**huxley.yaml**
```yaml
app_name: "vanilla"
```

This command will also generate a launch folder in the repo root: `/home/vanilla/launch/`, where any future [mixins][2] will be stored.  For example, running `huxley mixin node`, and naming your Node.js service "foobar" will create `home/vanilla/launch/foobar/...`.


The end result of your directory should be similar to (not including non-generated content):
```
+-- vanilla
|   +-- huxley.yaml
|   +-- launch
    |   +-- foobar
        |   +-- Dockerfile.template
        |   +-- foobar.service.template
        |   +-- foobar.yaml
```
        
## Example Project
The command-line tool is organized with respect to several resources.  To get the whole list of resources and commands available to the CLI, simply type `huxley` into the command-line.

Please see [this example project][1] for an end-to-end walkthrough.

[1]:https://github.com/pandastrike/vanilla
[2]:https://github.com/pandastrike/huxley/wiki/mixin