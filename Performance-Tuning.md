# Performance Analysis 
The first step before optimization is to understand the performance of the application in greater depth.  To accomplish this on the HSA Stack, good results can be obtained using application timers in addition to the HSA Profiler tool.  

For detailed instructions on how to install and use the HSA Profiler, here's a link to its project page:  
[[https://github.com/HSAFoundation/HSA-Profiler-AMD]]


# Tuning Strategies, Suggestions, and Tips
## Experiment with different memory coherency types (Kaveri-only)
On Kaveri architectures, one performance tuning knob to try is to change the memory coherency type for the application.  To accomplish this, the runtime exposes the hsa_amd_coherency_set_type() function, which can set an agent to use either of the following values:  
* HSA_AMD_COHERENCY_TYPE_COHERENT
* HSA_AMD_COHERENCY_TYPE_NONCOHERENT 

[more details to follow]