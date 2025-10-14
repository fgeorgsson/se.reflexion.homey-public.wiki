# Supported devices

## Sungrow

### Add device

The Homey App will scan a /24 IP-range from x.y.z.1 to x.y.z.254 automatically where x.y.z is the same as Homey is on.
If your inverter is not on such an IP-adress it can currently not be added by auto detection.

You can then add the device by entering the IP adress manually.

<img width="916" height="1459" alt="image" src="https://github.com/user-attachments/assets/20062ceb-5926-4981-82c2-7313ea532da3" />

I recommend making the IP-address static in your DHCP server/router.

### Repair device

Repair request will run the same auto detect sequency as Add device and will reconnect the correct device using the serial number.

### Multiple polling connections will fail

If you have some other Homey app or other device that is also polling your Sungrow inverter the modbus server in the inverter will eventually stop responding. Use only one polling app/device.

### Which ETH port to use?

I have not had any trouble with fast refresh rates towards the datalogger (WIFI/ETH Stick). Connect Reflexion to the IP of the datalogger (not the back ETH port which has another IP-address). If you use the back ETH port please know that this port has been known to stall or hang entirely after a couple of hours or days of use - you may not have this problem. The back ETH port responds significantly faster and can update all important sensors within 1-2 seconds. The datalogger requires 3-5 seconds.

### Export limit power max value
The max value that the export control can be set to is the sum of "PV installed" and "Rated Power of third-party inverters". Set these values properly and you will be able to set export control max value to the max power of your main fuse/fuses.

### Export Limit on/off
After multiple years Sungrow still require a physical full restart of the inverter for a change of export limit on/off to take effect. If you want to turn export limit on during negative spot prices this is not the switch you're looking for - instead set the Export Limit to 0 during negative rates. Set the Export Limit to the size of you main fuse/fuses during positive rates.

### Export Limit Power
This is the value that you want to modify for export control.

## Deye

Support will be added soon.

I recommend to use a Waveshare RS485 to ETH device.

## Sigenergy

Support will be added soon.

Modbus TCP.

## Solis

Support will be added soon.

Modbus TCP.

## Garo GLB

Support will be added soon.

Local HTTP.

# EMS with AI control

Development is ongoing.

## Goals

### Predictions
Good predictions are required to make good decisions on when to charge/discharge etc.

* Prediction of PV production
* Prediction of house load
* Prediction of spot price for tomorrow before the market has set the price

### Scheduling
Scheduling of supported modes, target SoC as well as time slot power to reach the optimial SoC at the end of the time slot. Reduce battery wear/tear as well as reduce peak power (effekttariff).
* Self-consumption
* Charge
* Discharge
* Standby
* Hold and collect (charge PV but do not discharge to house)

### Peak shaving
Peak shaving will be an important feature for all battery systems in Sweden by 2027-01-01 at the latest. This feature has to work in conjuction with spot price control.
* SoC reserve (calculate optimal level if possible)
* Power target (calculate optimal level if possible using historical data)
* Main fuse protection (import/export control per phase)

### Control of EV charging 
* High load that can be used for peak shaving purposes
* Charge solar surplus mode during summer days
* Charge at best rates using lowest power that makes sense to reduce battery wear/tear
* Keep-alive for Zoe, Hyundai Kona and others - trickle charge for 30 seconds every hour to keep the car alive and ready to charge until the lower rates arrive. These cars will not start charging if the EV charger has been inactive for a couple of hours.