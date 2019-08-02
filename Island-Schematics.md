# Creating an Island Schematic

Tastybento: "Create an island schem. I recommend you start with the default one. Don't forget to include the spawn here sign.
Create corresponding nether and end world schems if they need to exist. They should be named nether-name and end-name where name is the name of the over-world island. For example: donor, nether-donor, end-donor."

## Step by step processes
1. Create an island. Include a bedrock block at the bottom center of your island and a [spawn_here] sign.
2. Set schematic positions using: /bsb blueprint pos1/pos2
3. Copy schematic using: /bsb blueprint copy
4. Save schematic using: /bsb blueprint (name). If you are saving a end or nether island, it should be nether-(name) or end-(name).
5. Give players permissions to your island: bskyblock.island.create.(name). Example: bskyblock.island.create.donor

### Optional
1. Add a sign saying: Welcome to Skyblock [name]!


## Accessing the new island
Tastybento: "The player issues the command /is create donor or /is reset donor to create their donor island.
For step 4, you can use other plugins that run commands to create your own GUI if you like.

Right now, we're trying to focus on making sure the plugin is stable and works with a core set of features. For the schems side of things, there will be a separate add-on to enable selection of island types but it has not been coded yet.
Before there's a flashy GUI, the current way to enable alternative schems is via the /is create or /is reset commands and permissions."


Source: https://github.com/BentoBoxWorld/BSkyBlock/issues/89 (Taken from Tastybento)