# Performance Analysis 
The first step before optimization is to understand the performance of the application in greater depth.  To accomplish this on the HSA Stack, good results can be obtained using application timers in addition to the HSA Profiler tool.  

For detailed instructions on how to install and use the HSA Profiler, here's a link to its project page:  
[[https://github.com/HSAFoundation/HSA-Profiler-AMD]]


# Tuning Strategies, Suggestions, and Tips
## General suggestions
* Add lightweight timers to measure the time taken for every kernel launch, and then ensure that the first kernel launch is not skewing the results.  Sometimes (especially with new SW) the first kernel launch takes an order of magnitude longer
* Ensure that the timers are measuring solely the kernel launch until completion – from when the doorbell is rung until when the completion signal is received (over N iterations).   HSAIL-RT API calls such as setting up the queues, creating/finalizing the program, allocating the kernargs can be done once and re-used, and do not need to be in the critical dispatch loop.  Dispatch should consist of writing arguments to a pre-allocated kerargs block, writing the dispatch information to the AQL packet, and using the HSA APIs to make the AQL packet visible in the queue.  Thread-Local-Storage (TLS) can be an efficient way to handle memory management for code objects and kernargs.  See also the C++11 feature "call_once" to handle one-time initialization.  AQL packets can be written directly into the queue.  
* Try the HSA Profiler’s tracing tool (sprofile --hsatrace) to check if your kernels are indeed running back-to-back (if that is what’s expected).  Then, investigate what can be gathered by the profiler using the performance counter mode (--hsapmc) – Gopal is seeing some issues with this, but it is still worth a try.  

## Experiment with different memory coherency types (Kaveri-only)
On Kaveri architectures, one performance tuning knob to try is to change the memory coherency type for the application.  To accomplish this, the runtime exposes the hsa_amd_coherency_set_type() function, which can set an agent to use either of the following values:  
* HSA_AMD_COHERENCY_TYPE_COHERENT
* HSA_AMD_COHERENCY_TYPE_NONCOHERENT 

[more details to follow]