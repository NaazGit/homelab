# Kenan's Homelab
Documentation of my Homelab YilmazVE1.

This is my continuously evolving personal project, something will break, I will slowly figure out it is broken and I'll fix it.

### Hardware
I realise here I dont actually have an image of the built server, I guess I'll add that soon (when I give it a clean). 
- Case/Enclosure: [Lian-li O11 Dynamic Mini](https://lian-li.com/product/o11-dynamic-mini/)
  - CPU: Intel Core i7-7700k
  - Motherboard: [MSI Z270 SLI PLUS](https://www.msi.com/Motherboard/Z270-SLI-PLUS/Specification) (From an old PC build)
  - Drives: 4x [8TB Seagate Ironwolf HDD](https://www.seagate.com/au/en/products/nas-drives/ironwolf-hard-drive/)
  - HBA: [LSI 9200-8i SAS](https://www.ebay.com.au/itm/143980513671) (Random one from eBay, flashed to IT mode)

### Software/Services
This homelab is running a bare metal instal of `Proxmox VE 8.4.16` with a TrueNAS Core being run via a VM.

Here is a list of the services/apps I currently run and which VMs/LXE Containers they run in.

| <div align="center">App/Service/Software</div> | <div align="center">Container/VM ID</div> | <div align="center">Description</div> |
| --- | --- | --- |
| qBittorrent | 101 | Torrenting client. |
| ProtonVPN | 101 | A P2P VPN client that is connected to my instance of qBittorrent. |
| [Immich](https://github.com/immich-app/immich) | 102 | High performance self-hosted photo and video management solution. |
| Tailscale | 102 |  A VPN app. Used since my Immich instance is not public facing. | 
| [Tautulli](https://github.com/Tautulli/Tautulli) | 103 | A web application for monitoring, analytics and notifications for Plex Media Server. | 
| [AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) | 104 | A free and open source, network-wide ads & trackers blocking DNS server. |

To be cont...
