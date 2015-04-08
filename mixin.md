## Mixin
Huxley provides mixins, which is simply a templatized launch description. A launch description, in turn, is three files: a Dockerfile, and service init file, and a config.yaml file.

You add mixins to your application repo, fill out configuration details via a prompt (upon mixin creation), and instantiate the templates in the process in the deployment (after the git push). 

Mixins supported will include Node.js, Redis, ElasticSearch, and Kibana.

`huxley mixin [command] [mixin name]` should be run in the root directory of your repo.  

Note: You need to run [`huxley init`][2] in the root directory before you can create any mixins.

```shell
[20:18:22]: /projects/vanilla/ $ huxley mixin add node
```

## The Interviewer
The interview is a prompt that will allow for configuration, overriding any default values.  Default values will be in parentheses.  Not all configurations will have defaults, nor will all be required.

Node example:
```
[20:19:29]: /tmp/vanilla $ huxley mixin add node
What is the service name? (vanilla) foobar
On what port is the service listening? (3010) 3090
What is the application start command? (npm start)
```

Many, but not all, configuration options will usually be stored in the mixin's yaml file:

**/tmp/vanilla/launch/foobar/foobar.yaml**
```yaml
port: "3090"
host: 127.0.0.1
start_command: npm start
```

## Scaffolding
Running mixin add will create a folder in the launch directory of repo root directory.  For example, if your repo path is `/home/vanilla/`, the folder generated for a mixin named "foobar" will be at `/home/vanilla/launch/foobar/`.

#### Node.js
The interview will ask three configuration questions:
- `service_name`: the name for this mixin
- `port`: the external port of exposure, defaulted to 3010
- `start_command`: the command to run the server, defaulted to `npm start`

#### Redis
#### ElasticSearch
#### Kibana

For example, running `huxley mixin node`, and naming your Node.js service "foobar" will create `home/vanilla/launch/foobar/...`.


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
[2]:https://github.com/pandastrike/huxley/wiki/init