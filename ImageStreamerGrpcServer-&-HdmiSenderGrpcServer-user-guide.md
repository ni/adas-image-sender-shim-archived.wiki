# ImageStreamerGrpcServer
The ImageStreamerGrpcServer is the gRPC server that provides the interface for the videoDecoder, the user can manage the videoDecoder (start, stop, get the input file list and get the current status of videoDecoder) through the gRPC client. We provide 2 example gRPC clients: ImageStreamerGrpcClient in C++ and Example Image Streamer gRPC Client.vi in LabVIEW.

The ImageStreamerGrpcServer generates a command line with the server arguments and the client arguments (defined in the proto file [grpc_video_decoder.proto](https://github.com/ni/adas-replay-hil-internal/blob/main/prototype/Misc/image_path_grpc/protos/grpc_video_decoder.proto)), the videoDecoder will be started by that generated command line in a child process.
![image](https://user-images.githubusercontent.com/88994206/217142867-24e50811-7d68-41ed-89c7-c1eaa83f780c.png)


## Usage
- Launch the ImageStreamerGrpcServer with the server arguments -> Set IP address and port for the server.
- Launch the gRPC client with the ImageStreamerGrpcClient arguments -> Set IP address and port for the server.
    - Or open the Example Image Streamer gRPC Client.vi -> Set IP address and port for the server -> Set the client arguments -> Run.
        
- Make RPCs which were defined in the proto file [grpc_video_decoder.proto](https://github.com/ni/adas-replay-hil-internal/blob/main/prototype/Misc/image_path_grpc/protos/grpc_video_decoder.proto).
    - Start: Start the videoDecoder with the generated command line.
    - GetServerFiles: Get the input file list on the environment server.
    - GetStatus: Get the current status (and the processed frame number if finished) of videoDecoder.
    - Stop: Terminate the child process the videoDecoder running on.
    - ShutDown: Terminate the child process the videoDecoder running on. Then shutdown the ImageStreamerGrpcServer. 

More details could be found in [README](https://github.com/ni/adas-replay-hil-internal/blob/main/prototype/Misc/image_path_grpc/README.md).

## Example command
To generate a command for the videoDecoder like this:

`./videoDecoder --ffmpegPath ffmpeg/bin --outputFormat RAW12_GR --numFrames 100 --localAddress 192.168.100.2 --localPort 50000 --inputFile Data/Front30.h264 --rdmaChunkSize 1048576 --timestampCommand "python3 ts_ext.py --filename Data/Front30.h264" --preEmbeddedDataCommand "cat pre_embedded_data.dat" --postEmbeddedDataCommand "cat post_embedded_data.dat"`
 
The arguments are divided in 2 parts:

For ImageStreamerGrpcServer:

`./ImageStreamerGrpcServer --videoDecoderPath ./videoDecoder --ffmpegPath ffmpeg/bin --inputFolderPath Data --inputFileType 0 --isInputFileTDMS 0 --outputFormat RAW12_GR --localAddress 192.168.100.2 --localPort 50000 --timestampCommand "python3 ts_ext.py --filename Data/Front30.h264" --preEmbeddedDataCommand "cat pre_embedded_data.dat" --postEmbeddedDataCommand "cat post_embedded_data.dat"`

For ImageStreamerGrpcClient:

`./ImageStreamerGrpcClient --numFrames 100  --rdmaChunkSize 1048576 ` (select the inputFileIndex that represents `Data/Front30.h264` from the input file list)

## Arguments
### Server Arguments
| Name | Value Type | Description |
|---|---|---|
| help | N/A | produce help message |
| serverAddress | string | Specify the server IP address to listen on, by default "0.0.0.0" |
| serverPort | uint16_t | Specify the server port number to listen on, by default 0. When set to 0, a random port will be assigned|
| videoDecoderPath | string | The path to the executable of videoDecoder |
| ffmpegPath | string  | Specify the path to the ffmpeg |
| ffmpegThreads | int | Specify the number of threads to launch ffmpeg with (default 4) |
| inputFolderPath | string | Specify the path to the folder containing files to be played |
| inputFileType | enum | Specify the type of input file (0 for singleFile, 1 for folder) |
| inputPipeSize| int | Sets the OS pipe buffer size (default 65536). Might need global limits raised |
| isInputFileTDMS | bool | (deprecated)Specify the type of input files |
| inputFormat | string | Specify the input format (e.g. RAW12, YUV422) |
| outputFormat | string | Specify the output format (e.g. RAW12, YUV422) |
| timestampCommand | string | Specify the command to feed the timestamp data |
| preEmbeddedDataCommand | string | Specify the command to feed the pre embedded data |
| postEmbeddedDataCommand | string | Specify the command to feed the post embedded data |
| preEmbeddedDataLines | int | (TDMS only) Specify the pre-embedded data line count for each frame |
| postEmbeddedDataLines| int | (TDMS only) Specify the post-embedded data line count for each frame |
| timestampOffset | string | Nanosecond offset to apply to timestamps on output |
| localAddress | string | Specify the local RDMA IP address to listen on |
| localPort | uint16_t | Specify the local RDMA port number to listen on |
| backChannelPort | uint16_t | Specify the local RDMA port number to listen on for backchannel commands |
| outputFile | string | Specify the path to the output File |
| decodePath | string | Specify what decoding path to use (cpu, nvidia, intel, nvidia_hevc) |
| deviceIndex | int | For hardware paths, specifies a device index to run on |
| sharedMemoryName | string | If set, indicated the systemwide name to publish the image data for visualization |
| delay | int | If set, force the processing loop to insert delay per-frame |
| imageFaultDll | string | Path to the image faulting DLL to load |
| inputMode | string | Specify which path should go to process the input file (ffmpeg, tdms, raw) |
| numConversionThreads | int | Number of image conversion threads to use (-1 [default] means automatic) |
| maxMipiFrameNumber | uint16_t | Maximum value of the MIPI frame number (1 to 65536, default value is 65536) |
| imageFaultInitialization | string | Either a string or a path to a file containing the initialization string for the image faulting DLL |
| info | N/A | Print out the video info |
| verbose | N/A | Verbose decode output |
| wait | N/A | Waits on exe launch, to allow debugger attach |

### Client Arguments
| Name | Value Type | Description |
|---|---|---|
| numFrames| uint32_t | Specify the number of frames to decode |
| rdmaChunkSize | uint32_t | RDMA sender chunk size (default 1MB) |
| startTimestamp | uint64_t | Specify the start frame by the timestamp |
| inputFileIndex | uint32_t | Select the file to be played from the input file list |
| startFile | string| Specify the file to start, usually is the file that contains the startTimestamp |

# HdmiSenderGrpcServer
The HdmiSenderGrpcServer is the gRPC server that provides the interface for the hdmiSender, the user can manage the hdmiSender(start, stop and get the current status of hdmiSender) through the gRPC client. We provide 2 example gRPC clients: HdmiSenderGrpcClient in C++ and Example HDMI Sender gRPC Client.vi in LabVIEW.

 
The HdmiSenderGrpcServer generates a command line with the server arguments and the client arguments (defined in the proto file [grpc_hdmi_sender.proto](https://github.com/ni/adas-replay-hil-internal/blob/main/prototype/Misc/hdmiSender_grpc/protos/grpc_hdmi_sender.proto)), the hdmiSender will be started by that generated command line in a child process.
![image](https://user-images.githubusercontent.com/88994206/211452392-ebf328a0-9d37-45ea-bbbf-e7bb508f4b92.png)

## Usage
- Launch the HdmiSenderGrpcServer with the server arguments -> Set IP address and port for the server.
- Launch the HdmiSenderGrpcClient with the client arguments -> Set IP address and port for the server.
    - Or open the Example HDMI Sender gRPC Client.vi -> Set IP address and port for the server -> Set the client arguments -> Run.
- Make RPCs which were defined in the proto file [grpc_hdmi_sender.proto](https://github.com/ni/adas-replay-hil-internal/blob/main/prototype/Misc/hdmiSender_grpc/protos/hdmi_sender_service.proto).
    - Start: Start the hdmiSender with the generated command line.
    - GetStatus: Get the current status (and the processed frame number if finished) of hdmiSender.
    - Stop: Terminate the child process the hdmiSender running on.
    - ShutDown: Terminate the child process the hdmiSender running on. Then shutdown the HdmiSenderGrpcServer.

More details could be found in [README](https://github.com/ni/adas-replay-hil-internal/blob/main/prototype/Misc/hdmiSender_grpc/README.md).

## Example command
To generate a command for the hdmiSender like this:

`.\hdmiSender --outputFormat RAW12_GR --deviceIndex 0 --pixelFormatIndex 4 --videoModeIndex 20 --localAddress 192.168.100.2 --localPort 50000 --rdmaChunkSize 1048576`
 
The arguments are divided in 2 parts:

For HdmiSenderGrpcServer:

`.\HdmiSenderGrpcServer --hdmiSenderPath .\hdmiSender --outputFormat RAW12_GR --deviceIndex 0 --pixelFormatIndex 4 --videoModeIndex 20 --localAddress 192.168.100.2 --localPort 50000`

For HdmiSenderGrpcClient:

`./HdmiSenderGrpcClient --rdmaChunkSize 1048576`

## Arguments
### Server Arguments
| Name | Value Type | Description |
|---|---|---|
| help | N/A | produce help message |
| serverAddress | string | Specify the server IP address to listen on, by default "0.0.0.0" |
| serverPort | uint16_t | Specify the server port number to listen on, by default 0. When set to 0, a random port will be assigned |
| hdmiSenderPath | string | The path to the executable of hdmiSender |
| outputFormat | string | Specify the output format (e.g. RAW12, YUV422) |
| crop | string | Crop (e.g. \"offsetX,offsetY,width,height\") |
| margin | string | Margin (e.g. \"left,top,right,bottom\") |
| deviceIndex | int | Specifies the capture interface index (-1 first) |
| videoModeIndex | int | Specifies the capture video mode index (-1 auto) |
| pixelFormatIndex | int | Specifies the pixel format index (-1 auto) |
| localAddress | string | Specify the local RDMA IP address to listen on |
| localPort | uint16_t | Specify the local RDMA port number to listen on |
| backChannelPort| uint16_t | Specify the local RDMA port number to listen on for backchannel commands |
| outputFile | string | Specify the local file to write to |
| timestampCommand | string | Specify the command to feed the timestamp data |
| preEmbeddedDataCommand | string | Specify the command to feed the pre embedded data |
| postEmbeddedDataCommand | string | Specify the command to feed the post embedded data |
| marginColor | string | Specify the command to feed the background color for padded border |
| sharedMemoryName | string | If set, indicated the systemwide name to publish the image data for visualization|
| imageFaultDll | string | Path to the image faulting DLL to load |
| imageFaultInitialization | string | Either a string or a path to a file containing the initialization string for the image faulting DLL |
| maxMipiFrameNumber | uint16_t | Maximum value of the MIPI frame number (1 to 65536, default value is 65536) |
| checkForCaptureCard | N/A | Checks if a supported hdmi capture card is present in the system (returns 0 error code if found) |
| info | N/A | Print out the video info |
| verbose | N/A | Verbose decode output |
| wait | N/A | Waits on exe launch, to allow debugger attach |

### Client Arguments
| Name | Value Type | Description |
|---|---|---|
| help | N/A | produce help message |
| rdmaChunkSize | uint32_t | RDMA sender chunk size (default 1MB) |
| restart | N/A | If set, restart the stream after a disconnection instead of closing (false) |

