If you don't provide a `branch_whitelist` value, there will be no verification of what branch was pushed. If a whitelist is provided then it will check the payload for the `branch` variable.

If you don't have a list of commands then the job won't run. There's no point to a job without some commands to run.

If you don't have a list of environment variables then nothing beyond the payload data gets added to the environment.