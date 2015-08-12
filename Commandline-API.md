I should probably bake this into `sweatshop --help`. Commander does that for a reason.

`sweatshop configure [--auto] [--user]`
- Creates and edits a configuration file for sweatshop
- `auto` will create the file without any prompts
- `user` will create the file at the user level instead of in the local path

`sweatshop plan [--auto] <name>`
- Creates and edits a job file for sweatshop with the given name
- `auto` will create the file without any prompts

`sweatshop <start|stop>`
- Start the eye configuration

`sweatshop-gears install [--path] <package-name>`
- See [Sweatshop Gears](https://github.com/JScott/sweatshop-gears-cli) for more information on installing helper scripts and processes
- `path` will set the working path for downloading package metadata