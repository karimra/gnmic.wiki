To display only the key-value pairs where value is a string:

```
jq '.[].updates[].values|to_entries[].value | map_values(strings)|keys'
```

this is helpful to identify which keys need a convertion to int/float if the target supports only json. Interactive example: https://jqplay.org/s/xXJ-NkYOR4