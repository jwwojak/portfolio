---
title: "UV Window Panel Upgrade Guide"
description: "Anonymized excerpt from a field service safety panel and enclosure upgrade guide."
---

!!! info "Confidentiality and Scope"
    The following writing sample is an excerpt, anonymized and adapted from a field service manual. Proprietary product names, serial numbers, part numbers, PCB diagrams, and images have been removed to protect intellectual property.

## Purpose and audience

This guide describes how to upgrade early-production polycarbonate panels with upgraded UV-rated door and window panels, an updated rear panel board, and a light-trapped waste chute assembly required for safe operation of an attached filtration/UV module.

It is designed for certified field service technicians performing on-site safety upgrades. The information provided here helps technicians identify upgraded enclosure panels by their machining marks, verify door-switch actuation for external waste chutes, and prevent stress fractures during installation.

## Waste chute and door switch interlock

<figure markdown>
```text
+-------------------------------+       +-------------------------------+
|   EXTERNAL WASTE CHUTE        |       |   PLATFORM ENCLOSURE          |
|   (Upgraded Assembly)         |       |                               |
|                               |       |  +-------------------------+  |
|  +-------------------------+  |       |  | Lower Half-Panel        |  |
|  | Hinged Trapdoor         |  |       |  | (UV-Rated + Cutout)     |  |
|  | Blocks UV Leakage       |  |       |  +------------+------------+  |
|  +-------------------------+  |       |               |               |
|                               |       |               v               |
|  +-------------------------+  | Press |  +-------------------------+  |
|  | Door Switch Paddle      |==|=======|=>| Chassis Door Switch     |  |
|  | (Chute Extension)       |  |       |  | Depressed = Closed      |  |
|  +-------------------------+  |       |  +------------+------------+  |
+-------------------------------+       +---------------|---------------+
                                                        |
                                                        v (Safety Signal)
                                        +-------------------------------+
                                        |   UV / FILTRATION MODULE      |
                                        |   - Switch Closed -> Run OK   |
                                        |   - Switch Open   -> Inhibited|
                                        +-------------------------------+
```
  <figcaption>Electro-mechanical interlock loop.</figcaption>
</figure>

## Identifying upgraded components

The upgrade kit (`KIT-PART-NUM`) contains replacement top, front, and side panels along with a rear panel board (`BOARD-ID`) and replacement fasteners. The top panel is not required if the HEPA/UV module already attached.

Because upgraded UV-rated panels look nearly identical to legacy stock, verify the machined identification marks before installation:

| Component | Identification feature | Purpose |
| :--- | :--- | :--- |
| **Front door panels** | Small triangular notches next to the middle and top hinges on the left side | Distinguishes UV-rated panels from legacy door stock. |
| **Side and top panels** | Rounded indentation on the left edge near the top corner | Confirms upgraded stock; top panel is optional if the filtration/UV module stays mounted. |
| **Waste chute half-panel** | Arched cutout for the door switch plus the standard triangular hinge notch | Replaces the legacy half-panel to accommodate the chute's switch paddle. |

## Retrofit procedure

!!! danger "Electrical Hazard"
    Always turn off the power and disconnect the power cord before beginning work. If you temporarily restore power to check LED status lights on a circuit board or test cable connections, turn the power back off before removing, disconnecting, or attaching controller boards, cables, or cover panels.

!!! warning "Fastener Torque"
    When replacing window panels, hand-tighten screws only until they are reasonably secure. Excessive screw torque can crack the panels.

### Required tools

For this procedure, you will need a 2.5 mm hex screwdriver.

### Door panels

Follow these instructions to remove and replace the front door panels:

1. Using a `2.5 mm` hex screwdriver, remove the screws holding the top window panel to the platform. Save all fasteners, as you will reuse them to attach the upgraded panels.
2. Unscrew all the hinges from the front panels and set the panels aside. You may want to label and save them for future use.
3. Retrieve the upgraded front panels from the kit. If you are also configuring the platform with an external waste chute, use the front panels included with the upgraded waste chute instead.
4. Remove the protective film and attach the panels together with the center hinges. It is easier to connect the center hinges to the panels before hanging them on the platform.
5. Reattach the top hinges to the door panels.
6. Attach the top hinges and connected door panels to the platform. Test the door to make sure it opens and closes as expected.

### Side panels

Follow these instructions to remove and replace the side panels:

1. Using a `2.5 mm` hex screwdriver, remove the screws holding the side and top panels in place. Save all fasteners, as you will reuse them to attach the upgraded panels.
2. Remove the original panels. You may want to label and save them for future use.
3. Retrieve the upgraded side panels from the kit. Remove the protective film and attach them to the platform. Make sure the beveled (V-shaped) holes in the window panels are facing out (toward you) so the screws sit flush with the surface of the window.