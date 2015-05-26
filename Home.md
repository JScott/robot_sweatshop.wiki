### /tmp/.robot_sweatshop-eye-config.yaml

You might have noticed this popping up. Eye sets the working directory to '/' and you need the actual current working directory if you use relative paths. `sweatshop start` stores the working directory here so Eye can make use of it and everything works how you expect.

### Configuration directories

Robot Sweatshop looks for configuration files in this order of least to most priority:
- The gem directory for defaults
- `/etc/robot_sweatshop`
- `~/.robot_sweatshop`
- `./robot_sweatshop`

It's up to you to set the appropriate permissions for these directories.