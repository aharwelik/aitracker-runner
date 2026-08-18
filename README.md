# aitracker-runner

Public Actions shell for the AITracker pipeline (bluetechgreen.com/AITracker).
The site repo is private and its Actions are unavailable; public standard-runner
minutes are free, so the four data lanes + the gated deploy run here instead.
Each run checks out the site repo over a single-repo write deploy key, runs the
identical collectors / fence, pushes durable data back, and rsyncs to the host.

No site content is stored in this repo. No pull requests are accepted.
