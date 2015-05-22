Robot Sweatshop exposes some variables in the environment when it parses a GitHub or Bitbucket payload. They are:

- author
- hash
- branch
- message
- repo_slug
- source_url
- clone_url

So if you were to `echo $branch`, you would get print the branch of the commit that triggered the job.

I've found that the hash helps to make a good job ID for logging.