# Operational Technology (OT) Simulator Infrastructure Cyber Range

**Singapore Polytechnic · Final Year Project · 2024–2025 · Six-member team**

A controlled industrial cybersecurity training environment combining a Purdue-model IT/OT network, real industrial hardware, structured red/blue team exercises and AI-assisted scenario generation.

[Watch project demonstration](https://github.com/user-attachments/assets/4636bd97-dbef-4a67-b6f5-6348ef7e2cbf)

## Problem

Students need a realistic, repeatable environment in which to learn how industrial cyber incidents affect physical processes and how defenders can identify and respond to them. Manually developing new training scenarios is time-consuming.

## Constraints

The 17-week project combined physical and virtual infrastructure, required separation of Information Technology (IT) and Operational Technology (OT), and depended on coordination between the network, attack development and AI development workstreams. I had to learn industrial networking and the Purdue model independently because these topics were not covered in my prior coursework.

## My role

I worked in the attack development subgroup. My primary contributions were the Industrial Control Systems (ICS) cyber range network and educational playbooks:

- Set up desktops, switches and physical industrial equipment; configured and troubleshot Programmable Logic Controller (PLC) and Virtual Local Area Network (VLAN) connectivity.
- Contributed to eight-VLAN network segmentation based on the Purdue model.
- Researched, tested and refined training scenarios for reproducibility and prepared supporting playbooks.
- Coordinated with the blue team and supervisor to integrate the infrastructure and learning exercises.

## System overview

The virtual network represents industrial and enterprise zones. The physical model represents a power generation system supplying a miniature city, making the consequences of process disruption visible.

![Physical power generation and city model](assets/physical-model.png)

*Source: team final presentation, slide 7.*

The team also developed CyberRanger AI, an application using Retrieval-Augmented Generation (RAG) to produce context-aware training scenarios, with human review and controlled adversary emulation. This was a team feature, not my individual AI implementation.

## What we tested

- Network connectivity and VLAN configuration across physical and virtual components.
- Repeatability of training exercises and integration with defender-facing materials.
- Team evaluation of context-free versus context-aware AI-generated scenarios.

## What failed

The project report records VLAN tagging limitations in the VMware/Windows setup during weeks 5–6. The team also found that context-free AI outputs were generic, irrelevant or unusable in the training environment.

## What changed

The network team acquired eight additional network interface cards to address the VLAN tagging limitation, refined the physical connections and finalized connectivity checks. I contributed to physical setup and troubleshooting. Separately, the AI subgroup introduced RAG to ground generated scenarios in the training environment.

## Outcome

- Eight-VLAN Purdue-model network, combining virtual infrastructure and physical industrial components.
- Stable device connectivity reported by weeks 7–8.
- Structured training playbooks and an AI-assisted scenario generation application.
- Six-person team delivering the project over 17 weeks.

![Project outcome and three solution areas](assets/project-outcome.png)

*Source: team final presentation, slide 31.*

## Technologies

Industrial networking, PLCs, VLANs, network segmentation, VMware, Windows, Linux, Purdue model, security testing and technical documentation. Team AI stack included Python, Flask, LangChain and RAG.

## Evidence and confidentiality

Based on the team final report (printed pages 12, 15, 45, 99 and 250) and final presentation (slides 5–7, 13, 16–20 and 31). Only high-level descriptions and selected slides are included. No internal addressing, credentials, detailed attack procedures or full restricted report are distributed. All project results are team results unless explicitly identified as my contributions.

[Back to portfolio](https://github.com/y0y0zo7)
