# What is CoRA?
Commingled human remains are often encountered in archaeological and forensic contexts. A bone by bone inventory is an important step in segregating commingled remains into individuals and determining the minimum number of individuals present. In order to achieve individual identification a controlled and consistent specimen-level inventory procedure must be followed. The **Commingled Remains Analytics (CoRA)** web application, database and APIs are a `community resource` for inventorying assemblages of commingled human remains, while `providing a framework of analytic methods, visualization techniques and tools` to assist in the segregation and identification process.

![CoRA Ecosystem Architecture](assets/images/architecture/Cora-Ecosystem-Modules-Diagram.png)

## CoRA Ecosystem
The CoRA Ecosystem is built on a flexible, extensible and modular architecture, allowing for new modules to be added. It provides for easy integration with the flexibility to add new applications based on the cora data and integration frameworks. Users will be able to easily access their data via the data integration API allowing for integrations with other external systems as well as use for advanced analytics modules based upon new research, tools and technologies.

!!! tip

    Listen to the author Dr. Sachin Pawaskar talk about CoRA and its features [Radio Podcast: Community Conversations - Sachin Pawaskar (CORA) 11-13-26](https://rtbs2.podbean.com/e/community-conversations-sachin-pawaskar-cora-11-13-26/) with host **Stephanie Patzer** which aired on 13th November 2026 on [Radio Talking Book Service](https://rtbs.org/) as part of the Veterans Day series. The [podcast](https://rtbs.org/ways-to-listen/podcasts.html) is about 30 minutes long and is a great way to learn about CoRA and its features.

## Getting Started
The CoRA Ecosystem is designed to be easy to use and intuitive. The [getting started](./getting-started/index.md) page answers the “**why, where, and how**” questions that most users have when learning to use the CoRA platform. You’ll find lots of step-by-step instructions, screenshots, and examples. You’ll get an overview of the modules & resources that are available to you as you work on your Forensic Anthropology projects in CoRA. Finally, you’ll learn the concepts of the CoRA platform with it powerful configuration features, and establish best practices for project standards and requirements.

!!! tip

    CoRA can be used for inventorying assemblages of **single** or **commingled** human remains


## Security
The CoRA Ecosystem is built with security in mind. The CoRA application and information systems meets the minimum requirements as outlined in the [DoDI 8582.01]( https://fas.org/irp/doddir/dod/i8582_01.pdf) and [NIST SP 800-171-r2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf) the authoritative source of the CUI security requirements. The security requirements in SP 800-171 Revision 2 are available in multiple data formats and are available to download at [NIST SP 800-171](https://csrc.nist.gov/publications/detail/sp/800-171/rev-2/final). 

In the near future, we plan to be in compliance with the Cybersecurity Maturity Model Certification (CMMC) which is a unifying standard for the implementation of cybersecurity across the Defense Industrial Base (DIB). The [CMMC framework](https://dodcio.defense.gov/CMMC/) includes a comprehensive and scalable certification element to verify the implementation of processes and practices associated with the achievement of a cybersecurity maturity level. The [CMMC 2.0 Model](https://dodcio.defense.gov/Portals/0/Documents/CMMC/ModelOverview_V2.0_FINAL2_20211202_508.pdf) is designed to provide increased assurance to the Department that a DIB company can adequately protect sensitive unclassified information, accounting for information flow down to subcontractors in a multi-tier supply chain.

!!! question "How do I report a security vulnerability?"

    If you discover a security vulnerability within CoRA, please create an issue on [GitHub](https://github.com/spawaskar-cora/cora-docs/issues) or please send an e-mail to Sachin Pawaskar at <sachinpawaskar@msn.com> or <spawaskar@unomaha.edu>. All security vulnerabilities will be promptly addressed.

## Contribution Guidelines

If you are submitting documentation for the **current stable release**, submit it to the corresponding branch. For example, documentation for CoRA 1.0 would be submitted to the `1.0` branch, documentation for CoRA 2.0 would be submitted to the `2.0` branch and so on. Documentation intended for the next release of CoRA should be submitted to the `master` branch.

## How to Cite CoRA?

!!! question "How do I Cite CoRA?"

    (Pawaskar et al., 2021)

    ```php
    (Pawaskar et al., 2021) as
        
    Sachin Pawaskar, E. Streetman, C. LeGarde, N. Jensen, S. Raut, F. Damann, V. Rahangdale, J. Smith, W. Wetzel, C. Venkatesan, L. Biehler-Gomez, K. East, T. V. Deest, J. Lynch, b. New, & Sihley Pawaskar. (2021). spawaskar-cora/cora-docs: Open Community Release (v2.1.0). Zenodo. https://doi.org/10.5281/zenodo.5694496
    ```