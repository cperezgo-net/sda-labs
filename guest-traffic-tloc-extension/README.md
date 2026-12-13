# How to Route Guest Traffic Over a TLOC Extension | Cisco SD-WAN & SDA

[![How to Route Guest Traffic Over a TLOC Extension | Cisco SD-WAN & SDA](thumbnail.jpg)](https://www.youtube.com/watch?v=2nSVXqEUujw)

Routing SDA guest traffic out of the branch over a TLOC extension: the fabric-in-a-box border hands the guest VN to the cEdge with BGP (LISP routes redistributed into the guest VRF), and the SD-WAN service profile carries it in its own VPN, isolated from corporate traffic.

**In this lab:**

- SDA guest VN handoff at the fabric border
- BGP between fabric border and branch cEdge
- LISP-to-BGP redistribution for guest prefixes
- TLOC extension for guest transport
- SD-WAN service VPN and BGP LAN profile for the branch
- Guest/corporate traffic isolation verification

▶️ **Watch the full video:** https://www.youtube.com/watch?v=2nSVXqEUujw

**Preview (first 75 seconds):**



https://github.com/user-attachments/assets/10c4a61f-af98-4dac-8d6c-aa3695dfd3b9


