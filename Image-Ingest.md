# Image Ingest
This plug-in configures the Chimera FPGA for all channels, including configuring the reference clock frequency, POC, serdes script, CSI2, tap mode, GPIO routing etc. You can run this plugin once and then exit before you run the other plugins.

The plug-in exposes services for:
- Get image plugin configuration
- Configure image parameters, including resolution, embedded settings and pixel format
- Configure trigger
- Configure RDMA connection
- Configure streamer service
- Set RDMA chunk size
- Set host buffer size
- Set replay file index
- Get replay file list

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
3. Start Image Ingest

## Parameters

<img scope="external" src="https://user-images.githubusercontent.com/50438064/205009789-e43206d4-059a-491d-85e6-1b50f296dd23.png">

Every plug-in has the common parameters above. For this plug-in, The iteration interval will set the frames per second of the plug-in.

<img scope="external" src="https://user-images.githubusercontent.com/50438064/205010409-231c6a04-1316-4856-b775-5c37d8e2d32c.png">

| Parameter     | Description                           | Example Value                                                            |
|---------------|---------------------------------------|--------------------------------------------------------------------------|
| 148X PXI Slot | Slot number of chimera card           | Please find correct slot number in NI MAX.                               |
| 148X Channel  | The channel used to output image data | For 8out card, it should be 0\~7. <br>For 4in4out card, it should be 0\~3. |

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/efd00f4b-82bc-4f96-841a-694eecce798a)

| Parameter                     | Description                                                                   | Example Value |
|-------------------------------|-------------------------------------------------------------------------------|---------------|
| Width                         | Width of image                                                                | 1920          |
| Height                        | Height of image                                                               | 1080          |
| Pixel Format                  | Pixel format of image. Currently supports RAW8-14, YUV422-8/10bit and RGB888. | RAW12  |
| Lines of Pre-Embedded         | Number of Pre-Embedded Lines send with each image                             | 0             |
|Pre-Embedded Bytes per Line    | Number of Bytes in each Pre-Embedded Line                                     | 0             |
| Pre-Embedded Data Type        | The MIPI type of the Pre-Embedded Line                                        | Embedded 8-bit non Image Data  |
| Lines of Post-Embedded        | Number of Post-Embedded Lines send with each image                            | 0             |
| Post-Embedded Bytes per Line  | Number of Bytes in each Post-Embedded Line                                    | 0             |
| Post-Embedded Data Type       | The MIPI type of the Post-Embedded Line                                       | Embedded 8-bit non Image Data  |

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/67cb0a46-557a-4e2e-92b1-be31ac2cecc6)

| Parameter                     | Description                                                                   | Example Value |
|-------------------------------|-------------------------------------------------------------------------------|---------------|
| Camera Emulation Config File | Location of ini file for [camera emulation](https://github.com/ni/adas-replay-hil-internal/wiki/Camera-Emulation)                                                                | camerax.ini|

<img scope="external" src="https://user-images.githubusercontent.com/50438064/223005577-d00463dc-e54c-4f8c-bffe-2c7b0ba05d3a.png">

LLP Packet timing.

<img scope="external" src="https://user-images.githubusercontent.com/50438064/205011133-d2a9cceb-f664-4e15-89fd-337a7ef29514.png">

| Parameter               | Description                                                                                     | Example Value |
|-------------------------|-------------------------------------------------------------------------------------------------|---------------|
| Streamer Source         | Image streamer source. This parameter should be work together with **Streamer Server Address**. | |
| Streamer Server Address | The IP address of streamer server. This is often the IP of environment server.                  | 192.168.0.10  |
| Streamer Server Port    | The IP port of streamer server.                                                                 | 5000          |
| Num Host Buffers        | Buffer size. The unit is number of frame.                                                       | 30            |
| RDMA Chunk Size         | Chunk size for RDMA transmission. One image frame will contain several chunks.                  | 1048576       |
| Remote RDMA Address     | RDMA address on remote environment server.                                                      | 192.168.0.1   |
| Remote RDMA Port        | RDMA port on remote environment server.                                                         | 50000         |
| Local RDMA Address      | RDMA address on local PXI RT.                                                                   | 192.168.0.2   |
| Backchannel Port        | RDMA port on local PXI RT.                                                                      | 50001         |

<img scope="external" src="https://user-images.githubusercontent.com/50438064/205011197-4889cdda-9714-498c-a990-985437703784.png">

| Parameter      | Description                                                                                                                                      | Example Value       |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| numFrames      | Specify how many frames to transfer. 0 means transfer all frames, while non-zero value means transfer specific number of frames.                 | 0                   |
| inputFileIndex | Specify which file to replay on environment server side. Environment server often specify a folder to replay, and it may contain multiple files. | 0                   |
| startTimestamp | Specify the start timestamp of first frame in the file. The unit is nano-second.                                                                 | 1673528520000000000 |
| startFile      | Specify the file name of first file to replay.                                                                                                   | 123.tdms            |

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/d3c30821-ae3b-455b-a80f-82ef7eb9e628)

Specifies the amount of time allocated for the environment server to reply to the backchannel request.  The T_Out will be set ahead by this amount from the scheduled wake-up time of the plug-in.  If this is too small the output image will jitter.  

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/76efe855-7aa0-413a-ac20-11708017d098)

| Parameter                     | Description                                                                                                                                     | Example Value      |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Override Trigger Defaults     | If use Trigger Settings to override default values. <br>If this is set to true, then it will configure the **FPGA Trigger** for **File Streamer, HDMI Streamer and monoDrive** to **Timestamp Absolute** mode, and configure the **none** to user defined **FPGA Trigger** mode.  | False              |
| FPGA Trigger                  | Trigger mode for image generation. <br>**Timestamp Absolute**: This mode will use working time as timestamp to output image frame.  <br>**Timestamp Relative (For debug use)**: This mode will send 1st image frame immediately, and send following frames according to frame interval. <br>**Hardware Line**: This mode will only output image frame when hardware line trigger is coming. <br>**Immediate (For debug use)**: This mode will output image frame immediately once it receives image data through RDMA. <br>**Software (For debug use)**: This mode will only output image frame when software trigger comes. | <img scope="external" src="https://user-images.githubusercontent.com/50438064/212073901-a47e36f9-9017-4705-bda7-d77523a33d9d.png"> |
| Hardware Triggering Mode      | Specify where the hardware trigger comes from.                                                                                                  | <img scope="external" src="https://user-images.githubusercontent.com/50438064/212073980-e6589dbb-4136-4001-a7f1-e5cee714b422.png">               |
| Trigger Mode                  | Hardware trigger mode.                                                                                                                          | <img scope="external" src="https://user-images.githubusercontent.com/50438064/212074043-5cc1de95-672e-4e17-a188-c6a02537cd07.png">                 |
| Ser GPIO Line                 | Specify which GPIO pin is the hardware trigger source. This works when **Hardware Trigger Mode** is Trigger from Ser GPIO.                      | 0                  |
| PXI Chassis Line              | Specify which PXI backplane line is the hardware trigger source. This works when **Hardware Trigger Mode** is Trigger from PXI Chassis Line.    | <img scope="external" src="https://user-images.githubusercontent.com/50438064/212074104-c8b98e8f-8d22-4855-87a8-0d8da56e692e.png">        |
| Enable GPIO Timestamp Capture | Enable or disable the GPIO trigger timestamp capture feature. Enable theis feature will enable a FIFO to receive triggered timestamp from FPGA. | False              |


## Functions

**Camera Emulation**

The plug-in can perform I2C emulation, monitor I2C transactions, create embedded data, automatically update I2C registers, and output preloaded images.  For details see the [camera emulation wiki page](https://github.com/ni/adas-replay-hil-internal/wiki/Camera-Emulation)

**Local Image**

For debugging with the ECU we support sending image payloads without using RDMA.  The embedded data and image data will be created with the appropriate sizes.  This allows checking of SERDES settings and packet timing.  Specific values can be pre-loaded as part of the camera emulation.  

If the RDMA configuration is set with the Remote RDMA Address as empty then the default image data will be sent and RDMA will be skipped.  Note that to avoid errors you should also set the Streamer Source to "none".  

<img scope="external" src="https://user-images.githubusercontent.com/97111043/228864263-78181355-3415-4667-9cb8-f8c9375b9ec3.png">


**Environment Server Control - Back Channel vs Back Pressure**

We support two different mechanisms to control the image sending from the Environment Server.  
* **Back Channel** A second RDMA connection is created from the RT to the Environment Server.  The Image Ingest Plug-in will trigger the Environment Server to send new data.  It will also pass needed information for the simulator or Image streamer to properly configure and send the image.  
* **Back Pressure** The Environment Server will be controlled purely on if there is space in the FIFO.  This is commonly used for file streaming where we will check if there is space in the FIFO.  When the FIFO is full this will create back pressure that will cause the writer to need to wait for space to become available.  

The configuration of the RDMA settings will control what mechanism is used.  If a Remote RDMA Address is provided and a valid (non zero) backchannel port was provided then Back Channel will be used.  If a Remote RDMA Address is provided and the backchannel port is 0 then Back Pressure will be used.  If a Remote RDMA Address is not provided then no Environment Server communication will occur and image local data will be sent (useful for testing).  

These functions are configured when transitioning from pause to run.  

## gRPC Services
It can provide the services below:
1. Get Config of ingest plugin.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/019f0cfa-61cb-4833-9f9f-8f36edcf5e40)

Returned ingest config is like this.

<img scope="external" src="https://user-images.githubusercontent.com/50438064/212075164-72732a80-533e-4e4b-b08e-edc83e92ed57.png">

2. Configure image parameters, including resolution, embedded settings and pixel format. This custom gRPC command can only be sent when plugin is in **Ready** status.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/d0c93d6d-5016-412f-917e-4a4514e42f4b)

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/a45c14a4-d61d-4c4c-bd1d-46b6546e7737)

3. Configure trigger. This custom gRPC command can only be sent when plugin is in **Ready** status.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/06653217-cd56-42a7-96aa-c9eaddfa8ccb)

4. Configure RDMA connection. This custom gRPC command can only be sent when plugin is in **Ready** status.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/9107d4b7-ef8a-484d-b0c0-2d3278a9cf9c)

5. Configure streamer service. This custom gRPC command can only be sent when plugin is in **Ready** status.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/fc259b4a-a2e7-4ac8-9262-dd16090bbabf)

6. Set RDMA chunk size. This custom gRPC command can only be sent when plugin is in **Ready** status.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/e4bf3400-bb09-4fce-a3b4-3e92f625e6c6)

7. Set host buffer size. This custom gRPC command can only be sent when plugin is in **Ready** status.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/a6047dec-5b9f-4fdd-9e40-f4f9124c2422)

8. Set replay file index. This custom gRPC command can only be sent when plugin is in **Ready** status.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/8821a5f8-25c3-4b67-b37b-5617dee9c716)

9. Get replay file list. This custom gRPC command can only be sent when plugin is in **Ready** status.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/c3d2fff3-3777-4488-8631-74b2bf2751fb)

10. Get benchmark results for a running image stream.  

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/c60f1bb8-712f-4b29-a9ed-b58aade66076)

11. Get latest benchmark timestamps for a running image stream.  

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/0d7a357d-753d-4bb3-80b2-3676876bcd96)

12. Reset the benchmark stats for a running image stream.  

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/dd2c7b1b-7e6b-440a-93af-60d2fe642619)

13. Read the statistics for the session (frames per second). 

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/1d8b4859-3998-4824-951c-188965c2fc6f)

14. Query an I2C register that is set to be monitored by the camera emulation configuration.   

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/6c8054d7-0701-40e0-b40d-ec5375428ce7)

15. Set the camera emulation file. 

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/e72a0cec-fa32-438c-899d-46c4adc5279c)

16. Provide custom data that is passed to the camera emulation .so file. 

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/018e9fc0-04b3-43fc-8ebf-0274b4926360)

17.  Configure LLP timing.  

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/098df691-8d5a-49ac-b811-a7d0270b2e90)

18.  Configure board slot and channel.

![image](https://github.com/ni/adas-replay-hil-internal/assets/97111043/283613a2-241b-4e24-b85b-7eb70b6b1c3e)












