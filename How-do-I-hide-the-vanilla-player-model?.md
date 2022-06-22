There are two different solutions for both the prewrite and rewrite. See below for both versions.

## Prewrite

```lua
for key, value in pairs(vanilla_model) do
	value.setEnabled(false)    
end
```

## Rewrite

```lua
vanilla_model.ALL:setVisible(false)
```