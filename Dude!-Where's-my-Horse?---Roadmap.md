# 2.0.1 (mid- to late-January)
* ZAWA 1.5.2 support
  * Requires changes to taming
  * Potentially requires changes to isTeleportable
* All current *enhancement* labeled issues not also marked as *future*.

# 2.1.0 (late February)
* Proper AI pathing implementation. (May be moved back to 2.0.1 if it's just a simple issue & I'm dumb.)
* Support proxies for:
  * Ice & Fire
  * Dragon Mounts
  * Elemental Pets
  * Mooland
  * Various Oddities
  * Natural Fauna
* Implement proxies through an externalisable API:
  * Allow mods to register their own proxies if DWMH is present.
* Networked configuration should transmit the following configurations:
  * Summon cost items
  * Summon cost amount
  * Repair items
* Networked message system which transmits entity information instead of TextComponents
* Handling of DWMH-specific sound events to enable for client-side configurations
* Full rewrite of config system to separate into server/client sections.
* All enhancement & bugs marked "future".