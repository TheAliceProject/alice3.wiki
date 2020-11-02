## Syncing with Zanata from Maven

Pushing and pulling translations is handled through the Zanata Maven plugin.

Once the Zanata account and API key are set up, synchronization is a single maven command.

From the root Alice checkout directory run:

`mvn clean compile -Pzanata`

This pulls the latest translations from the Zanata server and pushes the latest localization updates from the codebase.

It pulls all available translations and may take 45 minutes or more.