Hi,

SeeVar has moved on quite a bit since the older pre-Alpaca builds, and I’m preparing a cleaner upgrade checkpoint for testers.

The main architectural change is that hardware control now uses the Seestar’s built-in Alpaca interface on port 32323, rather than the older TCP-era control path. The internal mission flow has also been standardized more clearly, and I’m currently finishing the postflight science hardening work before I ask testers to move over.

My preference is to give you an upgrade point that is worth the effort, rather than dragging you through intermediate churn. So I’m holding the wider tester upgrade until the current postflight checkpoint is in place.

When that checkpoint is ready, the upgrade will roughly be:

- back up `config.toml`
- pull the latest repo
- refresh the Python environment
- verify Alpaca responds on port 32323
- rerun the preflight pipeline
- run a simulator pass before live use

I’ll send a proper upgrade note when that checkpoint is ready.

For now, if you’re still on the older version, there is no action required yet unless you specifically want to help test the migration path itself.

Thanks again for testing this at this stage. It’s genuinely helpful.