### Services
You can control your connected Miele devices in different ways. The basic functions such as setting target temperature for a freezer or turning on the fan in a hub are controlled with the common interface entities (climate, switch etc) in Home Assistant.
For more advanced functions you must use services in Home Assistant. These services can be called from the UI or from automations or scripts.

### miele.set_program
Choose the device you want to adress in the UI. Note that you must not address an entity.
You must specify programId. Other parameters are optional. The support is depending on the capabilities of the device.

Example of service data:
```yaml
programId: 24
```

Full example in yaml mode:

```yaml
service: miele.set_program
target:
  device_id: f3937cdadec4c40f57920be0cd92389c
data:
  programId: 24
```

