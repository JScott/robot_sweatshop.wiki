[Command Line API](commandline-api)

### /tmp/.robot_sweatshop-eye-config.yaml

You might have noticed this popping up. Eye sets the working directory to '/' and you need the actual current working directory if you use relative paths. `sweatshop start` stores the working directory here so Eye can make use of it and everything works how you expect.

### segfault on OSX

If you're getting this, try running Robot Sweatshop with sudo. I'm not sure what's causing it yet. Security won't be compromised if you specify a user and group in your config.