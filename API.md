# API Documentation
Here's the documentation I mentioned in the [README](README.md). If you are an end-user, you probably have the wrong page.
# Functions
## `Auth` and `Deauth`
CleverLever has a very insecure authentication system, via 2 functions: `auth` and `deauth`.
### `Auth`
```lua
cleverlever.auth(input)
```

Takes an input variable and sees if it is correct. Has a 5-second cooldown to prevent [brute-force attacks](https://en.wikipedia.org/wiki/Brute-force_attack).
### `Deauth`
```lua
cleverlever.deauth()
```
Deauthenticates with the system. Takes no arguments.
## `on` and `off`
Toggles the lever on and off. Requires authentication.
#### Usage
```lua
cleverlever.on()
cleverlever.off()
```