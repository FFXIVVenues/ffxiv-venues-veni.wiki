# Assumptions

- You have an IDE like Visual Studio, JetBrains Rider, Visual Studio Code or Fleet.
- You have Git, Docker, and Docker Compose installed.
- You know how to set user-secrets in your IDE of choice.

# Setup Discord application

If you're staff, you may skip this step; ask Kana for the staff configuration.

1) Visit the [Discord Developers portal](https://discord.com/developers/applications) and create a new application
2) In the Bot section, generate a new Token and take note of it
3) At the bottom of the Bot section, set the Bot permissions according the [Permissions Request](https://github.com/FFXIVVenues/ffxiv-venues-veni/wiki/Permissions-Required) then generate an Invite URL
4) Use the invite URL to bring the bot into one of your servers

# Setup dependencies

If you're staff and you want  you may skip this step; ask Kana for the staff configuration.

Veni requires a data store and the FFXIV Venues API to operate. 

1) Follow the instructions to start an [FFXIV Venues Stack](https://github.com/FFXIVVenues/ffxiv-venues-infrastructure/blob/master/FFXIV%20Venues/README.md)
2) Stop the Veni Docker container

# Setup Veni

1) Clone and open the Veni solution in your chosen IDE
2) Open User Secrets for the FFXIVVenues.Veni project and Copy and paste the [Example User Settings](https://github.com/FFXIVVenues/ffxiv-venues-veni/wiki/Configuration#example-user-settings)
4) Replace the placeholder values with the appropriate value, referring to the [Configuration Documentation](https://github.com/FFXIVVenues/ffxiv-venues-veni/wiki/Configuration#example-user-settings) for details (you may have set these as Compose Variables in step 1).

# Running Veni



1) Run Veni from your IDE
2) You should now see Veni is online in your server and you may use her commands

If you're using staff Discord configuration you can access Veni Ki Dev via the Staff Discord Server or [Veni Dev Zone](https://discord.gg/YvPTxgvE5n).


