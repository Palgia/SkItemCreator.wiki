# Define conditions

You can define conditions for using an item.    
This option is currently limited, but more features will be added in the future.   

# Has permission
```yaml
conditions:
  has-permission:
    value: rank.admin
```

# Has minimum stat
Only works if **SkRPG** is enabled.
```yaml
conditions:
  #Player needs to have 5 Strength at minimal to use this sword
  has-minimum-stat:
    value: strength
    amount: 5
```