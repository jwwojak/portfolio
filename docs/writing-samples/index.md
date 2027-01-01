---
title: "Writing Samples: Robotics and Ad Tech Documentation"
description: "Online and offline writing samples for robotics and AdTech SaaS systems."
---

Writing samples and technical documentation for robotics and AdTech platforms.
<!---
- **Hardware:** Examples from robot instruction manuals.
- **Software:** Examples from API and G-Codes references for developers.
- **AdTech:** Examples from older documentation for ad serving systems.
--->

## :material-robot: Hardware documentation

Instruction manuals for the Opentrons Flex and OT-2 liquid handling robots. These manuals feature my work as a contributing writer and primary author.

<div class="grid cards" markdown>

-   ![Opentrons Flex](../images/flex-hero.png)
    [__Flex Instruction Manual :material-open-in-new:__](https://docs.opentrons.com/flex/)

    ---
    Featured sections:

    * [Installation and Relocation](https://docs.opentrons.com/flex/installation/)
    * [Maintenance and Service](https://docs.opentrons.com/flex/maintenance/)
    * [Command Line Operation Over SSH](https://docs.opentrons.com/flex/advanced-operation/command-line/)

-   ![OT-2 robot](../images/ot2-hero.png)
    [__OT-2 Instruction Manual :material-open-in-new:__](https://docs.opentrons.com/ot-2/)

    ---
    Featured sections:

    * [Calibration](https://docs.opentrons.com/ot-2/calibration/)
    * [System Description](https://docs.opentrons.com/ot-2/system-description/)
    * [Opentrons App](https://docs.opentrons.com/ot-2/opentrons-app/)

</div>

## :fontawesome-solid-file-code: Software documentation

The Vacuum Module API samples are a reference for scientists who want to write their own liquid-handling protocols. The G-code articles provide low-level machine instructions for developers integrating Opentrons hardware modules into third-party software and custom environments.

<div class="grid cards" markdown>

-   ![Vacuum module HERO cover](../images/vacuum-module-cover.png)
    __Vacuum Module API Documentation__

    ---
    Featured sections:

    [Vacuum Module API Methods :material-open-in-new:](https://docs.opentrons.com/python-api/modules/vacuum/)  
    [Vacuum Module API Docstrings :material-open-in-new:](https://docs.opentrons.com/python-api/reference/vacuum/#opentrons.protocol_api.VacuumModuleContext)

-   ![Thermocycler HERO cover](../images/thermocycler-hero-cover.png)
    __Thermocycler G-Codes Documentation__

    ---
    Featured sections:

    [Thermocycler G-code Concepts :material-open-in-new:](https://docs.opentrons.com/thermocycler/g-code-concepts/)  
    [Thermocycler G-code Commands :material-open-in-new:](https://docs.opentrons.com/thermocycler/g-codes/)

</div>

## :material-tools: Service manuals

Anonymized excerpts from internal field service manuals written for certified technicians. Proprietary names, part numbers, and PCB diagrams have been removed to protect intellectual property while preserving the safety logic, schematics, and procedures.

<div class="grid cards" markdown>

-   __Circuit Board Retrofit Guide__

    ---

    Excerpted from a field service guide for retrofitting legacy systems with a new physical safety interlock circuit. Includes an ASCII schematic, PCBA identification table, and installation instructions.

    [Read Excerpt :octicons-arrow-right-24:](fsg-1.md)

-   __UV Window Panel Upgrade Guide__

    ---

    Excerpted from a field service guide for upgrading to UV-blocking polycarbonate window panels. Includes an ASCII schematic, panel identification table, and installation instructions.

    [Read Excerpt :octicons-arrow-right-24:](fsg-2.md)

</div>

## :material-server-network: Ad tech documentation

These are AdTech writing samples that explain budget distribution, campaign performance, and device identity in an ad-serving system.

<div class="grid cards" markdown>

-   __Data Pipeline Flow__

    ---

    Explains how budget data moves through a distributed ad-serving stack.

    [Read Sample :octicons-arrow-right-24:](budget-updates.md)

-   __Resource Allocation__

    ---

    Explains how ad servers allocate budget based on campaign performance.

    [Read Sample :octicons-arrow-right-24:](budget-distribution.md)

-   __Fixing Delays With a Budget Update__

    ---

    Instructions on how to force a budget update to start ad delivery.

    [Read Sample :octicons-arrow-right-24:](budget-delay.md)

-    __Probabilistic Modeling__

    ---

    Explains how device graph confidence scores determine relationship strength between devices.

    [Read Sample :octicons-arrow-right-24:](confidence-scores.md)

</div>

## :material-auto-fix: AI workflows

Examples of AI-assisted workflows developed for technical illustration and documentation production.

<div class="grid cards" style="max-width: 50%;" markdown>

-   __CAD to Documentation Pipeline__

    ---

    Built an image workflow using Nano Banana to convert CAD files into 3D renders, grayscale images, and technical line drawings for product manuals.
    
    [See Example :octicons-arrow-right-24:](cad-to-illustration.md)

</div>