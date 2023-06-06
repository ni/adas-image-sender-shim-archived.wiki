# Image Emulation C Library

Imagers can be configured to generate embedded data as part of the image frame. ECUs will sometimes use this embedded data to monitor the state/function of the imager. This embedded data can be a requirement for certain ADAS functions. 

The Image Ingest plugin can be configured to generate embedded data by specifying the number of front and rear lines, the number of bytes per line, and optionally, a path to an embedded data generator DLL. The DLL is responsible for generating embedded lines according to the imager-specific format as described in the imagers' datasheet.

If embedded data is not needed, leaving the library name empty in the configuration will skip the embedded line generation.

When embedded data is enabled, the Image Ingest plugin will call this DLL to generate front and rear embedded data prior to requesting a frame from the environment server using the backchannel.

The plugin will look for a shared library in `/usr/lib/x86_64-linux-gnu/` with the name specified in the plugin configuration. This shared library is expected to provide two functions defined as follows:


    #define IMAGER_API     __attribute__((visibility("default")))

    extern "C"  {

    IMAGER_API uint32_t generate_pre_embedded_data(uint8_t* regmap, size_t regmap_sz, uint8_t* buffer, size_t buffer_sz, size_t nlines);

    IMAGER_API uint32_t generate_post_embedded_data(uint8_t* regmap, size_t regmap_sz, uint8_t* buffer, size_t buffer_sz, size_t nlines);

    IMAGER_API  uint32_t get_image_pattern_index(uint8_t* regmap, size_t regmap_sz, int32_t* index);

    }


The `regmap` parameter is a pointer to a continuous memory region that has the register values for the imager. `regmap_sz` holds the size of the `regmap` memory. `buffer` is a byte array large enough to hold the generated embedded lines. `buffer_sz` provides the size of the pre-allocated buffer. Finally, `nlines` provides the number of lines requested. The `generate_pre/post_embedded_data` functions should use the register values from the map to generate the relevant embedded data for the frame. The `get_image_pattern_index` function can be used to load a local (RT target) static image instead of using the RDMA data. This can be useful to emulate the pattern generator feature of imagers based on register settings.

This folder contains a reference implementation of the embedded data generator for the __OnSemi AR0138__ imager. 

The build is set up as described in the [NI Linux Real-Time Cross Compiling tutorial](https://nilrt-docs.ni.com/cross_compile/cross_compile_index.html). You will need to download and install the cross-compiling [C/C++ toolchain](https://www.ni.com/en-us/shop/linux/building-c-c---applications-for-ni-linux-real-time.html#section-318280226) for NI Linux RT x64 and modify the VS Code settings in the `.vscode` folder according to your setup.