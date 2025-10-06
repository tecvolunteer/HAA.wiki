Welcome to my Home Automation Adventures. If you are like me, new and interested in Human-Machine Interaction (HMI) follow me on my journey as a novice in this topic struggling through this vast wealth of information and learn what works for me.


My goals are to integrate devices such as a heat pump, lights, and smart plugs in a family- and spouse-approved manner into a new-build house and have it controlled with an aesthetically pleasing dashboard.

***

# Hardware
* Raspberry Pi 3 (Testing)
  * 16GB SD-Card
* Virtual Machine in a 3 Node Proxmox Cluster (Production)

# Devices
* BBQKees Electronics Gateway E32 V2 (EMS)


# Software
* Home Assistent <https://www.home-assistant.io/>
  * The Home Assistant Community Store (HACS) <https://www.hacs.xyz/>
  * MQ Telemetry Transport (MQTT) with Mosquitto Broke <https://www.home-assistant.io/integrations/mqtt/>

# Devices
* Heat pump - Bosch Compress 5800i AW <https://www.bosch-homecomfort.com/de/de/ocs/wohngebaeude/compress-5800i-aw-19312694-p/>
  * Gateway -  BBQKees Electronics Gateway E32 V2 <https://bbqkees-electronics.nl/>
    * <a href="#How_to_integrate_the_BBQKees_Electronics_Gateway_E32_V2">How to integrate the BBQKees Electronics Gateway E32 V2</a>
* Other
  * Washing Machine - Miele W1 (SmartStart/SmartGrid-Funktion)
* Lights - TBD
* Smart plugs - TBD

# Knowledge Base 
* Bosch Smart Home Community <https://community.bosch-smarthome.com/t5/funktionen-und-nutzung/w%C3%A4rmepumpe-compress-6800i-aw/td-p/50081>
* Optimierung WP-Einstellungen Buderus WLW186i <https://www.haustechnikdialog.de/Forum/t/270919/Optimierung-WP-Einstellungen-Buderus-WLW186i>
* Bosch/Buderus Wärmepumpen <https://bosch-buderus-wp.github.io/>
* BBQKees Electronics Wiki <https://bbqkees-electronics.nl/wiki/>
* EMS-ESP Firmware <https://emsesp.org/>

# How to
<a name="How_to_integrate_the_BBQKees_Electronics_Gateway_E32_V2"></a>
-  ## How to integrate the BBQKees Electronics Gateway E32 V2
    - Start by removing the front cover by loosening the top screw, pushing in the two tabs, and lifting off the cover.
      - Remove the top screw<br><img src="https://github.com/user-attachments/assets/349da142-96a5-4eab-8628-f28fad752e6d" width="200">
      - Remove the front cover by pushing in the two tabs to release the front cover.<br><img src="https://github.com/user-attachments/assets/c88203db-6607-419f-9686-8ffcef2bfd68" width="200">
      - Locate the service port (headphone jack).<br><img src="https://github.com/user-attachments/assets/022bae9a-bd8c-4f51-a6db-18a6e58008b5" width="200">
      - Attach the EMS Gateway to the service port<br><img src="https://github.com/user-attachments/assets/9204bcda-3e8c-49c7-b828-162a94a48a25" width="200"><br>
<img src="https://github.com/user-attachments/assets/62001609-f951-4a7d-a199-b5a5e21bf547" width="200"><br>
<img src="https://github.com/user-attachments/assets/5f346086-6a42-4a05-85f5-7a970555a1c4" width="200"><br>


## How to setup the BBQKees Electronics Gateway E32 V2
  - How to setup the BBQKees Electronics Gateway E32 V2 <https://bbqkees-electronics.nl/wp-content/uploads/documents/manuals/Bedienungsanleitung-EMS-Gateways.pdf><br>
    - Example of the discovered devices<br><img width="200" alt="2025-08-19 16_24_36-EMS-ESP_devices" src="https://github.com/user-attachments/assets/f90c9b2d-1396-4c26-8100-467fc9f4321f" />

## How to intergrate the BBQKees Electronics Gateway E32 V2 into HMI (Home Assistent)
  - How to setup Home Assistent <https://bbqkees-electronics.nl/wiki/home-automations/home-assistant-configuration.html><br>
    - Example of the outside temperature reading<br>
<img width="200" alt="2025-08-19 16_19_18-Home-Assistent-Boiler-temp-outside_dashboard_marked" src="https://github.com/user-attachments/assets/ccf37f9e-d484-4ce8-87a6-64115ee115a2" /><br><img width="200" alt="2025-08-19 16_19_18-Home-Assistent-Boiler-temp-outside_grapf" src="https://github.com/user-attachments/assets/bd404e2d-b480-4bd9-a367-ff622876143a" />
