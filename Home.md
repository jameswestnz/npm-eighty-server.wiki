Welcome to the node-eighty wiki!

Unfortunately, there is nothing to use quite yet. I'm wanting to design something that is simple and usable before jumping in. I'm not even sure there's a valid reason to build this, hence the planning first.

Essentially, the idea is to create a lightweight nginx alternative in node. I know there's a bunch of options out there, and most people would likely just roll their own. However I've had a few instances recently where I've needed to run a reverse proxy and node made sense. Ideally I'd have an easy to configure module that does the heavy lifting for me, and all I need to provide is an app-level config.

So my current requirements are:
- The service runs as root (for access to port 80 etc)
- Each app runs as a child worker under another users uid
- Per app configs, similar to .htaccess, but node
- Reverse proxy
- Direct file serving
- Hooks - think auto app/service starting on request or service restart, child worker restart on config change, etc
- Logging - needs to be global logging, but also hooks for an apps config to write it's own config etc.