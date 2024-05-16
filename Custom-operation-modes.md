## Operation modes

To achieve this, I have developed a list of **scripts** that expand what the Tesla app provides in terms of operation modes. The scripts can operate There are individual scripts that setup the Powerwall up to operate as follows:

### Force grid charge

Source: [Force grid charge](../../scripts/grid_charge.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_grid_charge` | Battery charges from the grid at 1.8kW or 5kW |

| Dependencies / Control | Description |
|------------------------|-------------|
| `input_boolean.powerwall_battery_charge_rate_slow` | Set to true allows battery to charge at 1.8kW. Otherwise it charges at 5kW |

### Hold charge

Source: [Hold charge](../../scripts/hold_charge.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_no_discharge` | Battery will not discharge, but it may charge |

| Dependencies / Control | Description |
|------------------------|-------------|
| | |

### Force export\*

Source: [Force export](../../scripts/force_export.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_force_export` | Battery dumps its charge onto the grid |

| Dependencies / Control | Description |
|------------------------|-------------|
| | |

### Time based solar

Source: [Time based solar](../../scripts/time_based_solar.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_time_based_solar` | Same as 'Time based control' on the app, with grid export disabled |

| Dependencies / Control | Description |
|------------------------|-------------|
| `input_number.powerwall_battery_backup_reserve_operation` | Sets backup reserve to preset value whenever selecting this mode of operation |


### Self Powered

Source: [Self powered](../../scripts/self_powered.yaml)

| HA name | Description |
|---------|-------------|
| `script.powerwall_mode_default` | default mode, grid export disabled |

| Dependencies / Control | Description |
|------------------------|-------------|
| `input_number.powerwall_battery_backup_reserve_operation` | Sets backup reserve to preset value whenever selecting this mode of operation |
