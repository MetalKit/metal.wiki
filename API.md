## [Metal](https://developer.apple.com/documentation/metal)

### GPU Devices

   * [Getting the Default GPU](https://developer.apple.com/documentation/metal/getting_the_default_gpu)
   * [`protocol` MTLDevice](https://developer.apple.com/documentation/metal/mtldevice)
   * [Choosing GPUs on Mac](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac)
      * [Device Selection and Fallback for Graphics Rendering `{sample code}`](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac/device_selection_and_fallback_for_graphics_rendering)
      * [Device Selection and Fallback for Compute Processing `{sample code}`](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac/device_selection_and_fallback_for_compute_processing)
      * [About External GPUs](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac/about_external_gpus)
      * [About Multi-GPU and Multi-Display Setups](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac/about_multi-gpu_and_multi-display_setups)
      * [About GPU Bandwidth](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac/about_gpu_bandwidth)
      * [Handling External GPU Additions and Removals](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac/handling_external_gpu_additions_and_removals)
      * [Getting Different Types of GPUs](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac/getting_different_types_of_gpus)
      * [Getting the GPU that Drives a View's Display](https://developer.apple.com/documentation/metal/choosing_gpus_on_mac/getting_the_gpu_that_drives_a_view_s_display)

### Command Setup

   * [Setting Up a Command Structure](https://developer.apple.com/documentation/metal/setting_up_a_command_structure)
   * [Devices and Commands `{sample code}`](https://developer.apple.com/documentation/metal/devices_and_commands)
   * [Labeling Metal Objects and Commands](https://developer.apple.com/documentation/metal/labeling_metal_objects_and_commands)
   * [`protocol` MTLCommandQueue](https://developer.apple.com/documentation/metal/mtlcommandqueue)
   * [`protocol` MTLCommandBuffer](https://developer.apple.com/documentation/metal/mtlcommandbuffer)
   * [`protocol` MTLCommandEncoder](https://developer.apple.com/documentation/metal/mtlcommandencoder)
   * [Advanced Command Setup](https://developer.apple.com/documentation/metal/advanced_command_setup)
      * First Steps
         * [CPU and GPU Synchronization `{sample code}`](https://developer.apple.com/documentation/metal/advanced_command_setup/cpu_and_gpu_synchronization)
         * [About Synchronization Events](https://developer.apple.com/documentation/metal/advanced_command_setup/about_synchronization_events)
      * Shareable Events
         * [`protocol` MTLSharedEvent](https://developer.apple.com/documentation/metal/mtlsharedevent)
         * [`class` MTLSharedEventListener](https://developer.apple.com/documentation/metal/mtlsharedeventlistener)
         * [`class` MTLSharedEventHandle](https://developer.apple.com/documentation/metal/mtlsharedeventhandle)
         * [Synchronizing Events Across Multiple Devices](https://developer.apple.com/documentation/metal/advanced_command_setup/synchronizing_events_across_multiple_devices)
         * [Synchronizing Events Between a GPU and the CPU](https://developer.apple.com/documentation/metal/advanced_command_setup/synchronizing_events_between_a_gpu_and_the_cpu)
      * Nonshareable Events
         * [`protocol` MTLEvent](https://developer.apple.com/documentation/metal/mtlevent)
         * [Image Filter Graph with Heaps and Events `{sample code}`](https://developer.apple.com/documentation/metal/advanced_command_setup/image_filter_graph_with_heaps_and_events)
         * [Synchronizing Events Within a Single Device](https://developer.apple.com/documentation/metal/advanced_command_setup/synchronizing_events_within_a_single_device)
      * Fences
         * [Image Filter Graph with Heaps and Fences `{sample code}`](https://developer.apple.com/documentation/metal/resource_objects/image_filter_graph_with_heaps_and_fences)
      * Indirect Command Buffers
         * [Encoding Indirect Command Buffers on the CPU `{sample code}`](https://developer.apple.com/documentation/metal/advanced_command_setup/encoding_indirect_command_buffers_on_the_cpu)
         * [Encoding Indirect Command Buffers on the GPU `{sample code}`](https://developer.apple.com/documentation/metal/advanced_command_setup/encoding_indirect_command_buffers_on_the_gpu)
         * [`protocol` MTLIndirectCommandBuffer](https://developer.apple.com/documentation/metal/mtlindirectcommandbuffer)
         * [`class` MTLIndirectCommandBufferDescriptor](https://developer.apple.com/documentation/metal/mtlindirectcommandbufferdescriptor)
         * [`protocol` MTLIndirectRenderCommand](https://developer.apple.com/documentation/metal/mtlindirectrendercommand)
         * [`struct` MTLIndirectCommandType](https://developer.apple.com/documentation/metal/mtlindirectcommandtype)

### Graphics

   * [Hello Triangle `{sample code}`](https://developer.apple.com/documentation/metal/hello_triangle)
   * [Basic Buffers `{sample code}`](https://developer.apple.com/documentation/metal/basic_buffers)
   * [Basic Texturing `{sample code}`](https://developer.apple.com/documentation/metal/basic_texturing)
   * [protocol MTLRenderCommandEncoder](https://developer.apple.com/documentation/metal/mtlrendercommandencoder)
   * [protocol MTLParallelRenderCommandEncoder](https://developer.apple.com/documentation/metal/mtlparallelrendercommandencoder)
   * [Render Pass](https://developer.apple.com/documentation/metal/render_pass)
      * Descriptor
         * [`class` MTLRenderPassDescriptor](https://developer.apple.com/documentation/metal/mtlrenderpassdescriptor)
      * Render Target
         * [`class` MTLRenderPassAttachmentDescriptor](https://developer.apple.com/documentation/metal/mtlrenderpassattachmentdescriptor)
         * [`class` MTLRenderPassColorAttachmentDescriptor](https://developer.apple.com/documentation/metal/mtlrenderpasscolorattachmentdescriptor)
         * [`class` MTLRenderPassColorAttachmentDescriptorArray](https://developer.apple.com/documentation/metal/mtlrenderpasscolorattachmentdescriptorarray)
         * [`class` MTLRenderPassDepthAttachmentDescriptor](https://developer.apple.com/documentation/metal/mtlrenderpassdepthattachmentdescriptor)
         * [`class` MTLRenderPassStencilAttachmentDescriptor](https://developer.apple.com/documentation/metal/mtlrenderpassstencilattachmentdescriptor)
      * Programmable Sample Positions
         * [Using Programmable Sample Positions](https://developer.apple.com/documentation/metal/render_pass/using_programmable_sample_positions)
         * [Handling MSAA Depth with Programmable Sample Positions](https://developer.apple.com/documentation/metal/render_pass/handling_msaa_depth_with_programmable_sample_positions)
      * Dependency Viewing
         * [Seeing a Frame's Render Passes with the Dependency Viewer](https://developer.apple.com/documentation/metal/render_pass/seeing_a_frame_s_render_passes_with_the_dependency_viewer)
      * Sample Code
        * [Deferred Lighting `{sample code}`](https://developer.apple.com/documentation/metal/deferred_lighting)
   * [Render Pipeline](https://developer.apple.com/documentation/metal/render_pipeline)
      * State & Descriptor
         * [`protocol` MTLRenderPipelineState](https://developer.apple.com/documentation/metal/mtlrenderpipelinestate)
         * [`class` MTLRenderPipelineDescriptor](https://developer.apple.com/documentation/metal/mtlrenderpipelinedescriptor)
      * Color
         * [`class` MTLRenderPipelineColorAttachmentDescriptor](https://developer.apple.com/documentation/metal/mtlrenderpipelinecolorattachmentdescriptor)
         * [`class` MTLRenderPipelineColorAttachmentDescriptorArray](https://developer.apple.com/documentation/metal/mtlrenderpipelinecolorattachmentdescriptorarray)
      * Depth and Stencil
         * [`protocol` MTLDepthStencilState](https://developer.apple.com/documentation/metal/mtldepthstencilstate)
         * [`class` MTLDepthStencilDescriptor](https://developer.apple.com/documentation/metal/mtldepthstencildescriptor)
         * [`class` MTLStencilDescriptor](https://developer.apple.com/documentation/metal/mtlstencildescriptor)
      * Tile Shading
         * [`class` MTLTileRenderPipelineDescriptor](https://developer.apple.com/documentation/metal/mtltilerenderpipelinedescriptor)
         * [`class` MTLTileRenderPipelineColorAttachmentDescriptor](https://developer.apple.com/documentation/metal/mtltilerenderpipelinecolorattachmentdescriptor)
         * [`class` MTLTileRenderPipelineColorAttachmentDescriptorArray](https://developer.apple.com/documentation/metal/mtltilerenderpipelinecolorattachmentdescriptorarray)
      * Statistics Viewing
         * [Viewing Pipeline Statistics of a Draw](https://developer.apple.com/documentation/metal/render_pipeline/viewing_pipeline_statistics_of_a_draw)
         * [Viewing Performance Metrics with GPU Counters](https://developer.apple.com/documentation/metal/render_pipeline/viewing_performance_metrics_with_gpu_counters)
   * [Vertex Data](https://developer.apple.com/documentation/metal/vertex_data)
      * Vertex Data
         * [Inspecting Vertices with the Geometry Viewer](https://developer.apple.com/documentation/metal/vertex_data/inspecting_vertices_with_the_geometry_viewer)
         * [`class` MTLVertexDescriptor](https://developer.apple.com/documentation/metal/mtlvertexdescriptor)
         * [`class` MTLVertexAttribute](https://developer.apple.com/documentation/metal/mtlvertexattribute)
         * [`class` MTLVertexAttributeDescriptor](https://developer.apple.com/documentation/metal/mtlvertexattributedescriptor)
         * [`class` MTLVertexAttributeDescriptorArray](https://developer.apple.com/documentation/metal/mtlvertexattributedescriptorarray)
         * [`class` MTLVertexBufferLayoutDescriptor](https://developer.apple.com/documentation/metal/mtlvertexbufferlayoutdescriptor)
         * [`class` MTLVertexBufferLayoutDescriptorArray](https://developer.apple.com/documentation/metal/mtlvertexbufferlayoutdescriptorarray)
      * Model Data
         * [`class` MTKMesh](https://developer.apple.com/documentation/metalkit/mtkmesh)
         * [`class` MTKMeshBuffer](https://developer.apple.com/documentation/metalkit/mtkmeshbuffer)
         * [`class` MTKMeshBufferAllocator](https://developer.apple.com/documentation/metalkit/mtkmeshbufferallocator)
         * [`class` MTKSubmesh](https://developer.apple.com/documentation/metalkit/mtksubmesh)
         * [Conversion Functions](https://developer.apple.com/documentation/metalkit/conversion_functions)
         * [Model Errors](https://developer.apple.com/documentation/metalkit/model_errors)
   * [Presentation Objects](https://developer.apple.com/documentation/metal/presentation_objects)
      * Metal Drawables
         * [`protocol` MTLDrawable](https://developer.apple.com/documentation/metal/mtldrawable)
         * [`protocol` CAMetalDrawable](https://developer.apple.com/documentation/quartzcore/cametaldrawable)
      * MetalKit View
         * [`class` MTKView](https://developer.apple.com/documentation/metalkit/mtkview)
         * [`protocol` MTKViewDelegate](https://developer.apple.com/documentation/metalkit/mtkviewdelegate)
      * Core Animation Layer
         * [`class` CAMetalLayer](https://developer.apple.com/documentation/quartzcore/cametallayer)

### Parallel Computation

   * [Hello Compute `{sample code}`](https://developer.apple.com/documentation/metal/hello_compute)
   * [About Threads and Threadgroups](https://developer.apple.com/documentation/metal/about_threads_and_threadgroups)
   * [Calculating Threadgroup and Grid Sizes](https://developer.apple.com/documentation/metal/calculating_threadgroup_and_grid_sizes)
   * [`class` MTLComputePipelineDescriptor](https://developer.apple.com/documentation/metal/mtlcomputepipelinedescriptor)
   * [`protocol` MTLComputePipelineState](https://developer.apple.com/documentation/metal/mtlcomputepipelinestate)
   * [`protocol` MTLComputeCommandEncoder](https://developer.apple.com/documentation/metal/mtlcomputecommandencoder)

### Custom Functions

   * [GPU Functions & Libraries](https://developer.apple.com/documentation/metal/gpu_functions_libraries)
      * Functions
         * [About the Metal Shading Language Filename Extension](https://developer.apple.com/documentation/metal/gpu_functions_libraries/about_the_metal_shading_language_filename_extension)
         * [Resolving Shader Issues with the Shader Debugger](https://developer.apple.com/documentation/metal/gpu_functions_libraries/resolving_shader_issues_with_the_shader_debugger)
         * [Optimizing Performance with the Shader Profiler](https://developer.apple.com/documentation/metal/gpu_functions_libraries/optimizing_performance_with_the_shader_profiler)
         * [`protocol` MTLFunction](https://developer.apple.com/documentation/metal/mtlfunction)
         * [`class` MTLFunctionConstant](https://developer.apple.com/documentation/metal/mtlfunctionconstant)
         * [`class` MTLFunctionConstantValues](https://developer.apple.com/documentation/metal/mtlfunctionconstantvalues)
      * Libraries
         * [Building a Library with Metal's Command-Line Tools](https://developer.apple.com/documentation/metal/gpu_functions_libraries/building_a_library_with_metal_s_command-line_tools)
         * [`protocol` MTLLibrary](https://developer.apple.com/documentation/metal/mtllibrary)
         * [`class` MTLCompileOptions](https://developer.apple.com/documentation/metal/mtlcompileoptions)
      * Input/Output Data
         * [`class` MTLStageInputOutputDescriptor](https://developer.apple.com/documentation/metal/mtlstageinputoutputdescriptor)
         * [`class` MTLAttribute](https://developer.apple.com/documentation/metal/mtlattribute)
         * [`class` MTLAttributeDescriptor](https://developer.apple.com/documentation/metal/mtlattributedescriptor)
         * [`class` MTLAttributeDescriptorArray](https://developer.apple.com/documentation/metal/mtlattributedescriptorarray)
         * [`class` MTLBufferLayoutDescriptor](https://developer.apple.com/documentation/metal/mtlbufferlayoutdescriptor)
         * [`class` MTLBufferLayoutDescriptorArray](https://developer.apple.com/documentation/metal/mtlbufferlayoutdescriptorarray)
      * Reflection Data
         * [`struct` MTLPipelineOption](https://developer.apple.com/documentation/metal/mtlpipelineoption)
         * [`class` MTLComputePipelineReflection](https://developer.apple.com/documentation/metal/mtlcomputepipelinereflection)
         * [`class` MTLRenderPipelineReflection](https://developer.apple.com/documentation/metal/mtlrenderpipelinereflection)
         * [`class` MTLArgument](https://developer.apple.com/documentation/metal/mtlargument)
         * [`class` MTLType](https://developer.apple.com/documentation/metal/mtltype)
         * [`class` MTLStructType](https://developer.apple.com/documentation/metal/mtlstructtype)
         * [`class` MTLStructMember](https://developer.apple.com/documentation/metal/mtlstructmember)
         * [`class` MTLArrayType](https://developer.apple.com/documentation/metal/mtlarraytype)
         * [`class` MTLPointerType](https://developer.apple.com/documentation/metal/mtlpointertype)
         * [`class` MTLTextureReferenceType](https://developer.apple.com/documentation/metal/mtltexturereferencetype)

### Resource Management

   * [`protocol` MTLBlitCommandEncoder](https://developer.apple.com/documentation/metal/mtlblitcommandencoder)
   * [Resource Objects](https://developer.apple.com/documentation/metal/resource_objects)
      * First Steps
         * [Setting Resource Storage Modes](https://developer.apple.com/documentation/metal/resource_objects/setting_resource_storage_modes)
         * [`protocol` MTLResource](https://developer.apple.com/documentation/metal/mtlresource)
      * Buffers
         * [Basic Buffers `{sample code}`](https://developer.apple.com/documentation/metal/basic_buffers)
         * [`protocol` MTLBuffer](https://developer.apple.com/documentation/metal/mtlbuffer)
         * [`class` MTLPipelineBufferDescriptor](https://developer.apple.com/documentation/metal/mtlpipelinebufferdescriptor)
         * [`class` MTLPipelineBufferDescriptorArray](https://developer.apple.com/documentation/metal/mtlpipelinebufferdescriptorarray)
      * Textures
         * [Basic Texturing `{sample code}`](https://developer.apple.com/documentation/metal/basic_texturing)
         * [About Color-Renderable Pixel Format Sizes](https://developer.apple.com/documentation/metal/resource_objects/about_color-renderable_pixel_format_sizes)
         * [`protocol` MTLTexture](https://developer.apple.com/documentation/metal/mtltexture)
         * [`class` MTLTextureDescriptor](https://developer.apple.com/documentation/metal/mtltexturedescriptor)
         * [`class` MTKTextureLoader](https://developer.apple.com/documentation/metalkit/mtktextureloader)
         * [`class` MTLSharedTextureHandle](https://developer.apple.com/documentation/metal/mtlsharedtexturehandle)
         * [`enum` MTLPixelFormat](https://developer.apple.com/documentation/metal/mtlpixelformat)
      * Samplers
         * [`protocol` MTLSamplerState](https://developer.apple.com/documentation/metal/mtlsamplerstate)
         * [`class` MTLSamplerDescriptor](https://developer.apple.com/documentation/metal/mtlsamplerdescriptor)
      * Resource Heaps
         * [Image Filter Graph with Heaps and Fences `{sample code}`](https://developer.apple.com/documentation/metal/resource_objects/image_filter_graph_with_heaps_and_fences)
         * [`protocol` MTLHeap](https://developer.apple.com/documentation/metal/mtlheap)
         * [`class` MTLHeapDescriptor](https://developer.apple.com/documentation/metal/mtlheapdescriptor)
         * [`protocol` MTLFence](https://developer.apple.com/documentation/metal/mtlfence)
         * [`struct` MTLSizeAndAlign](https://developer.apple.com/documentation/metal/mtlsizeandalign)
      * Argument Buffers
         * [About Argument Buffers](https://developer.apple.com/documentation/metal/resource_objects/about_argument_buffers)
         * [Basic Argument Buffers `{sample code}`](https://developer.apple.com/documentation/metal/resource_objects/basic_argument_buffers)
         * [Argument Buffers with Arrays and Resource Heaps `{sample code}`](https://developer.apple.com/documentation/metal/resource_objects/argument_buffers_with_arrays_and_resource_heaps)
         * [Argument Buffers with GPU Encoding `{sample code}`](https://developer.apple.com/documentation/metal/resource_objects/argument_buffers_with_gpu_encoding)
         * [Dynamic Terrain with Argument Buffers `{sample code}`](https://developer.apple.com/documentation/metal/resource_objects/dynamic_terrain_with_argument_buffers)
         * [Indexing Argument Buffers](https://developer.apple.com/documentation/metal/resource_objects/indexing_argument_buffers)
         * [Tracking the Resource Residency of Argument Buffers](https://developer.apple.com/documentation/metal/resource_objects/tracking_the_resource_residency_of_argument_buffers)
         * [`protocol` MTLArgumentEncoder](https://developer.apple.com/documentation/metal/mtlargumentencoder)
         * [`class` MTLArgumentDescriptor](https://developer.apple.com/documentation/metal/mtlargumentdescriptor)
   * [Resource Dimensions](https://developer.apple.com/documentation/metal/resource_dimensions)

### Tools

   * [Tools, Profiling, and Debugging](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging)
      * Files and Libraries
         * [About the Metal Shading Language Filename Extension](https://developer.apple.com/documentation/metal/gpu_functions_libraries/about_the_metal_shading_language_filename_extension)
         * [Building a Library with Metal's Command-Line Tools](https://developer.apple.com/documentation/metal/gpu_functions_libraries/building_a_library_with_metal_s_command-line_tools)
      * Frame Capture
         * [Metal GPU Capture](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/metal_gpu_capture)
            * [Configuring the GPU Frame Capture and Metal API Validation Tools](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/metal_gpu_capture/configuring_the_gpu_frame_capture_and_metal_api_validation_tools)
            * [Assigning a Default Capture Scope](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/metal_gpu_capture/assigning_a_default_capture_scope)
            * [Performing a GPU Capture Programmatically](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/metal_gpu_capture/performing_a_gpu_capture_programmatically)
            * [Performing a GPU Capture from the Debug Bar](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/metal_gpu_capture/performing_a_gpu_capture_from_the_debug_bar)
            * [Performing a GPU Capture from a Breakpoint](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/metal_gpu_capture/performing_a_gpu_capture_from_a_breakpoint)
            * [`class` MTLCaptureManager](https://developer.apple.com/documentation/metal/mtlcapturemanager)
            * [`protocol` MTLCaptureScope](https://developer.apple.com/documentation/metal/mtlcapturescope)
         * [Labeling Metal Objects and Commands](https://developer.apple.com/documentation/metal/labeling_metal_objects_and_commands)
         * [Seeing a Frame's Render Passes with the Dependency Viewer](https://developer.apple.com/documentation/metal/render_pass/seeing_a_frame_s_render_passes_with_the_dependency_viewer)
      * Debugging
         * [Inspecting Vertices with the Geometry Viewer](https://developer.apple.com/documentation/metal/vertex_data/inspecting_vertices_with_the_geometry_viewer)
         * [Resolving Shader Issues with the Shader Debugger](https://developer.apple.com/documentation/metal/gpu_functions_libraries/resolving_shader_issues_with_the_shader_debugger)
      * Profiling and Metrics
         * [GPU Activity Monitors](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/gpu_activity_monitors)
            * [Monitoring Your App's Graphics Activity](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/gpu_activity_monitors/monitoring_your_app_s_graphics_activity)
            * [Monitoring Your Mac's GPU Activity](https://developer.apple.com/documentation/metal/tools_profiling_and_debugging/gpu_activity_monitors/monitoring_your_mac_s_gpu_activity)
         * [Optimizing Performance with the Shader Profiler](https://developer.apple.com/documentation/metal/gpu_functions_libraries/optimizing_performance_with_the_shader_profiler)
         * [Viewing Performance Metrics with GPU Counters](https://developer.apple.com/documentation/metal/render_pipeline/viewing_performance_metrics_with_gpu_counters)
         * [Viewing Pipeline Statistics of a Draw](https://developer.apple.com/documentation/metal/render_pipeline/viewing_pipeline_statistics_of_a_draw)

### Cookbook

   * [Deferred Lighting `{sample code}`](https://developer.apple.com/documentation/metal/deferred_lighting)
   * [Reflections with Layer Selection `{sample code}`](https://developer.apple.com/documentation/metal/reflections_with_layer_selection)
   * [LOD with Function Specialization `{sample code}`](https://developer.apple.com/documentation/metal/lod_with_function_specialization)

### Interoperability

   * [Mixing Metal and OpenGL Rendering in a View `{sample code}`](https://developer.apple.com/documentation/metal/mixing_metal_and_opengl_rendering_in_a_view)   

## 

## [MetalKit](https://developer.apple.com/documentation/metalkit)

   * View Management
      * [`class` MTKView](https://developer.apple.com/documentation/metalkit/mtkview)
      * [`protocol` MTKViewDelegate](https://developer.apple.com/documentation/metalkit/mtkviewdelegate)
   * Texture Loading
      * [`class` MTKTextureLoader](https://developer.apple.com/documentation/metalkit/mtktextureloader)
   * Model Handling
      * [`class` MTKMesh](https://developer.apple.com/documentation/metalkit/mtkmesh)
      * [`class` MTKMeshBuffer](https://developer.apple.com/documentation/metalkit/mtkmeshbuffer)
      * [`class` MTKMeshBufferAllocator](https://developer.apple.com/documentation/metalkit/mtkmeshbufferallocator)
      * [`class` MTKSubmesh](https://developer.apple.com/documentation/metalkit/mtksubmesh)
      * [Conversion Functions](https://developer.apple.com/documentation/metalkit/conversion_functions)
      * [Model Errors](https://developer.apple.com/documentation/metalkit/model_errors)
   * Reference
      * [MetalKit Functions](https://developer.apple.com/documentation/metalkit/metalkit_functions)
      * [MetalKit Data Types](https://developer.apple.com/documentation/metalkit/metalkit_data_types)

## 

## [Metal Performance Shaders](https://developer.apple.com/documentation/metalperformanceshaders)

   * Fundamentals
      * [The MPSKernel Class](https://developer.apple.com/documentation/metalperformanceshaders/the_mpskernel_class)
      * [Tuning Hints](https://developer.apple.com/documentation/metalperformanceshaders/tuning_hints)
   * [Image Filters](https://developer.apple.com/documentation/metalperformanceshaders/image_filters)
   * Neural Networks
      * [`class` MPSImage](https://developer.apple.com/documentation/metalperformanceshaders/mpsimage)
      * [`class` MPSTemporaryImage](https://developer.apple.com/documentation/metalperformanceshaders/mpstemporaryimage)
      * [Objects that Simplify the Creation of Neural Networks](https://developer.apple.com/documentation/metalperformanceshaders/objects_that_simplify_the_creation_of_neural_networks)
      * [Convolutional Neural Network Kernels](https://developer.apple.com/documentation/metalperformanceshaders/convolutional_neural_network_kernels)
      * [Recurrent Neural Networks](https://developer.apple.com/documentation/metalperformanceshaders/recurrent_neural_networks)
   * [Matrices and Vectors](https://developer.apple.com/documentation/metalperformanceshaders/matrices_and_vectors)
   * Ray Tracing
      * [Metal for Accelerating Ray Tracing `{sample code}`](https://developer.apple.com/documentation/metalperformanceshaders/metal_for_accelerating_ray_tracing)
      * [`class` MPSRayIntersector](https://developer.apple.com/documentation/metalperformanceshaders/mpsrayintersector)
      * [`class` MPSAccelerationStructureGroup](https://developer.apple.com/documentation/metalperformanceshaders/mpsaccelerationstructuregroup)
      * [`class` MPSInstanceAccelerationStructure](https://developer.apple.com/documentation/metalperformanceshaders/mpsinstanceaccelerationstructure)
      * [`class` MPSTriangleAccelerationStructure](https://developer.apple.com/documentation/metalperformanceshaders/mpstriangleaccelerationstructure)
      * [`class` MPSAccelerationStructure](https://developer.apple.com/documentation/metalperformanceshaders/mpsaccelerationstructure)
   * Kernel Base Classes
      * [`class` MPSKernel](https://developer.apple.com/documentation/metalperformanceshaders/mpskernel)
   * Keyed Archivers
      * [`class` NSKeyedArchiver](https://developer.apple.com/documentation/foundation/nskeyedarchiver)
      * [`class` MPSKeyedUnarchiver](https://developer.apple.com/documentation/metalperformanceshaders/mpskeyedunarchiver)
      * [`protocol` MPSDeviceProvider](https://developer.apple.com/documentation/metalperformanceshaders/mpsdeviceprovider)
   * Reference
      * [MetalPerformanceShaders Structures](https://developer.apple.com/documentation/metalperformanceshaders/metalperformanceshaders_structures)
      * [MetalPerformanceShaders Enumerations](https://developer.apple.com/documentation/metalperformanceshaders/metalperformanceshaders_enumerations)
      * [MetalPerformanceShaders Constants](https://developer.apple.com/documentation/metalperformanceshaders/metalperformanceshaders_constants)
      * [MetalPerformanceShaders Functions](https://developer.apple.com/documentation/metalperformanceshaders/metalperformanceshaders_functions)
      * [MetalPerformanceShaders Data Types](https://developer.apple.com/documentation/metalperformanceshaders/metalperformanceshaders_data_types)

## 

## See Also

* [Metal Programming Guide](https://developer.apple.com/library/content/documentation/Miscellaneous/Conceptual/MetalProgrammingGuide/Introduction/Introduction.html)
* [Metal Shading Language
Specification](https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf)
* [Metal Best Practices Guide](https://developer.apple.com/library/content/documentation/3DDrawing/Conceptual/MTLBestPracticesGuide/index.html)
* [Metal Feature Set Tables](https://developer.apple.com/metal/Metal-Feature-Set-Tables.pdf)
* [Metal sample code](https://developer.apple.com/search/?q=metal&type=Sample%20Code)
* [Metal sample code (old)](https://developer.apple.com/library/archive/navigation/#section=Technologies&topic=Metal)
* [Metal videos](https://developer.apple.com/videos/metal/)
* [Model I/O](https://developer.apple.com/documentation/modelio)
