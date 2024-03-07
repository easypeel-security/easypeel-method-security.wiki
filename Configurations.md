Example of Configuration (application.yml)

```yml
easypeelsecurity:
  enabled: true
  log:
    enabled: true
    level: DEV
```

# easypeelsecurity.
|Name|Required|Description|Default|Value Sets
|--|--|--|--|--|
|enabled|x|You can set whether easypeelsecurity is enabled globally.|true| true, false |
|log.enabled|x|Enable visible console logs in the library.|false| true, false|
|log.level|x|When console logs are enabled, specify how visible the logs should be.|PROD| PROD, DEV |
