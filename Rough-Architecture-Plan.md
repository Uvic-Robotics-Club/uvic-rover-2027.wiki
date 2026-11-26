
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

# Radio Link
The two Rocket M2s form one wireless bridge on 2.4 GHz: an **access point** on the mast and a **station** on the rover. The rover is expected to be a few kms from the operator tent, out of sight.

### Roles and Bridging
|  | Base Rocket M2 | Rover Rocket M2 |
| - | -------------- | --------------- |
| Location | Antenna Mast | Rover |
| Wireless Mode | Access Point | Station |
| Network Mode | Bridge | Bridge |
| Job | Picks the channel, accepts the rover | Scans for the AP (access point) and follows its channel |

- A plain Wi-Fi client can only pass traffic for its own MAC address. The Jetson has its own MAC address so enable WDS (transparent bridge mode) on both radios, or the Jetson's frames may be dropped.
- If the link comes up but the laptop can't ping the Jetson, check WDS first.

### Channels
- Canada allows 2.5 GHz channels 1 to 11 only. At 20 MHz width, only 1, 6, and 11 don't overlap (in terms of channel frequency range).
- CIRC's reserved channels are all 5 GHz, so they don't apply to the Rocket M2. CIRC could still be noisy therefore we may need to coordinate with other teams to ensure our channel has little noise.
- Start at 20 MHz width. Use AirView on site to see which of 1, 6, 11 is quietest and negotiate with nearby teams.
- The AP sets the channel and the station follows it.

### ISED Power Limits
- Omnidirectional systems at 2.4 GHz may not exceed 4 W EIRP (36 dBm). Our omni antennas are 10 or 13 dBi, so the radio's output power has to be turned down.
- EIRP = transmit power + antenna gain - cable loss. With a 13 dBi antenna the radio output is at most about 23 dBm, and about 26 dBm with 10 dBi.
- The Rocket M2's maximum output is about 28 dBm.
- The cap applies to each radio separately, including the rover's.
- A weak rover antenna limits the link in both directions, so extra mast power will not fix it.

### Other Notes
- Build and test a normal 802.11n bridge first. Then test airMAX and TDMA scheduling on and off (ping, iperf3, video stream, with some interference on the channel). Keep the setting with lower, steadier latency. 
- Measure signal strength and throughput at the real distance once the rover is built, and check airOS's distance and ACK timeout settings.

 