## Installation
The CLI tool is a globally installed npm package that yields a symlinked executable.
```shell
npm install -g huxley-cli
```

## Configuration
Next, you'll need to establish some configuration information.  Huxley stores reusable configuration data so you don't have to type the same things over and over.  You'll end up only needed to enter simple commands, while Huxley uses various config files as the context to fill in the gaps.

The first thing to establish is your Huxley home config. Place a yaml file in your $HOME directory, `~/.huxley`.  You will be placing some sensitive information here, so we're going to make this clear:  

>**NEVER Include this File in a Repository or Share this Information Publicly!!**

<br>
**.huxley**
```yaml
huxley:
  url: "http://huxley.pandastrike.com"    # Specify the API server location

aws:
  id: MyAWSIdentity
  key: Password123
  region: us-west-1
  availability_zone: us-west-1c
  key_name: My-AWS-Key            # SSH key associated with your AWS account.

public_keys:
  - List of public SSH keys
  - One key per line
  - Grants cluster access to listed users

spot_price: 0.009
public_domain: acme.com
```

## Example Project
The command-line tool is organized with respect to several resources.  To get the whole list of resources and commands available to the CLI, simply type `huxley` into the command-line.

Please see [this example project][1] for an end-to-end walkthrough.

[1]:https://github.com/pandastrike/vanilla