# ImageSenderShim

## Installation Guide
Please refer to this [Env Server Applications Installation Guide](https://github.com/ni/adas-replay-hil-internal/wiki/Env-Server-Applications-Installation-Guide) to install Image Sender.  

## User Guide
1. [User Guide: videoDecoder](https://github.com/ni/adas-replay-hil-internal/wiki/User-Guide---videoDecoder)
2. [User Guide: hdmiSender](https://github.com/ni/adas-replay-hil-internal/wiki/User-Guide---hdmiSender)

## Common Concept
### 1. Output Options
Video Decoder can send the frame data through RDMA, or write frame data as file to local storage, or directly discard the frame data:

| Output Options | Description |
|---|---|
| Benchmark Mode | Default option or if no output argument specified, will discard output data |
| Output to RDMA | Data is sent through RDMA, enabled if both *localAddress* and *localPort* are specified |
| Output to local file | Data is written to local storage, enabled if RDMA is not enabled and *outputFile* is specified, format is specified in [Frame Packet Data Structure](https://github.com/ni/adas-replay-hil-core-components/wiki/FPGA-Design-Documents#frame-packet-data-structure) |

### 2. Timestamp and Embedded Data Injection
User is able to inject timestamp, pre and post embedded data for each image frame by passing shell command through the ***timestampCommand***, ***preEmbeddedDataCommand*** and ***postEmbeddedDataCommand*** argument.

videoDecoder utility will execute the timestampCommand in subprocess and read it's stdout through pipeline and use the data read as timestamp for each frame.

![image](https://user-images.githubusercontent.com/105096128/185562404-5965f66a-5035-48ce-b51c-0a95b1b5d5d9.png)

Normally user should invoke custom script/executable from the timestampCommand, the script/executable spawn timestamp data for each image frame and write the data to it's stdout as binary data. 

The timestamp data is represented as an uint64_t stream, each uint64_t integer stands for the timestamp value for one image frame in nanoseconds.

<img src="https://user-images.githubusercontent.com/105096128/185083945-9e83e40f-b6f0-4e96-9da5-1d15fc4090be.png" width=850 />

Similarly, pre embedded data and post embedded data are injected by passing shell command ***preEmbeddedDataCommand*** and ***postEmbeddedDataCommand*** argument to videoDecoder. The embedded data format is shown as follows, there is an uint16_t integer(little endian) leading indicating the total pre or post embedded data line count for current frame, following by the embedded data of each line. For detail of embedded data format, please refer to [Embedded data format](https://dev.azure.com/ni/DevCentral/_wiki/wikis/AppCentral.wiki/65268/Record-video-compression-POC?anchor=fpga-data-format). 

<img src="https://user-images.githubusercontent.com/105096128/185563266-ae3834f4-829f-4103-86fe-9b4080f7dff3.png" width=800 />

### 3. Backchannel
videoDecoder/hdmiSender has two different ways to send decoded/captured image frames(including image data, embedded data, timestamp, etc) to a receiver. 

* For a normal flow, image frame is sent through a RDMA channel from environmental server to the receiver(e.g. PXI):
    * the timing of sending each image frame is fully controlled on the environmental server side by videoDecoder/hdmiSender, data is sent at the rate that it's decoded/captured
    * Embedded data and timestamp for each frame can be included as well by following the process described in [Timestamp and embedded data injection](https://github.com/ni/adas-replay-hil-internal/wiki/ImageSenderShim-user-guide/#2-timestamp-and-embedded-data-injection)
* When backchannel is enabled, an additional low-latency RDMA channel(named as ```backchannel```) coming from receiver to environmental server is set up, with backchannel:
    * Receiver is able to precisely request an image on demand, by triggering a backchannel request to the environmental server
    * Timestamp can be sent from receiver to environmental server as part of the backchannel request, videoDecoder/hdmiSender will override the local timestamp with the working time in the backchannel request, which mean timing can be controlled by receiving PXI, the receiver decide the time when it wants the received data to go out and set the time as working time while sending the backchannel request. This machanism can be used in scenario such as multiple channel frame synchronization.
    * Embedded data can also be sent from receiver to environmental server as part of the backchannel request, videoDecoder/hdmiSender will override the local embedded data with the embedded data in the backchannel request
    * It is possible to send arbitrary user data such as the exposure time from receiver to environmental server as part of the backchannel request. 

![image](https://user-images.githubusercontent.com/105096128/201027741-92940de9-aea8-4b4d-a443-ade331d12bb7.png)

Each backchannel request can carry timestamp, embedded data and even arbitrary user data, detail structure is listed as follows:

<img src="https://user-images.githubusercontent.com/105096128/201027270-ac65ae95-bc07-4b7a-a229-ecbaf4dfcda9.png" width=600 />

#### 3.1 BackChannelRequest
Each BackChannelRequest is consist of two parts: header and raw data. Raw data is a U8 data array with maximum 65536 Bytes, header is a structure defined as follows:
| Header field | Data type | Description |
|---|---|---|
| requestType | enum RequestType(FrameTrigger) | Type of the back channel request |
| timestampOutput_WorkingTime | uint64_t | Working time, timestamp to output an image frame to ECU |
| timestampRequested_SystemTime | uint64_t | System time, timestamp for the back channel request |
| imageConversionCoefficientsSize | uint32_t | Size of the image conversion coefficients raw data |
| preEmbeddedDataTotalSize | uint32_t | Total size of the pre embedded data |
| postEmbeddedDataTotalSize | uint32_t | Total size of the post embedded data |
| customBackChannelInfoSize | uint32_t | Size of the custom back channel info raw data |
| faultInjectionFlag | uint8_t | Fault injection flag |

### 4. Fault Injection
#### 4.1 FPGA fault simulation
User is allowed to trigger FPGA fault simulation from videoDecoder/hdmiSender, the following diagram illustrate how FGPA fault simulation works on envionmental server side:
<img src="https://user-images.githubusercontent.com/105096128/211744462-274f5fd7-9c84-48c5-823e-926ac02fb7c7.png" width=600 />
1. User configure fault injection parameters through gRPC interface
2. Image Ingest plugin load user provided module which parse the fault injection parameters and execute custom logic to determine fault injection status
3. Each back channel request carry the calculated fault injection status through faultInjectionFlag field
4. When videoDecoder/hdmiSender receives a back channel request, it extract the faultInjectionFlag and set the FrameDropMark byte of [ImageStreamHeader](https://github.com/ni/adas-replay-hil-core-components/wiki/FPGA-Design-Documents#frame-packet-data-structure)
5. FGPA will handle fault simulation by parsing FrameDropMark byte of ImageStreamHeader accordingly

##### 4.1.1 Fault Injection flag
Fault Injection flag determines the FrameDropMark byte of [ImageStreamHeader](https://github.com/ni/adas-replay-hil-core-components/wiki/FPGA-Design-Documents#frame-packet-data-structure), for now only DropFrame fault is supported:
| Fault type | Value | Description |
|---|---|---|
| NoFault | 0 | No fault happens |
| DropFrame | 1 | Drop whole frame |

#### 4.2 Manipulate frame data
Both videoDecoder and hdmiSender allow user to manipulate image data / embedded data by providing a user library with custom logic, this flow can be illustrate as follows:

<img src="https://user-images.githubusercontent.com/105096128/211754558-87d5396c-da58-4587-82c1-36b838abb659.png" width=900 />

1. videoDecoder/hdmiSender provide command line arguments `imageFaultDll` and `imageFaultInitialization`:
   * `imageFaultDll` is used to specify the path of the user library to load
   * `imageFaultInitialization` is a custom string, this string will be passed to the user library during its initialization. When the user library is initialized, its `int32_t FaultInitialization(const char* faultConfigurationData, size_t faultConfigurationSize, void** userContext)` callback will be called once, during this period, user can implement custom parsing logic to parse the initialization string and do other initalization work as needed

2. For each image frame, everytime before and after videoDecoder/hdmiSender process the image data and pre/post embedded data, the fault injection core logic will call callback fucntion `int32_t FaultImage(FaultCallbackType callbackType, void* userContext, void* dataToFault)` of the user library, callback type and raw data will be passed as parameters, this is the chance for user to implement custom logic to manipulate image or embedded data, A full list of callback types is listed in the table below:

| Callback type | Description |
|---|---|
| FaultCallbackType_PreConvertedImage | Image before conversion - passes ImageDataToFault |
| FaultCallbackType_PostConvertedImage | Image after conversion - passes ImageDataToFault |
| FaultCallbackType_PreEmbeddedDataLines | Embedded data lines before the image - passes EmbeddedDataToFault |
| FaultCallbackType_PostEmbeddedDataLines | Embedded data lines after the image - passes EmbeddedDataToFault |
| FaultCallbackType_Timestamp | Timestamp manipulation - passes TimestampDataToFault |
| FaultCallbackType_FaultFlag | Trigger FPGA-based faults - passes FaultFlagToFault |
| FaultCallbackType_BackChannelUserData | Passes any custom user data given from the backchannel - passes BackChannelUserData |

### 5. Message Queue
The message queue, is served as the inter-process communication mechanism between the videoDecoder/hdmiSender running on the child process and its caller (e.g., the gRPC server) running on the main process. The videoDecoder/hdmiSender will send two message during its lifetime: the first message is sent when the videoDecoder/hdmiSender is ready for RDMA connection. The second is sent when all frames been processed, to inform the caller the processed frame number. The message is defined in [StatusMessage.h](https://dev.azure.com/ni/DevCentral/_git/srd-tran-adas?version=GBmain&path=/src/AdasReplayHIL/ImageSenderShim/source/interProcess/StatusMessage.h). 
![image](https://user-images.githubusercontent.com/88994206/211512778-3c7f09d7-856e-4993-94d0-ac28caeb37a9.png)


* The message queue is a named inter process communication: it is created/removed with a name, and it's opened with a name, just like a file. The message queue should be created in the caller program and the videoDecoder/hdmiSender will open it with the same name. There are two ways to set the name of message queue:
    * By default, the videoDecoder/hdmiSender will set the name with its process ID.
    * The user can specify the argument `--messageQueueName`, so that the specified name will override the original one.

* To enable the message queue feature, the user need to set argument `--openMessageQueue` to `true`.

The message queue is implemented with boost libraries:
* [boost::interprocess::message_queue](https://www.boost.org/doc/libs/1_71_0/doc/html/interprocess/synchronization_mechanisms.html#interprocess.synchronization_mechanisms.message_queue)
* [boost::serialization](https://www.boost.org/doc/libs/1_71_0/libs/serialization/doc/index.html)

### 6. Image Path performance benchmark
For analysis and design, refer to slides [HDMI performance improvement discussion](https://nio365.sharepoint.com/:p:/s/ADASPlaybackHiL/EVBjLVo3n95Chzfm4-8rwkEB9Yeqb_YbkIHNO2BFbOCd0w?e=ky4kRv)

For usage, refer to [Image Path Latency Benchmark Guidance](https://github.com/ni/adas-replay-hil-internal/wiki/Image-Path-Latency-Benchmark-Guidance)