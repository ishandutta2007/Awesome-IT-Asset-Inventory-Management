![Awesome IT Asset Inventory Management Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🖥️ Awesome-IT-Asset-Inventory-Management

## 🚀 Top IT Asset & Inventory Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on IT Asset Management (ITAM), Hardware & Software License Tracking, CMDB Discovery, QR/Barcode Check-In/Out & Employee Equipment Lifecycle*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Asset & Inventory Management**. These systems track corporate hardware (laptops, mobile devices, monitors, servers, networking gear), software licenses, warranties, depreciation schedules, and employee check-in/out assignments—automating QR/barcode label printing, agent-based hardware discovery, MDM synchronization, and onboarding/offboarding equipment logistics.



**Examples** include Rippling Inventory Management, Oomnitza, Snipe-IT (Cloud), Asset Panda, Reftab, Jamf Pro, Firstbase, Hofy (acquired by Deel), Deel IT, and GroWrk (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted ITAM and hardware/license tracking (`Snipe-IT`, `GLPI`, `Ralph`, `CMDBuild`, `iTop`, `Lansweeper-style open agents like OCS Inventory and FusionInventory`), infrastructure & datacenter DCIM/IPAM (`NetBox`, `Nautobot`, `RackTables`, `Device42-style open tools`), and endpoint inventory telemetry (`Fleet`, `osquery`) — ideal for IT administrators, asset managers, DevOps teams, and open-source builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)

## 📊 Sector Overview & Market Dynamics

The global **IT Asset Management (ITAM)** market is estimated at **$2.1B–$5.0B+** in 2025–2026 (depending on whether hardware, software, or integrated services are included), growing at roughly **6%+ CAGR** driven by distributed workforces, cloud/SaaS sprawl, and compliance mandates. Structurally, the sector exhibits **medium concentration**: the enterprise tier is **concentrated** around major suites (like ServiceNow and Flexera), while the mid-market and SMB landscape remains **highly fragmented** with specialized hardware lifecycle, MDM, and open-source point solutions.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Deel IT (including Hofy)](https://deel.com)** | Global IT asset management and equipment provisioning service handling cross-border hardware delivery, device inventory, repairs, and local warehousing in 120+ countries. | $0/mo subscription for Essentials (pay for hardware/rentals); $49/user/mo for paid MDM/device management tiers | Free Essentials plan ($0/mo platform fee, pay-as-you-go for hardware); no traditional software free trial | $17.3B valuation (~$1.4B–$1.5B ARR) |
| **[Rippling Inventory Management](https://rippling.com)** | Workforce-connected IT asset and inventory platform automating laptop/device procurement, warehouse storage, MDM pre-configuration, and automated offboarding retrieval boxes. | $8/user/mo + ~$40/mo base platform fee (IT/Inventory module billed as add-on) | No standard free trial (demo only); 6 months free for eligible venture-backed startups | $16.8B valuation ($1B+ ARR) |
| **[Jamf Pro](https://jamf.com)** | Enterprise Apple ecosystem management platform providing automated hardware/software inventory collection, purchase tracking, and zero-touch deployment for macOS and iOS fleets. | $3.67/device/mo (mobile) or $7.89/device/mo (macOS), 25-device min; Jamf Now starts at $4/device/mo | 14-day free trial (via sales request) for Jamf Pro; Jamf Now free forever for up to 3 devices | $2.2B valuation (acquired by Francisco Partners; ~$728M ARR) |
| **[Oomnitza](https://oomnitza.com)** | Enterprise Technology Management (ETM) platform uniting hardware, SaaS license, and cloud asset tracking with automated workflow orchestration across HRIS, MDM, and ITSM tools. | ~$50,000/year (enterprise contracts typically $50k–$200k+/year) | No self-serve free trial or free tier; scoped Proof-of-Concept (PoC) / live demo via sales | $100M+ valuation (~$25M–$27M est. ARR) |
| **[Firstbase](https://firstbase.com)** | Global remote IT equipment lifecycle platform managing physical hardware procurement, global warehousing, MDM enrollment, and employee offboarding retrieval. | Per-employee monthly platform fee + hardware/logistics costs (Firstbase Start is $399 one-time) | No free trial or free tier; custom pilot/demo via sales | ~$20M est. annual revenue (acquired by AppDirect) |
| **[Asset Panda](https://assetpanda.com)** | Cloud-based asset tracking platform featuring iOS/Android mobile barcode scanning, customizable audit workflows, depreciation tracking, and maintenance alerts. | $3,000/year (Starter); AWS Marketplace packages start at $4,200/year (5 full users, unlimited assets) | 7-day free trial (requires demo/quote request, no credit card); no free-forever tier | ~$11M–$14M est. ARR |
| **[GroWrk](https://growrk.com)** | Global IT asset lifecycle management platform automating distributed employee onboarding kits, device storage, redeployment, and certified ITAD recycling. | $0/mo platform fee (A La Carte pay-as-you-go; storage $7–$20/device/mo); Flex plan starts at $449/mo + $7–$10/workstation/mo | Free A La Carte platform access ($0/mo SaaS fee, pay per service); no traditional free trial | ~$11.7M est. annual revenue |
| **[Snipe-IT Cloud](https://snipeitapp.com)** | Managed cloud hosting for the popular open-source Snipe-IT asset management platform with automated backups, SSO, custom fields, and QR barcode check-in/out. | $39.99/mo ($399.99/yr) for Basic Cloud Hosting (unlimited users & assets) | No cloud free trial; self-hosted open-source version is $0 free forever (unlimited users & assets) | ~$2.3M est. ARR (bootstrapped) |
| **[Reftab](https://reftab.com)** | Cloud IT asset and software license management platform integrating directly with Jamf, Intune, Kandji, Okta, and Entra ID for automated hardware lifecycle tracking. | $31.25/mo billed annually (Starter, up to 250 assets, unlimited users) | Free forever tier up to 50 assets (no credit card); 14-day free trial on paid plans | ~$770K–$775K est. ARR (bootstrapped) |



- **[ServiceNow Hardware & Software Asset Management (HAM / SAM)](https://servicenow.com)**  

  Enterprise ITAM suite built on the ServiceNow CMDB automating hardware lifecycle workflows, software license optimization, and disposal compliance.



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code workflow automation platform for automating employee onboarding/offboarding hardware tickets between HRIS, Snipe-IT, MDM, and Slack.

- **[Odoo Community Maintenance & Fleet (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  LGPL-3.0 modular open-source business suite offering equipment/asset tracking, employee custodian assignments, preventive maintenance calendars, and inventory barcodes.

- **[ERPNext Asset Management (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  GPL-3.0 open-source ERP featuring fixed-asset lifecycle tracking, automated accounting depreciation schedules, maintenance logs, custodian assignments, and barcode scanning.

- **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Apache-2.0 / GPL-2.0 SQL-powered endpoint instrumentation framework exposing hardware specs, USB/peripheral devices, installed packages, and certificates across macOS, Windows, and Linux.

- **[NetBox (`netbox-community/netbox`)](https://github.com/netbox-community/netbox)** [![GitHub_Stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers)  
  Apache-2.0 leading open-source Infrastructure Resource Modeling (IRM), DCIM, and IPAM source of truth for tracking racks, servers, switches, cables, and virtual machines.

- **[Snipe-IT (`grokability/snipe-it`)](https://github.com/grokability/snipe-it)** [![GitHub_Stars](https://img.shields.io/github/stars/grokability/snipe-it?style=social&color=white)](https://github.com/grokability/snipe-it/stargazers)  
  AGPL-3.0 industry-standard open-source IT Asset Management (ITAM) system built on Laravel tracking hardware assets, software licenses, accessories, consumables, QR labels, and employee check-in/out EULAs.

- **[InvenTree (`inventree/InvenTree`)](https://github.com/inventree/InvenTree)** [![GitHub_Stars](https://img.shields.io/github/stars/inventree/InvenTree?style=social&color=white)](https://github.com/inventree/InvenTree/stargazers)  
  MIT-licensed Python/Django open-source inventory and stock management system featuring barcode scanning, multi-location warehousing, supplier tracking, and mobile apps.

- **[Homebox (`sysadminsmedia/homebox`)](https://github.com/sysadminsmedia/homebox)** [![GitHub_Stars](https://img.shields.io/github/stars/sysadminsmedia/homebox?style=social&color=white)](https://github.com/sysadminsmedia/homebox/stargazers)  
  AGPL-3.0 ultra-fast, lightweight Go and Vue inventory and asset organization system supporting QR code label generation, locations, warranties, and attachments.

- **[Fleet (`fleetdm/fleet`)](https://github.com/fleetdm/fleet)** [![GitHub_Stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  MIT-licensed open-source device management and osquery telemetry platform providing real-time hardware serials, installed software inventory, disk encryption status, and CVE tracking across fleets.

- **[GLPI (`glpi-project/glpi`)](https://github.com/glpi-project/glpi)** [![GitHub_Stars](https://img.shields.io/github/stars/glpi-project/glpi?style=social&color=white)](https://github.com/glpi-project/glpi/stargazers)  
  GPL-2.0 comprehensive open-source ITAM, CMDB, and ITSM platform featuring native network/agent hardware & software discovery, financial depreciation, contracts, and helpdesk integration.

- **[Shelf (`Shelf-nu/shelf.nu`)](https://github.com/Shelf-nu/shelf.nu)** [![GitHub_Stars](https://img.shields.io/github/stars/Shelf-nu/shelf.nu?style=social&color=white)](https://github.com/Shelf-nu/shelf.nu/stargazers)  
  AGPL-3.0 modern open-source asset tracking and QR-code inventory infrastructure built with Remix, Supabase, and PostgreSQL for teams managing physical equipment.

- **[Ralph (`allegro/ralph`)](https://github.com/allegro/ralph)** [![GitHub_Stars](https://img.shields.io/github/stars/allegro/ralph?style=social&color=white)](https://github.com/allegro/ralph/stargazers)  
  Apache-2.0 full-featured asset management, DCIM, and CMDB system created at Allegro tracking both corporate back-office laptops/phones and datacenter server hardware.

- **[Part-DB (`Part-DB/Part-DB-server`)](https://github.com/Part-DB/Part-DB-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Part-DB/Part-DB-server?style=social&color=white)](https://github.com/Part-DB/Part-DB-server/stargazers)  
  AGPL-3.0 electronic component, spare parts, and IT hardware accessory inventory management with barcode labels.

- **[Nautobot (`nautobot/nautobot`)](https://github.com/nautobot/nautobot)** [![GitHub_Stars](https://img.shields.io/github/stars/nautobot/nautobot?style=social&color=white)](https://github.com/nautobot/nautobot/stargazers)  
  Apache-2.0 extensible network source-of-truth and CMDB platform built on Django with GraphQL APIs, Git data-source sync, and automated inventory validation.

- **[Horilla HR Asset Module (`horilla-opensource/horilla`)](https://github.com/horilla-opensource/horilla)** [![GitHub_Stars](https://img.shields.io/github/stars/horilla-opensource/horilla?style=social&color=white)](https://github.com/horilla-opensource/horilla/stargazers)  
  LGPL-2.1 self-hosted Django HRMS including an integrated IT asset allocation module for assigning, tracking, and reclaiming laptops and equipment during employee onboarding/offboarding.

- **[iTop - IT Operational Portal (`Combodo/iTop`)](https://github.com/Combodo/iTop)** [![GitHub_Stars](https://img.shields.io/github/stars/Combodo/iTop?style=social&color=white)](https://github.com/Combodo/iTop/stargazers)  
  AGPL-3.0 open-source ITIL-compliant CMDB and IT asset management platform modeling complex relationships across hardware, software, contacts, contracts, and service incidents.

- **[RackTables (`RackTables/racktables`)](https://github.com/RackTables/racktables)** [![GitHub_Stars](https://img.shields.io/github/stars/RackTables/racktables?style=social&color=white)](https://github.com/RackTables/racktables/stargazers)  
  GPL-2.0 established datacenter and server room asset management system documenting hardware assets, rack space, IP allocations, and network port connections.

- **[GLPI Agent (`glpi-project/glpi-agent`)](https://github.com/glpi-project/glpi-agent)** [![GitHub_Stars](https://img.shields.io/github/stars/glpi-project/glpi-agent?style=social&color=white)](https://github.com/glpi-project/glpi-agent/stargazers)  
  GPL-2.0 cross-platform Perl/C++ hardware, software, network SNMP, and virtualization discovery agent feeding directly into GLPI CMDB.

- **[OCS Inventory NG (`OCSInventory-NG/OCSInventory-Server`)](https://github.com/OCSInventory-NG/OCSInventory-Server)** [![GitHub_Stars](https://img.shields.io/github/stars/OCSInventory-NG/OCSInventory-Server?style=social&color=white)](https://github.com/OCSInventory-NG/OCSInventory-Server/stargazers)  
  GPL-2.0 automated hardware and software inventory discovery solution deploying lightweight agents across Windows, Linux, macOS, and Android to collect serial numbers, specs, and installed apps.

- **[FusionInventory Agent (`fusioninventory/fusioninventory-agent`)](https://github.com/fusioninventory/fusioninventory-agent)** [![GitHub_Stars](https://img.shields.io/github/stars/fusioninventory/fusioninventory-agent?style=social&color=white)](https://github.com/fusioninventory/fusioninventory-agent/stargazers)  
  GPL-2.0 open-source hardware/software inventory and network discovery agent for GLPI and compatible CMDBs.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IT-Asset-Inventory-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IT-Asset-Inventory-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-IT-Asset-Inventory-Management**! If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team or community
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-IT-Asset-Inventory-Management&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-IT-Asset-Inventory-Management_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-IT-Asset-Inventory-Management_growth.svg">
  </picture>
</a>
