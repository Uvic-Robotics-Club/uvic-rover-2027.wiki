
# Physical Setup and CIRC Layout
At competition, the laptop reaches the rover through CIRC's backhaul, a PoE injector and a Rocket M2 on the mast. For testing purposes, there would be no CIRC backhaul and only one cable directly from laptop to PoE injector.

<img width="598" height="436" alt="image" src="https://github.com/user-attachments/assets/b668bd4a-75a0-41ff-b671-e78a426ede1c" />

| **Segment** | **Who Provides It** | **Notes** |
| ------- | --------------- | ----- |
| Laptop to Port A | Us | Short Patch Cable in the tent |
| Port A to Port B | CIRC | CAT5e, 100BASE-TX, untagged, no PoE, no DHCP, MTU 1500. Behaves like unmanaged switch. |
| Port B to PoE Injector | Us | Short Patch Cable at the mast. |
| PoE Injector to Rocket M2 | Us | Runs up the mast (max 4m height). Weatherproof this! |
| Injector Power | Us | Plug into CIRC's NEMA 5-15 extension cable at antenna site. |

**Key points:**
- The PoE injector needs its own power cable to plug into CIRC's NEMA 5-15 extension cable.
- The CIRC backhaul is a black box. We don't know how it is configured, but we can plug into both ends and our traffic goes over it.
- Bring spare patch cables, including weatherproofed ones.

**Questions that are unanswered:**
- How are Port A and B physically presented (a jack on a box or a bare cable end)?
- Does CIRC supply any patch cables beyond the long backhaul cable?

