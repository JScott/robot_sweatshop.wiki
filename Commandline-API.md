These are not implemented yet! Yet.

I should probably bake this into `sweatshop --help`. Commander does that for a reason.

Interactive mode by default? I can create YAML files for you and that's likely what you want.

`sweatshop config [--edit] [--reset] ????`
- Create a configuration file for sweatshop
- in local/home/system? interactive defaults? noninteractive version?

`sweatshop job [--edit] [--reset] <name>`
- Create a job file for sweatshop with the given name
- `edit` will additionally open the file in your system editor
- `reset` will replace the file with the default file

`sweatshop audit [job-name]`
- Lists all available jobs
- Validates the syntax of a job file

`sweatshop <start|stop>`
- Start the eye configuration