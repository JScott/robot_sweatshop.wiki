These are not implemented yet! Yet.

I should probably bake this into `sweatshop --help`. Commander does that for a reason.

`sweatshop config [--edit] [--reset]`
- Create a configuration file for sweatshop
- `edit` will additionally open the file in your system editor
- `reset` will replace the file with the default file

`sweatshop directory`
- DEPRECATE

`sweatshop job [--edit] [--reset] [--check] [--list] <name>`
- Create a job file for sweatshop with the given name
- `edit` will additionally open the file in your system editor
- `reset` will replace the file with the default file
- `check` will do some light validation to make sure your syntax is valid
- `list` will list all the currently available jobs

`sweatshop audit [job-name]`
- Lists all available jobs
- Validates the syntax of a job file

`sweatshop setup`
- Create the appropriate config directories owned by the appropriate user and group

`sweatshop <start|stop>`
- Start the eye configuration