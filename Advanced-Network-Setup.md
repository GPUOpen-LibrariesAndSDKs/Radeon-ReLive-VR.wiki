# Advanced Network Setup
### Configuring the network with multiple routers
In some cases your network may include several routers. It is important to ensure that the PC running SteamVR and the headset get their IP addresses on the same subnet. The headset will not be able to find the PC when this condition is not met.
The simplest way to configure multiple routers is as follows:
* Configure each router to have a unique IP address on the same subnet outside the DHCP-assigned range. For example, you can configure your main router (the one connected to the Internet) to have the address 192.168.0.1/255.255.255.0 and the second router to have the address 192.168.0.2/255.255.255.0, the third router to to have the address 192.168.0.3/255.255.255.0 and so on.
* Disable DHCP server in all routers except the main one, or configure them for non-overlapping ranges of the same subnet, excluding the addresses of the routers themselves. For example, the DHCP server of the main router would assign IP addresses in the range of 192.168.0.10-192.168.0.29/255.255.255.0, while the second router would assign IP addresses in the range of 192.168.0.30-192.168.0.49/255.255.255.0 and so on.
* Connect all routers together using LAN (not WAN/Internet) ports. If your secondary routers support bridge mode, you could utilize it instead and essentially turn their WAN ports into extra LAN ports.
* Connect the PC to any LAN port of any router.
* Connect the headset to the SSID providing the strongest signal with the least interference (this would usually be the router closest to your play area)

If you have to chain-connect your routers (WAN port of the secondary router to the LAN port of the primary router with the secondary router configured for NAT) for any reason, ensure that the PC and headset are connected to the same router.

**Do not use range extenders for wireless VR**.

### Using ReLive VR without a router
Windows 10 can turn your WiFi card into a wireless hotspot. [This page](https://www.wikihow.com/Create-a-Hotspot-in-Windows-10) explains how to enable it on your PC. Make sure that your hotspot operates at 5GHz to be used with ReLive VR. Once enabled, you can connect your headset to the hotspot's SSID just like you would connect it to a router.
While Windows supports this mode and it works well in many cases, your mileage will vary, depending on the WiFi card in your PC, network drivers, version of Windows and other factors. We do not recommend using a hotspot instead of a dedicated router at this point. 

### Pairing a headset with the specific PC
When you have multiple PCs running ReLive VR on the same IP subnet, the headset would randomly connect to any PC that responds to its connection request. In this case you might want to pair each headset with a specific PC, so that they connect in a deterministic fashion. This is typically the case in an office or gaming cafe environment. Starting with the Adrenalin 2020 Edition of the graphics driver, you can pair a headset to each PC. Once pairing is performed, the PC would accept connection requests from the paired headsets only. Any number of headsets can be paired with any number of PCs.

To pair a headset, follow these steps:
1. Start SteamVR on **one PC only**.
2. Open Radeon Settings, click on the *Settings* icon and navigate to the *Devices* tab.
3. Switch the *Accept All Connections* switch to *Disabled*. The *Link a Device* button will appear above.
4. Click on the *Link a Device* button
5. Put on a headset and start the ReLive VR app on it if it's not running already. Let it connect to the PC.
6. To pair multiple headsets with the same PC, repeat steps 4 and 5 above. Note that a single PC can only stream to one headset at a time.

Repeat steps 1-6 for every PC connected to the same IP subnet.

Alternatively you can pair headsets using the _Headset_ page of the [Web browser-based UI](https://github.com/GPUOpen-LibrariesAndSDKs/Radeon-ReLive-VR/wiki/Advanced-Configuration-Using-a-Web-Browser).

### Using ReLive VR across different IP subnets
The automatic discovery/connection mechanism uses UDP broadcasts that typically cannot cross the IP subnet boundaries. If you cannot place both the PC running ReLive VR and the headset on the same subnet, you can still configure the headset to connect to a specific PC by editing a configuration file on the headset:
1. Configure the PC for a static IP address. You can achieve this by either configuring the PC not to use DHCP (make sure that the IP address you choose is outside of the address range assigned by the DHCP server), or, if your router supports this feature, by binding an IP address to the MAC address of your PC (refer to your router user manual for details)
2. Connect the headset to the PC with a USB cable and enable file access on the headset when prompted. 
3. Create a **plain ASCII** text file named _app.settings_ on your PC using your favorite text editor. Place the following code in this file: `{"Connection":{"EnableDiscovery":false, "Server":"UDP://<IP address of your PC>:1235"}}`. Replace the `<IP address of your PC>` part with the IP address assigned to your PC in step 1 above. If you are streaming over TCP instead of UDP, replace `UDP` with `TCP` as well.
4. Open Windows Explorer on your PC and locate your headset. Depending on which headset you are using, navigate to the following directory in the Internal Storage of your headset and copy the _app.settings_ file there:
- For all Oculus devices: `Android\data\com.amd.wirelesshmd\files`
- For HTC Vive Focus/Focus Plus devices: `Android\data\com.amd.wirelessvive\files`
- For all Daydream devices including Lenovo Mirage Solo: `Android\data\com.amd.wirelessgvr\files`
5. Start the ReLive VR app on the headset. It will connect to the specified server without performing discovery. Should you wish to switch back to the automatic discovery mode, simply change the `EnableDiscovery` parameter to `true`. The URL specified in the `Server` parameter will be ignored.
