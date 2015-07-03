I should probably bake this into `sweatshop --help`. Commander does that for a reason.

`sweatshop config [--auto] [local|user|system]`
- Creates and edits a configuration file for sweatshop
- Defaults to creating it in your local directory
- `auto` will create the file without any prompts

`sweatshop job [--auto] <name>`
- Creates and edits a job file for sweatshop with the given name
- `auto` will create the file without any prompts

`sweatshop <start|stop>`
- Start the eye configuration

`sweatshop gears ...`
- Syntactic sugar for using [`sweatshop-gears`](https://github.com/JScott/sweatshop-gears-cli)