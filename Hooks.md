## Vault (recommended)
**Plugin Description:**<br>
Vault is a core Minecraft server library/plugin that acts as a bridge between different economy, permissions, and chat systems. Instead of each plugin having to support dozens of APIs, Vault provides a single unified interface. This lets plugins like shops, minigames, or protection systems work seamlessly with whichever economy or permissions plugin a server chooses. Vault itself doesn’t add features for players—it provides stable, universal integration so that plugins across the server can communicate reliably. It's considered an essential dependency for many major Bukkit/Spigot/Paper plugins.
[View plugin](https://github.com/MilkBowl/Vault)

### Use vault as the players money-wallet
While QuickStocks does offer a customized option to store players money in the plugin itself, it does not integrate well with other plugins with currency. Hooking into Vault lets you redirect all earnings and losses into vault so that other economy plugins are seamlessly integrated with QuickStocks. Vault is automatically hooked into once it runs on your server.

---

## ChestShop
**Plugin Description:**<br>
ChestShop v3 is a classic, easy-to-use Minecraft trading plugin that lets players create shops using simple chests and signs. A player places a chest, puts items inside, and attaches a formatted sign to turn it into a functioning shop without commands. Other players can buy or sell items by right-clicking, while the plugin automatically handles pricing, stock checks, and money transfers. ChestShop is one of the most widely used economy plugins thanks to its simplicity, server performance, and compatibility with major economy systems like Vault.
[View plugin](https://github.com/ChestShop-authors/ChestShop-3)

### Setup shops as a company
### Manage chest-access for company jobs
Players with access to job configurations are able to define which employees are able to manage (fill, empty) the chestshops and who not.
By adding `/company editjob <company> <job> chestshop`, people get access for this operation.

---

## WorldGuard
**Plugin Description:**<br>
WorldGuard is a powerful Minecraft server plugin used to protect areas and control gameplay mechanics. It allows server owners to create regions with customized rules—such as preventing griefing, blocking certain actions, controlling mob spawning, or enabling special behaviors. With its flexible flag system, WorldGuard provides fine-grained control over what players and entities can do in defined zones. It’s commonly used alongside WorldEdit and is considered one of the essential tools for managing, securing, and customizing multiplayer Minecraft worlds.
[View plugin](https://modrinth.com/plugin/worldguard/versions)

### Flag: `quickstocks-plots`
Defines rather companies shall be allowed to buy & manage plots in a specific worldguard region or not.
- `DENY`: Restricts this operation
- `ACCEPT`: Allows this operation
Standard is `ACCEPT`

### Flag: `quickstocks-trading`
Defines rather players can call `/market`and manage their portfolia in this worldguard region or not.
- `DENY`: Restricts this operation
- `ACCEPT`: Allows this operation
Standard is `ACCEPT`

---