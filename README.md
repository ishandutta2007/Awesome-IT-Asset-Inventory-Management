# Awesome-IT-Asset-Inventory-Management

# Awesome-IT-Asset-Inventory-Management

# Top IT Asset & Inventory Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on IT Asset Management (ITAM), Hardware & Software License Tracking, CMDB Discovery, QR/Barcode Check-In/Out & Employee Equipment Lifecycle*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Asset & Inventory Management**. These systems track corporate hardware (laptops, mobile devices, monitors, servers, networking gear), software licenses, warranties, depreciation schedules, and employee check-in/out assignments—automating QR/barcode label printing, agent-based hardware discovery, MDM synchronization, and onboarding/offboarding equipment logistics.

**Examples** include Rippling Inventory Management, Oomnitza, Snipe-IT (Cloud), Asset Panda, Reftab, Jamf Pro, Firstbase, Hofy (acquired by Deel), Deel IT, and GroWrk (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted ITAM and hardware/license tracking (`Snipe-IT`, `GLPI`, `Ralph`, `CMDBuild`, `iTop`, `Lansweeper-style open agents like OCS Inventory and FusionInventory`), infrastructure & datacenter DCIM/IPAM (`NetBox`, `Nautobot`, `RackTables`, `Device42-style open tools`), and endpoint inventory telemetry (`Fleet`, `osquery`) — ideal for IT administrators, asset managers, DevOps teams, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Rippling Inventory Management](https://rippling.com)**  
  Workforce-connected IT asset and inventory platform automating laptop/device procurement, warehouse storage, MDM pre-configuration, and automated offboarding retrieval boxes.

- **[Oomnitza](https://oomnitza.com)**  
  Enterprise Technology Management (ETM) platform uniting hardware, SaaS license, and cloud asset tracking with automated workflow orchestration across HRIS, MDM, and ITSM tools.

- **[Snipe-IT Cloud](https://snipeitapp.com)**  
  Managed cloud hosting for the popular open-source Snipe-IT asset management platform with automated backups, SSO, custom fields, and QR barcode check-in/out.

- **[Asset Panda](https://assetpanda.com)**  
  Cloud-based asset tracking platform featuring iOS/Android mobile barcode scanning, customizable audit workflows, depreciation tracking, and maintenance alerts.

- **[Reftab](https://reftab.com)**  
  Cloud IT asset and software license management platform integrating directly with Jamf, Intune, Kandji, Okta, and Entra ID for automated hardware lifecycle tracking.

- **[Jamf Pro](https://jamf.com)**  
  Enterprise Apple ecosystem management platform providing automated hardware/software inventory collection, purchase tracking, and zero-touch deployment for macOS and iOS fleets.

- **[Firstbase](https://firstbase.com)**  
  Global remote IT equipment lifecycle platform managing physical hardware procurement, global warehousing, MDM enrollment, and employee offboarding retrieval.

- **[Deel IT (including Hofy)](https://deel.com)**  
  Global IT asset management and equipment provisioning service handling cross-border hardware delivery, device inventory, repairs, and local warehousing in 120+ countries.

- **[GroWrk](https://growrk.com)**  
  Global IT asset lifecycle management platform automating distributed employee onboarding kits, device storage, redeployment, and certified ITAD recycling.

- **[ServiceNow Hardware & Software Asset Management (HAM / SAM)](https://servicenow.com)**  
  Enterprise ITAM suite built on the ServiceNow CMDB automating hardware lifecycle workflows, software license optimization, and disposal compliance.

## Open-Source GitHub Projects

- **[Snipe-IT (`grokability/snipe-it`)](https://github.com)**  
  AGPL-3.0 industry-standard open-source IT Asset Management (ITAM) system built on Laravel tracking hardware assets, software licenses, accessories, consumables, QR labels, and employee check-in/out EULAs.

- **[GLPI (`glpi-project/glpi`)](https://github.com)**  
  GPL-2.0 comprehensive open-source ITAM, CMDB, and ITSM platform featuring native network/agent hardware & software discovery, financial depreciation, contracts, and helpdesk integration.

- **[Ralph (`allegro/ralph`)](https://github.com)**  
  Apache-2.0 full-featured asset management, DCIM, and CMDB system created at Allegro tracking both corporate back-office laptops/phones and datacenter server hardware.

- **[NetBox (`netbox-community/netbox`)](https://github.com)**  
  Apache-2.0 leading open-source Infrastructure Resource Modeling (IRM), DCIM, and IPAM source of truth for tracking racks, servers, switches, cables, and virtual machines.

- **[Nautobot (`nautobot/nautobot`)](https://github.com)**  
  Apache-2.0 extensible network source-of-truth and CMDB platform built on Django with GraphQL APIs, Git data-source sync, and automated inventory validation.

- **[OCS Inventory NG (`OCSInventory-NG/OCSInventory-Server`)](https://github.com)**  
  GPL-2.0 automated hardware and software inventory discovery solution deploying lightweight agents across Windows, Linux, macOS, and Android to collect serial numbers, specs, and installed apps.

- **[iTop - IT Operational Portal (`Combodo/iTop`)](https://github.com)**  
  AGPL-3.0 open-source ITIL-compliant CMDB and IT asset management platform modeling complex relationships across hardware, software, contacts, contracts, and service incidents.

- **[CMDBuild (`openmaint` / `CMDBuild`)](https://cmdbuild.org)**  
  AGPL-3.0 configurable open-source Configuration Management Database (CMDB) and asset lifecycle platform featuring custom asset classes, BPM workflows, and GIS/BIM floor-plan mapping.

- **[Fleet (`fleetdm/fleet`)](https://github.com)**  
  MIT-licensed open-source device management and osquery telemetry platform providing real-time hardware serials, installed software inventory, disk encryption status, and CVE tracking across fleets.

- **[osquery (`osquery/osquery`)](https://github.com)**  
  Apache-2.0 / GPL-2.0 SQL-powered endpoint instrumentation framework exposing hardware specs, USB/peripheral devices, installed packages, and certificates across macOS, Windows, and Linux.

- **[Homebox (`sysadminsmedia/homebox`)](https://github.com)**  
  AGPL-3.0 ultra-fast, lightweight Go and Vue inventory and asset organization system supporting QR code label generation, locations, warranties, and attachments.

- **[InvenTree (`inventree/InvenTree`)](https://github.com)**  
  MIT-licensed Python/Django open-source inventory and stock management system featuring barcode scanning, multi-location warehousing, supplier tracking, and mobile apps.

- **[RackTables (`RackTables/racktables`)](https://github.com)**  
  GPL-2.0 established datacenter and server room asset management system documenting hardware assets, rack space, IP allocations, and network port connections.

- **[Horilla HR Asset Module (`horilla/horilla-hr`)](https://github.com)**  
  LGPL-2.1 self-hosted Django HRMS including an integrated IT asset allocation module for assigning, tracking, and reclaiming laptops and equipment during employee onboarding/offboarding.

- **[ERPNext Asset Management (`frappe/erpnext`)](https://github.com)**  
  GPL-3.0 open-source ERP featuring fixed-asset lifecycle tracking, automated accounting depreciation schedules, maintenance logs, custodian assignments, and barcode scanning.

- **[Odoo Community Maintenance & Fleet (`odoo/odoo`)](https://github.com)**  
  LGPL-3.0 modular open-source business suite offering equipment/asset tracking, employee custodian assignments, preventive maintenance calendars, and inventory barcodes.

- **[Scanopy / RustScan & Network Discovery Agents (`topics/asset-management`)](https://github.com)**  
  Open-source SNMP, WMI, and SSH network discovery utilities automatically populating self-hosted CMDBs and IT asset inventories with live subnet hardware data.

### Additional Strong Open-Source Options

- **[Snipe-IT Agent / Jamf-to-SnipeIT / Intune-to-SnipeIT Sync Scripts](https://github.com)** for open-source Python connectors automatically syncing MDM hardware telemetry into Snipe-IT.
- **[GLPI Agent (`glpi-project/glpi-agent`)](https://github.com)** for cross-platform Perl/C++ hardware, software, network SNMP, and virtualization discovery feeding directly into GLPI CMDB.
- **[Part-DB (`Part-DB/Part-DB-server`)](https://github.com)** for AGPL-3.0 electronic component, spare parts, and IT hardware accessory inventory management with barcode labels.
- **[Kea / NetBox DHCP & DNS Sync](https://github.com)** for automating IPAM and active network device inventory reconciliation across corporate offices and datacenters.
- **[n8n (`n8n-io/n8n`)](https://github.com)** for automating employee onboarding/offboarding hardware tickets between HRIS (Frappe HR / BambooHR), Snipe-IT, and Slack.
