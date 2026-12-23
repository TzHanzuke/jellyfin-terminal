WARNING : THIS IS NOT YOUR USUAL JELLYFIN PLUGIN, USE ONLY WHEN ABSOLUTELY NECESSARY!

This plugin opens a terminal in Jellyfin. That's it.

Why? Because you might find yourself in a situation like mine, where your VPN service crashes and you suddenly can't access your server anymore, but you can still access Jellyfin.

I have no idea what the code does; I just had a sudden idea, asked Claude to set up terminal access from within Jellyfin, and he did it.

The only thing I know is that it opens a terminal as the Jellyfin user, just a little `su` into `systemctl start`, and you’re good to go.

The kinds of ideas that pop into your head at 3 a.m. when you can't sleep

I'll just keep here in case...

https://raw.githubusercontent.com/TzHanzuke/jellyfin-terminal/refs/heads/main/manifest.json
