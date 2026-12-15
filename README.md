> **⚡ Bitmask Fork (`RonStay/battery-cell-card`)**  
> A fork of the original [jinx-22/battery-cell-card](https://github.com) that adds support for an **active balancer bitmask** (for JK-BMS, Daly, SmartBMS, etc.).

![Bitmask Balancing Preview](preview-bitmask.png)

### ✨ Features added in this fork
* **Balancer bitmask reading:** When the entity specified in `balance_sensor` is in the `on` state, the card automatically reads its `cells` attribute (a string such as `0010101010`, where the rightmost character corresponds to the first cell).
* **Pulsing blue highlight:** Any cell with a bit value of `1` is highlighted with a blue glow.
* **Multi-path energy flow lines (`show_balance_flow: true`):** Animated light-blue energy streams flow simultaneously from all cells identified in the bitmask toward the cell with the lowest voltage.

#### Example YAML configuration
```yaml
type: custom:battery-cells-card
balance_sensor: binary_sensor.samokat_x_black_balansir # must contain a 'cells' attribute, e.g., "0010101010"
show_balance_flow: true
```

---
