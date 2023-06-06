# Image Path Latency Benchmark Guidance

The benchmark feature is to measure the timestamp and latency for image path. Following image describes the latency during image transmission. This feature will tag the timestamp for different steps, and then calculate the latency.

<img width="750" scope="external" src="https://user-images.githubusercontent.com/50438064/230310289-553cfbc1-a016-4686-b727-ccc01af42238.png">



## Hardware Requirement
No additional hardware is required to use image benchmarking features. Just use your previous hardware setup for image path.

## Software Requirement
- Follow the [Installation-Guidance](https://github.com/ni/adas-replay-hil-internal/wiki/Installation-Guidance) to setup your Windows dev machine, RT and Environment Server.
- Image plugins are installed by RT ipk installer so you don't need to build PPLs from source anymore.

## Recommended Plugin Execution Order

1. Run image board config plugin with reseting FPGA. 
2. Run system timing plugin
3. Run image ingest plugin
If you do not care about the accurate latency or just want to play around it, then you can ignore step 2.


# How to Enable the Benchmark Feature

The benchmark feature is always enabled in image plugins so you don't need to specifically enable/disable/configure it to use.

# View benchmark result

If you run the **Test Image Ingest.vi** with benchmark enabled, then you will see benchmark result on the frone panel of **Image Ingest UI.vi**. Please be awrear that the benchmark statistics is running inside a 5Hz loop, so it will not update so fast. But the latency for each frame will be calculated, and there is no missing data.

<img width="750" scope="external" src="https://user-images.githubusercontent.com/50438064/230378736-5827dca8-50c6-40df-8d69-189fc40e010e.png">

You can also fetch the benchmark result via gRPC request.

<img scope="external" src="https://user-images.githubusercontent.com/50438064/230818590-e3f81eab-1cfa-4902-b13e-c11afd38aca7.png">
<img scope="external" src="https://user-images.githubusercontent.com/50438064/230818619-fb13a97d-c6e3-44b8-94d2-bcc1302aa298.png">


# Current Timestamp

If we put all the timestamps in the same time-axis, then we can get following image. 
<img width="750" scope="external" src="https://user-images.githubusercontent.com/50438064/230381086-1fe883e0-229b-4160-ad7c-528c1649fce5.png">

Here is the detailed description for each parameter, and the unit for these timestamps is nano-second.

| Parameter         | Description                                                                                                        |
|-------------------|--------------------------------------------------------------------------------------------------------------------|
| currentFrameIndex | The image frame index for current timestamp result.                                                                |
| T_0               | Timestamp when ingest plugin sending backChannel trigger. This is timestamp on RT side.                            |
| T_RX              | Timestamp when hdmiSender/videoDecoder receivers backChannel trigger. This is timestamp on environment serverside. |
| T_Pre_Conv        | Timestamp when pre-conversion is done. This is timestamp on env server side.                                       |
| T_Conv            | Timestamp when image conversion is done. This is timestamp on env serverside.                                      |
| T_Post_Conv       | Timestamp when post-conversion is done. This is timestamp on env server side.                                      |
| T_TX              | Timestamp when first byte of image is sent through RDMA. This is timestamp on env server side.                     |
| T_RX_HDMI         | Timestamp when first byte of image is acquired by HDMI capture card. This is timestamp on env server side.         |
| T_Out_Working     | Timestamp in working time when the exppected trigger should occur on FPGA side. This is timestamp on FPGA side.    |
| T_0_World         | Timestamp when simulator generates the image. This is timestamp on simulator side.                                 |
| T_RX_Render       | Timestamp when GPU on env server finish rendering image. This is timestamp on simulator side.                      |

# Benchmark Results

The benchmark results contains 4 different type of statistics.
1. Latest Result is the result for current image frame.
2. Min Result is the minimum statistic value.
3. Max Result is the maximum statistic value.
4. Average Result is the average statistic value.

User can also user the Reset Benchmark Statistic function to clear the history.

<img width="700" scope="external" src="https://user-images.githubusercontent.com/50438064/230398703-a0926602-a34f-4773-84d9-5372f77c34b6.png">
<img scope="external" src="https://user-images.githubusercontent.com/50438064/230398776-2f35e3c8-dcee-4f5a-bc6b-d10a96e97b18.png">

# Benchmark Status

Benchmark status shows current status of benchmark process, and this is only for debug usage.

| Parameter              | Description                                                             |
|------------------------|-------------------------------------------------------------------------|
| Total Frames Processed | The frame number which is processed by benchmark function.              |
| Queue Size             | Queued frame number which has not been processed by benchmark function. |
| Latest Frame Processed | The latest frame count which is processed.                              |
