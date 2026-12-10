> Generated from docs/USING.md on dev. Edit that file in the repo, not this page.

# Updates

On Windows, FRIDAY checks a new version before it replaces anything. It downloads the update, checks its signature and checksum, unpacks it into a temporary folder without installing it, and runs a short test of the unpacked programs there (the versions agree, FRIDAY starts, a saved note comes back, a risky step still asks). If a test fails, the update is not installed, your current FRIDAY is left untouched, and Settings says which test failed in one sentence. If the test itself cannot run, the update goes ahead and the usual health check and rollback still apply. The switch is `staged-update-check`.

When no model answers, FRIDAY stops trying further providers after about 20 seconds for each model step (a question can take two) instead of trying every provider in turn, skips providers that just failed until their cool-down ends (it honours a provider's "try again in N seconds"), and says plainly that none could answer. `friday feature fast-fail-chain off` restores the old behaviour.
