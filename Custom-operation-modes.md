## Operation modes

This is a list of **scripts** that expand what the Tesla app provides in terms of operation modes. The scripts can operated directly or via a [selector and an automation](Automations#custom-operation-mode-selector).

### Force grid charge

Source: [Force grid charge](../blob/main/scripts/grid_charge.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_grid_charge` | Battery charges from the grid at 1.8kW or 5kW |

| Dependencies / Control | Description |
|------------------------|-------------|
| `input_boolean.powerwall_battery_charge_rate_slow` | Set to true allows battery to charge at 1.8kW. Otherwise it charges at 5kW |

### Hold charge

Source: [Hold charge](../blob/main/scripts/hold_charge.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_no_discharge` | Battery will not discharge, but it may charge |

| Dependencies / Control | Description |
|------------------------|-------------|
| | |

### Force export\*

This mode relies on a utility rate plan on the app with a 'sell price' at least higher than the 'buy price' at the time you wish to export. In my case the sell price is over twice as high as the buy price, which is entirely artificial. But it is the only way I found that *coerces* the Powerwall into exporting to the grid. The way to control grid exports in addition to having the utility rate plan (maybe you don't always want to export, or not for the full period in which the utility rate plan makes this favourable...) is to switch the Powerwall's 'Energy exports' between 'Everything' and 'Solar'.

Source: [Force export](../blob/main/scripts/force_export.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_force_export` | Battery dumps its charge onto the grid |

| Dependencies / Control | Description |
|------------------------|-------------|
| | |

### Time based solar

Source: [Time based solar](../blob/main/scripts/time_based_solar.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_time_based_solar` | Same as 'Time based control' on the app, with grid export disabled |

| Dependencies / Control | Description |
|------------------------|-------------|
| `input_number.powerwall_battery_backup_reserve_operation` | Sets backup reserve to preset value whenever selecting this mode of operation |


### Self Powered

Source: [Self powered](../blob/main/scripts/self_powered.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_default` | default mode, grid export disabled |

| Dependencies / Control | Description |
|------------------------|-------------|
| `input_number.powerwall_battery_backup_reserve_operation` | Sets backup reserve to preset value whenever selecting this mode of operation |
