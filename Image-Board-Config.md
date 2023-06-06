# Image Board Config
This plug-in will configure Chimera FPGA for all channels, including configuring the reference clock frequency, POC, serdes script, CSI2, tap mode, GPIO routing etc. You can run this plugin once and then exit before you run the other plugins.

The plug-in exposes services for:
- Query plugin configuration
- Query chimera device
- Query serdes script files on RT target
- Configure serdes, including clock freq, POC, serdes script and CSI2
- Configure TAP channel, including enable/disable I2C tap, enable/disable video TAP, GPIO routing
- (Optional) Enable/disable reset chimera FPGA when launched
- Configure chimera slot
- Configure TAP for specific channel
- Reset serializer one shot.

This plugin requires the following hardware:
- PXIe-1095/1092 Chassis
- PXIe-8285 which is RDMA card
- Chimera card, currently support PXIe-1486/1487/1488

This plugin requires the following software:
- NI FlexRIO with Integrated IO 22.5.1
- NI-RDMA 23.0 latest version
- PXI Platform Services

## Launch Plugin Order
The Image Board Config plugin will configure the hardware, user can start the System Timing plugin firstly to sync all hardware cards, and then start this plugin. The recommanded launch order should be like this.

1. Start Image Board Config (Reset FPGA as needed).
2. Start System Timing (Not reset FPGA, only sync all hardware cards).
3. Start Other plugin

  
## Parameters

<img scope="external" src="https://user-images.githubusercontent.com/105094769/182781169-47ca8ecc-6cb8-4d73-ae63-a60393cf12e5.png">  
Every plug-in has the common parameters above. For this plug-in, you don't need make any configuration here.

<img scope="external" src="https://user-images.githubusercontent.com/50438064/204951504-bc1bab95-730a-4231-89ab-d57ef590d75b.png">

| Parameter     | Description                 | Example Value                              |
|---------------|-----------------------------|--------------------------------------------|
| 148X PXI Slot | Slot number of chimera card | Please find correct slot number in NI MAX. |


<img scope="external" src="https://user-images.githubusercontent.com/50438064/204951795-69a18b2a-317f-4563-b6d9-3caee9bbb3d9.png">

**SerDes Configuration** will configure the serdes settings, and it is for each of the 8 ports. For 4in4out board, the first 4 entries (0-3) are inputs SI0, SI1, SI2, SI3, while the last 4 entries (4-7) are outputs SO0, SO1, SO2, SO3. For 8out board, the 8 elements represent 8 output channels. If no SerDes script is entered then SerDes config will be skipped for that port. SO CSI2 config is ignored for input channels.

| Parameter                 | Description                                                                                                                                                                                 | Example Value |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| Reference Clock Freq (Hz) | Configure clock                                                                                                                                                                             | 25M           |
| PoC                       | Configure power over coax                                                                                                                                                                   | None          |
| SerDes Script             | Configure the serdes script. If you use 8out card, then you should leave SI Des Script empty.                                                                                               | Empty         |
| SO CSI2  Configuration    | Configure CSI-2 settings for Chimera card. <br>Data Rate: Configure CSI line rate<br>Number of Lanes: Configure CSI line number<br>SO Long Packet Period (ns): Period between long packets. | 0             |


<img scope="external" src="https://user-images.githubusercontent.com/50438064/204973580-b0c4169f-c2be-48ba-b1dc-26b0532cf197.png">

**Board Tap Config** is to configure the tap and GPIO routing settings for each 4in4out card. These settings are ignored for 8 output boards.

| Parameter        | Description                    | Example Value |
|------------------|--------------------------------|---------------|
| Enable I2C Tap   | Enable I2C tap functionality   | False         |
| Enable Video Tap | Enable video tap functionality | False         |
| GPIO Routes      | Rout GPIO for tap              |   <img scope="external" src="https://user-images.githubusercontent.com/50438064/204976743-1e59b62e-3fbf-4e71-8fea-debf268b32dd.png">     |


<img scope="external" src="https://user-images.githubusercontent.com/50438064/204973602-fb4963c3-c086-4db4-86c1-24652b654c50.png">

**Reset Board When Launched?** enables user to reset or not reset FPGA when launching the board config plugin. The reset is an optional selection for the case that FPGA is in error state and could not work correctly. User should not set this paramater to true in normal operation.


## gRPC Services

It can provide the services below:
1. Query plugin configuration.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212092574-fcb92903-24b2-4dea-a5b4-8004221e4fe3.png">

    <img scope="external" width="160" src="https://user-images.githubusercontent.com/50438064/212092612-060ca35d-c37b-4393-b9b1-7645215acad8.png">

2. Query chimera device.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212092711-4bd8a748-e893-4f2d-9ea9-941f646f2e3a.png">

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212092735-2d74cafa-2052-4075-8fb4-72c377a05a46.png">

3. Query serdes script files on RT target.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212092825-25e19d67-b7c6-48b5-8a5e-a75f7319cbd4.png">

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212092848-86ad72a6-d2b1-44d8-ba29-7fed6fe0aa17.png">

4. Configure serdes, including clock freq, POC, serdes script and CSI2. This custom gRPC command can only be sent when plugin is in **Ready** status.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212092959-054b3e6d-7ba5-4963-beda-5c680831976a.png">

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212092989-31dfdf87-33b6-4471-9fbc-1826e9db0d14.png">

5. Configure TAP channel, including enable/disable I2C tap, enable/disable video TAP, GPIO routing. This custom gRPC command can only be sent when plugin is in **Ready** status.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212093071-5166d4ec-960d-4626-b849-e49120d09f56.png">

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212093104-e77640ed-68c0-423f-a8d4-db1e75b333c8.png">

6. (Optional) Enable/disable reset chimera FPGA when launched. This custom gRPC command can only be sent when plugin is in **Ready** status.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212093231-f5574d86-862e-4db2-9670-cb8f6eab2210.png">

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212093262-b1517261-a546-4ade-9561-6a44fc093c22.png">

7. Configure chimera slot. This custom gRPC command can only be sent when plugin is in **Ready** status.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212093362-84c6fbdf-880a-4c06-b46e-4c8ae414698c.png">

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212093397-efe2549c-90e6-4c06-8341-55b6d6bfd49f.png">

8. Configure TAP for specific channel. This custom gRPC command can only be sent when plugin is in **Ready** status.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/190997306-6551d6aa-7e64-47ef-9f38-df694bd045a2.png">

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/190997913-c2f6aa8f-f334-45c8-8294-04eeecc87071.png">

9. Reset serializer one shot. This custom gRPC command can only be sent when plugin is in **Running** status.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/212093673-3ffc5e80-5c6d-48c6-af23-878062fbe4b0.png">

## Notes
-   The **Reset Board When Launched?** is set to false by default, and user should not set it to true unless the FPGA goes into bad state.

    <img scope="external" src="https://user-images.githubusercontent.com/50438064/207757370-a6a5e0bd-aa78-4f71-9270-67d98b7c7126.png">

-   If **Reset Board When Launched?** is set to true, then the board config plugin will try to sync system time to OS time, and reset the system/working time relationship to defalt (1,0), but there maybe a time drift because it uses software sync.

    <img width="750" scope="external" src="https://user-images.githubusercontent.com/50438064/207757755-efbe3e7c-b74f-4f24-8f24-1594fede8238.png">
    <img width="750" scope="external" src="https://user-images.githubusercontent.com/50438064/207757827-e3c808fc-dcfd-4c58-9c7c-d026c9b06d06.png">