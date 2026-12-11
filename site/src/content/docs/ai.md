---
title: "AI"
description: "Augur gives programs AI over the session bus, and it can be turned off for the whole session."
section: Going Further
order: 4
---

[Augur](https://github.com/matthewp/augur) is an AI service any program on
the session bus can ask: the providers, keys and models are set up in its own
config (`~/.config/augur/config`), not in each program. None of GemWM's own
programs use it at present.

## Turning it off

To turn AI off for the whole session:

```
[ai]
enabled = false
```

`gemwm-session` reads this when you log in and tells Augur (by
`AUGUR_DISABLED` in the session's environment), so it says it's off to every
program that asks. It takes effect at the next login.
