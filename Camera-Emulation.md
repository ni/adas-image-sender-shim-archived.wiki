# Camera Emulation

The camera emulation functions in the Image Ingest provide the following capabilities:
* I2C emulation as a slave.  Responses to ECU queries are provided directly by the FPGA.  
* Triggering of updates to emulated I2C registers based on ECU reads or writes to I2C
* Monitoring of I2C registers to support low latency updates to image data including:
    * Creation of embedded data
    * Selection of image data

# I2C emulation:
We can emulate up to 8 I2C slaves. Each is defined with a virtual ID (VID).  The VID does not change even if the logical I2C slave address changes. This allows support of more complex imagers that may have multiple I2C register spaces.  

For each VID:
* Memory that is accessible to the FPGA (HMB) is created for the entire address space (supporting 16 bit addressing).  
* Register values are pre-loaded based on a user supplied CSV file.
* The register that defines the slave address is provided from configuration along with the initial slave address.
* At run-time the FPGA will directly respond to I2C reads and writes using the memory table.
* If the slave address register is changed during run mode, the I2C slave will automatically be configured to respond to the new address.

# Actions from I2C register changes:
[More information on creating Image Emulation library](https://github.com/ni/adas-replay-hil-internal/wiki/Image-Emulation-C-Library)
* RT will monitor all I2C transactions (read and write).  
* It will compare the I2C register access against the list in the user provided CSV file.
* If the VID and address were provided it will be monitored. The system will update the value in memory on the RT controller.
* If the VID and address was flagged for "trigger" we support cases where the camera may need to reconfigure multiple registers based on a single I2C write.  
    * It will call a compiled library provided by the user, built according to a standard header file.
    * The library will be called with an input of the register that was triggered along with all other monitored registers and the user provided string (from gRPC).  The library file will output any updates to the I2C registers.   
* Each image generation all the monitored registers, from all VIDs, and the user provided string (from gRPC) will be passed to another entry point in the compiled library 
   * The library will also be passed a memory buffer with pre-embedded or post-embedded data.  Based on the I2C registers the library will update the embedded data and return.  This data will be passed to the FPGA or over the RDMA backchannel.
   * Through a third entry point the library will be passed the monitored registers and the user provided string (from gRPC).  It will return a number to indicate what should be output for image data.  Options include:
       * -1  Send an RDMA backchannel command and get data from the environment simulator. This should be the default.
       * 0-x Load image data from a pre-configured image buffer and send directly to the FPGA, bypassing the RDMA path.  

# Pre-load image data
Raw binary files can be provided to set the default values for the image data.  
* Two files can be provided for embedded data, one for the pre-embedded data and one for the post-embedded data.
* Multiple raw binary files can be provided for the image data.  All image files will be loaded into memory when the plug-in loads and be available to send directly to the FPGA.  

# Configuration
All configuration for camera emulation is provided into the Image Ingest plugin via the "Image Parameter" cluster and the "Camera Emulation Config File".  
<img scope="external" src="https://user-images.githubusercontent.com/97111043/232145818-020f99d0-55fa-4242-9975-8193cb4be376.png">

The Image parameters will define the size in bytes for the image data buffers as well as how the bytes are interpreted.  
The I2C mode (tap or emulation) is determined automatically by querying from the FPGA.  The mode is set from the Image Board Configuration Plug-in.

## Camera Emulation Configuration from files
Because much of the camera emulation depends on files on disk, and to reduce errors in configuration, additional configuration is provided via a separate ini file on disk.  

The Camera Emulation file points to a location on disk where an ini file will provide the other configuration.  If only a file name is given the plug-in will expect the file to be in the **/home/lvuser/adas_replay_hil/image** directory.  

The ini file has two sections:
<img scope="external" src="https://user-images.githubusercontent.com/97111043/234111627-1c6e4609-081b-4c50-887f-455d8235da81.png">

**[I2C]** This section defines the I2C emulation.  It can provide:
* **Register Configuration CSV Path:** The path to the CSV file defining all the I2C registers that will be pre-loaded and will be used to monitor or to trigger.
   * The CSV has a header line and then multiple data lines.  
   * The data line has the virtual ID in hex (0x00), The register in hex as a U8 or U16 (0x00, 0x0000), the register preload value in hex (0x00), if the value should be used to trigger (T/F), and an optional description field.  The register preload can be as many bytes as needed.  The first byte will be loaded to the indicated register and each subsequent byte will be loaded to the next incremental register.  This can be useful when datasheets represent data as 16, 32, or 64 bits or simply for making the CSV easier to create.  
<img scope="external" src="https://user-images.githubusercontent.com/97111043/234113561-822b3c87-6abe-43c1-a995-799b2aef7c71.png">

* **Camera Emulator Library Path:** The path to the [camera emulation library](https://github.com/ni/adas-replay-hil-internal/wiki/Image-Emulation-C-Library)
* **VID x: 7 bit Address** The default 7 bit slave address.
* **VID x: Address Register**  The register where the address is stored.  The plug-in will monitor this register and update the slave address at runtime to support ECUs changing address of slaves during run-time.  
* **VID x: Address Depth** The address depth in bits (8 or 16) for each VID.
* **VID x: Stored as 8 bit** Specifies if the 7 bit slave address is stored as 8 bits in the Address Register.  This will be device specific. (TRUE or FALSE)

**[Local_Image]**  This section provides the path to the binary files for the image data.  It can provide:
* **Pre-Embedded Data Path:** A path for the pre-embedded data.
* **Post-Embedded Data Path:** A path for the post-embedded data.
* **Image Data Path x:** A path for each camera data that will be loaded into memory and made available for output directly to the FPGA.  

## Run-time interactions with gRPC
There are two new gRPC methods exposed to interact with the emulated camera.
* **I2C query** Any register that was configured to be monitored in the CSV file can be queried to get the current value.  The VID and address need to be provided.  It will return the 8 bit value.  For data stored as 16 bits (or more) multiple register requests will be required for each byte with an updated register address.  
* **Camera Custom Data** This provides a mechanism to pass custom commands or data to the .so files called for the camera emulation. Actual usage will depend on the author of the camera emulation code but can include commands to reset all I2C registers to default value, commands to send default images, commands to change embedded data, etc.  All entry points get the same string value.  The data is passed as latest value (ie not a FIFO).     
<img scope="external" src="https://user-images.githubusercontent.com/97111043/234121117-50e0288e-bab3-4f37-99cf-913b292e512c.png">

