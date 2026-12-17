# 🔋 Battery Cells Card (Bitmask Fork)

[![HACS Custom](https://shields.io)](https://github.com)
[![GitHub Release](https://shields.io)](https://github.com)
[![License](https://shields.io)](LICENSE)

> A fork of [jinx-22/battery-cell-card](https://github.com) that adds **active balancer bitmask support** (for JK-BMS, Daly, JBD/SmartBMS, ESPHome, etc.) and **multi-cell energy flow animations**.

![Bitmask Balancing Preview](preview-bitmask.png)

---

## ✨ What's New in This Fork

* **Balancer Bitmask Parsing (`cells` attribute):** When the entity configured in `balance_sensor` is `on`, the card reads its `cells` attribute—a binary string of `0`s and `1`s evaluated **from right to left** (the rightmost character corresponds to Cell #1).
* **Pulsing Blue Cell Highlight:** Every cell with a `1` bit in the mask glows with a smooth pulsing blue border and inner aura.
* **Multi-Source Balance Flow (`show_balance_flow: true`):** Animated blue energy lines flow simultaneously from **all** actively balancing cells in the bitmask to the cell with the lowest voltage.
* **Standalone Custom Element (`custom:battery-cells-card-bitmask`):** Registered under its own element name so it can coexist alongside the original card without conflicts.

---

## 📦 Installation via HACS

1. Open **HACS** in Home Assistant → click the **three dots** (top right) → **Custom repositories**.
2. Paste the repository URL:
   ```text
   https://github.com
   ```
3. Select **Dashboard** as the category and click **Add**.
4. Find **Battery Cells Card (Bitmask Fork)** in HACS and click **Download**.
5. Hard-refresh your browser (**Ctrl + F5**).

---

## ⚙️ Card Configuration Example

```yaml
type: custom:battery-cells-card-bitmask
title: Battery Pack
use_3d: true
show_slices: true
slice_strength: strong
show_balance_flow: true
show_flow: true
flow_tip: tip3
flow_bar: bar2
flow_glow: wave
flow_speed_mode: auto
soc_entity: sensor.x_black_battery
watt_entity: sensor.samokat_x_black_power
balance_sensor: binary_sensor.samokat_x_black_balansir # must contain attribute cells: "0010101010"
cell_diff_sensor: sensor.samokat_x_black_napriazhenie_na_delta_iacheike
auto_detect_low_high: true
battery_type: nmc
cells:
  - name: 1
    entity: sensor.x_black_cell_voltage_0
  - name: 2
    entity: sensor.x_black_cell_voltage_1
  # ... add remaining cells in order from 1 to N
```

### Bitmask Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `type` | `string` | Must be `custom:battery-cells-card-bitmask` |
| `balance_sensor` | `entity_id` | Binary sensor / sensor for balancing state. When `on`, the card reads the `cells` attribute (e.g., `"0010101010"`) |
| `show_balance_flow` | `boolean` | Enables animated blue flow lines from all active bitmask cells to the lowest-voltage cell |
| `auto_detect_low_high` | `boolean` | Recommended `true` so the card automatically targets the lowest-voltage cell as the flow destination |

---

## 🛠️ How to Generate the `cells` Bitmask Attribute

The `cells` attribute must be a string of `0` and `1` characters ordered from **Cell N (left)** down to **Cell 1 (right)** (e.g., `"0010101010"` for a 10S pack means Cells **2, 4, 6, and 8** are balancing).

If your BMS integration does not expose this format natively, you can create a **Template Binary Sensor** in your Home Assistant `configuration.yaml`:

### Case 1: Your BMS provides an integer bitmask (e.g., `170` → `0010101010`)
```yaml
template:
  - binary_sensor:
      - name: "BMS Balancer Bitmask"
        unique_id: bms_balancer_bitmask
        state: "{{ states('sensor.bms_balance_bitmask_int') | int(0) > 0 }}"
        attributes:
          cells: >-
            {% set num_cells = 10 %}
            {% set val = states('sensor.bms_balance_bitmask_int') | int(0) %}
            {% set ns = namespace(bits='') %}
            {% for i in range(num_cells - 1, -1, -1) %}
              {% set ns.bits = ns.bits ~ ('1' if (val // (2 ** i)) % 2 == 1 else '0') %}
            {% endfor %}
            {{ ns.bits }}
```

### Case 2: Your BMS provides a comma-separated list of active cell numbers (e.g., `"2, 4, 6, 8"`)
```yaml
template:
  - binary_sensor:
      - name: "BMS Balancer Bitmask"
        unique_id: bms_balancer_bitmask
        state: "{{ states('sensor.bms_balancing_cells') not in ['unknown', 'unavailable', 'none', 'None', ''] }}"
        attributes:
          cells: >-
            {% set num_cells = 10 %}
            {% set active = states('sensor.bms_balancing_cells').split(',') | map('trim') | map('int', 0) | list %}
            {% set ns = namespace(bits='') %}
            {% for i in range(num_cells, 0, -1) %}
              {% set ns.bits = ns.bits ~ ('1' if i in active else '0') %}
            {% endfor %}
            {{ ns.bits }}
```

---

## 📖 Original Documentation

