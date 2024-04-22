Define all crafts in **crafts.yml**. Custom crafts only works
from items registered in SkItemCreator.

You can find below the default **crafts.yml** file featuring an example
for the item god-pickaxe.

```yaml
#Register custom craft 
crafts:
  god-pickaxe:
    #Does it needs a permission ? If yes, write it
    permission: godpickaxe.craft
    items:
      x: AIR
      n: NETHER_STAR
      p: ultra-pickaxe
    layout:
      top-line: x, n, x
      mid-line: n, p, n
      bot-line: x, n, x
```

