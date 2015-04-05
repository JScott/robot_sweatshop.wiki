[Command Line API](commandline-api)

### /tmp/.robot_sweatshop-eye-config.yaml

You might have noticed this popping up. Eye sets the working directory to '/' and you need the actual current working directory if you use relative paths. `sweatshop start` stores the working directory here so Eye can make use of it and everything works how you expect.

### OSX problems?

Try running everything with sudo. Kind of gross but with good configuration it shouldn't sacrifice much.