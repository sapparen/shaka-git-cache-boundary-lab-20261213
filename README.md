# Shaka `.git` cache trust-boundary lab

This researcher-controlled workflow reproduces the Shaka Player screenshot
workflow's cross-job handoff. An untrusted job plants a Git hook and saves the
entire `.git/` directory. A separate trusted job checks out clean source,
restores that cache, and then runs Git with write authority.

The hook exposes a synthetic bot token and creates one harmless evidence branch
in this lab repository. No target repository or third-party system is modified.
