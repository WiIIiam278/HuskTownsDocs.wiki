**Towns** are at the heart of the HuskTowns plugin. All towns have one mayor and can have a certain of members dependent on the town level. Members can additionally be trusted to give them additional privileges. The main purpose of towns, however, is to claim land. Towns can claim a certain number of chunks in the world which will be protected from grief by outsiders. Claimed chunks within a town can then be made into plots which players can then be assigned and added to - or farms, which can provide public utility.

## Creating a town
<details>
  <summary>Click to expand!</summary>
<img src="https://i.gyazo.com/3bbff68b56aa23b4a8be5301ee227bb2.gif" height="275" />

To create a town, use the `/town create <name>` command. Mayors can disband towns with the `/town disband` command.
</details>

## Joining a town
<img src="https://i.gyazo.com/6e556422494dcee55bb9968098b94683.gif" height="275" />

The mayor of a town, as well as trusted citizens can invite players to your town with the `/invite <player>` command. That player will receive a message saying that they have been invited  to the town which they can click to accept/deny, or reply manually with the `/invite accept/deny` commands.
Players can leave the town with the `/town leave` command. The mayor cannot leave a town; they must disband first.

## Trusted citizens
<img src="https://i.gyazo.com/360f2ea7187a089df9766cd804e7b9fc.gif" height="275" />

The mayor can promote citizens with the `/promote <player>` command. They can also demote them to regular citizenship status with the `/demote <player>` command.

## Claiming land & the town map
<img src="https://i.gyazo.com/047f7c3e82d49e04e629d29169f4fd66.gif" height="275" />

The mayor and trusted citizens can create claims with the `/claim` command which claims the chunk they are standing in, but they can also use the `/map` command to bring up the town map first, which displays nearby claims on a grid map in chat. Dithered grey chunks on the map indicate wilderness and by clicking on these they can claim them easily. Claiming a chunk will bring the updated map up again to make this process quick and easy.

It's also possible to inspect claims you have created by right clicking with a stick (the tool can be configured), showing claim borders. More information can be brought up through the `/claim info` command.

By default, claimed chunks you make will only allow trusted citizens and the mayor to build within, but you can make plots and farms to manage privileges easily.

## Town plots
<img src="https://i.gyazo.com/c0cf73a97256245ad53fdd8bd4f2b79c.gif" height="275" />

Plot claim chunks can be assigned to or claimed by a plot owner and also have additional plot members.

To make a claim into a plot, stand in it and type `/plot`. The claim will then become an unassigned plot within the town.

Town residents can then type `/plot claim` to claim the plot. However, trusted citizens and mayors can also assign the plot to a member of your town if they prefer. To do this, stand in the unassigned plot and type `/plot assign <player>`.

The owner of that plot, trusted citizens and the mayor will then be able to build in it. However, if more players need to be added to the plot this is possible through the `/plot trust <player>` command. Additional plot members do not have to be part of the town, too, so this allows you to add guest access to build in your town. You can remove plot members with `/plot untrust <player>` and all information about plots can be viewed with the `/plot info` or `/claim info` command while standing in it.

Finally, you can use the `/plot` command again, or the `/plot remove` command to make the claim a regular claimed chunk again, which will also clear the owner and any other players added to the plot.

## Town farms
<img src="https://i.gyazo.com/332144ada95dfbdd00737aa094980ba9.gif" height="275" />

Farm claim chunks let any regular member of the town build within them, perfect for town farms and public works projects. Stand in a claim and type `/farm` to make it a farm - and use this command again to return a farm chunks to a regular claim.