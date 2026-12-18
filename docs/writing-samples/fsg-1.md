---
title: "Circuit Board Retrofit Guide"
description: "Anonymized excerpt from a field service upgrade guide."
---

!!! info "Confidentiality and Scope"
    The following writing sample is an excerpt, anonymized and adapted from a field service manual. Proprietary product names, serial numbers, part numbers, PCB diagrams, and images have been removed to protect intellectual property.

## Purpose and audience

This guide describes how to retrofit legacy automated liquid-handling platforms with a physical hardware interlock circuit that prevents a UV/filtration unit from operating if a side access panel or peripheral module is unseated.

It is designed for certified field service technicians performing on-site hardware upgrades. The information provided here helps technicians visually identify nearly identical printed circuit board assemblies (PCBAs), route new harness wiring through an enclosed chassis, and modify a multi-layered access panel.

## Interlock circuit architecture

<figure markdown>
```text
+-------------------------------+       +-------------------------------+
|   SIDE ACCESS PANEL           |       |   PLATFORM ENCLOSURE          |
|   (Removable)                 |       |                               |
|                               |       |  +-------------------------+  |
|  +-------------------------+  |       |  | Chassis Contact Block   |  |
|  | Replacement PCBA        |  | Mates |  | (Routed via Wire        |  |
|  | [PART-NUM-NEW]          |==|=======|=>|  Channel)               |  |
|  | Exposed Spring Pins     |  |       |  +------------+------------+  |
|  +-------------------------+  |       |               |               |
+-------------------------------+       |               | 2-Pin Harness |
                                        |               v               |
                                        |  +-------------------------+  |
                                        |  | Main Interconnect Board |  |
                                        |  | [BOARD-ID-REV-NEW]      |  |
                                        |  |                         |  |
                                        |  | [JA] Window Loop Input  |  |
                                        |  | [JB] Factory Jumper     |  |
                                        |  +------------+------------+  |
                                        +---------------|---------------+
                                                        |                
                                                        v (AUX Line)     
                                        +-------------------------------+
                                        |   UV / FILTRATION MODULE      |
                                        |   - Loop Closed -> Run OK     |
                                        |   - Loop Open   -> Inhibited  |
                                        +-------------------------------+
```
  <figcaption>Electromechanical interlock loop.</figcaption>
</figure>

## Identifying Replacement PCBAs

The retrofit kit (`KIT-PART-NUM`) contains upgraded PCBAs that closely resemble factory-installed boards. Verify board markings and contact geometry before installation:

| Component | Original Part | Retrofit Part | Notes |
|----|----|----|----|
| **Main Interconnect Board** | `BOARD-ID-REV-OLD` | `BOARD-ID-REV-NEW` | Adds dual, 2-pin interlock headers (`JA`, `JB`) near board center. |
| **Panel Contact PCBA** | `PART-NUM-OLD` | `PART-NUM-NEW` | Gold contact pads (`J1`, `J2`) shifted from board edge to midline. |

!!! note "Factory Jumper Configuration"
    The replacement interconnect board ships with one interlock header shorted by a factory jumper. Leave the jumper installed and terminate the chassis contact block harness on the open header (`JA` or `JB`).

## Retrofitting the Side Access Panel

!!! danger "Electrical Hazard"
    Power down the platform and disconnect the main AC power cord and all peripheral auxiliary cables before removing chassis covers or handling circuit boards. Never connect or disconnect PCBAs while power is applied.

### Required Tools

* 2.5 mm hex driver
* 3 mm hex driver
* T8 Torx driver
* T10 Torx driver

### Procedure

1. Place the detached side access panel on a clean, flat work surface with the interior face pointing up.

2. Using a 2.5 mm hex driver, remove the 2 screws securing the small inner cover plate and remove the plate. Set this plate aside for disposal—do not reinstall it.

3. Using a T10 Torx driver, remove the 3 screws securing the primary cover panel and lift it off to expose the existing contact PCBA.

4. Disconnect the internal 2-pin wiring harness from header [J3] on the contact PCBA.

5. Using a T8 Torx driver, remove the 4 mounting screws securing the original PCBA (`PART-NUM-OLD`) and lift the board off the mounting bosses.

6. Seat the replacement PCBA (`PART-NUM-NEW`) onto the mounting bosses and secure it with the 4 T8 Torx screws

7. Reconnect the internal wiring harness to header [J3].

8. Reinstall the primary cover panel using the 3 T10 Torx screws, leaving the small inner cover plate off so the gold contact pads remain exposed to mate with the chassis contact block.