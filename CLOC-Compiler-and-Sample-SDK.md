### Introduction ###

CLOC (CL Offline Compiler) is a script that helps developers to easily take advantage of HSA accelerators (like GPUs) by writing the host code (running on CPU device) and kernel (running on HSA accelerator device). To keep things simple, we have taken OpenCL-like language to write the kernel and compile into HSAIL/BRIG. This can be loaded and launched on the device using the host program. This is an effort to encourage developers to write simple applications which can show the power of HSA features on AMD platforms.

HSA Foundation has released the CLOC tool (along with required binaries to build the HSAIL/BRIG files from kernels) along with samples. 

### CLOC utility to run complete HSA programs

To build a complete HSA program using the CLOC tool, perform the following steps:

1. Download the CLOC utility from the HSA Foundation web site - GITHUB: https://github.com/HSAFoundation/CLOC
2. Download the open source (https://github.com/HSAFoundation/HSAIL-HLC-Development) compiler which is called by the CLOC to generate HSAIL/BRIG. For samples/example, we have used open source compiler, which we could also use the closed source HSAIL code generator (https://github.com/HSAFoundation/HSAIL-HLC-Stable).
2. Write the host program using C++ and using the HSAIL Runtime APIs directly to create the kernel, setting the parameters and launching the kernel. You can use the OKRA interface to HSAIL RT (a layer over HSAIL RT) to  abstract out the lower level details of HSAIL RT APIs. The OKRA interface can be downloaded at https://github.com/HSAFoundation/Okra-Interface-to-HSA-Device
3. Create the kernel HSAIL/BRIG using the CLOC script
4. Build the host program using native C++ compiler (GCC). Link the OKRA runtime library.

### An Example 

Suppose you wish to write an HSA program using CLOC and host CPP program to compute sum of two vectors of numbers. This operation is inherently parallel: the addition of corresponding vector elements can be performed in parallel by individual GPU threads. This is a classic case in which the power of GPU compute can be utilized.

**The kernel code:**

The first step is to write the kernel using OpenCL. This would be:

`kernel void test(global int *a, global int *b, global int *sum)   
{    
  int id = get_global_id(0);   
  sum[id] = a[id] + b[id];    
}   
`

As we can see the above kernel just adds the elements of two input vectors and puts the sum into another vector. The host would create these three vectors and pass the pointers into this kernel. This kernel computes the sum of the vectors. 

We can use the CLOC utility on this kernel to create the HSAIL/BRIG format.

`amd@msdnkv69:~/CLOC/CLOC/example/vector_copy$ ./cloc -p ~/Prakash/BenTest/bin/D2/ -hsail vector_copy.cl`   
`Info:  Version:        0.6`   
`Info:  OpenCL file:    /home/amd/CLOC/CLOC/example/vector_copy/vector_copy.cl`   
`Info:  Output file:    /home/amd/CLOC/CLOC/example/vector_copy/vector_copy.hsail`   
`Info:  Run date:       Wed Jul 30 16:29:48 IST 2014`   
`Info:  Compile(clc)    cl --> bc ...`   
`Info:  Disassmbl(llvm-as)      bc --> ll ...`   
`Info:  Link(llvm-link) bc --> lnkd.bc ...`   
`Info:  Optimize(opt)   lnkd.bc --> opt.bc ...`   
`Info:  llc arch=hsail  opt.bc --> brig ...`   
`Info:  hsailasm        brig --> vector_copy.hsail ...`   
`Info:  Done`   

Now, we have the HSAIL program for this kernel, which can be used in the host side.

**Host Program:**   

Let us look at the host side of this program. We will show this example by using the OKRA interface to HSAIL RT. The OKRA APIs is just a layer over HSAIL RT APIs for simpler usage. The host program has to do the following:

1. Create the OKRA context giving 

        OkraContext *context = OkraContext::Create();
        if (context == NULL) {cout << "...unable to create context\n"; exit(-1);}

2. Create the "kernel" from the HSAIL source that we generated in the previous section by 

        string sourceFileName = "vector_copy.hsail";
        char* vcopySource = buildStringFromSourceFile(sourceFileName);

        OkraContext::Kernel *kernel = context->createKernel(vcopySource, "&run");
        if (kernel == NULL) {cout << "...unable to create kernel\n"; exit(-1);}

3. Create and register the vectors that are to be used for computing the vector additions:

        context->registerArrayMemory(vecA, NUMELEMENTS * sizeof(float));       
        context->registerArrayMemory(vecB,  NUMELEMENTS * sizeof(float));
        context->registerArrayMemory(vecS,  NUMELEMENTS * sizeof(float));  

4. Set the arguments to the kernel. We need to set the pointers of three arrays in the same order as in the kernel:
        kernel->clearArgs();
        kernel->pushPointerArg(vecA);
        kernel->pushPointerArg(vecB);
        kernel->pushPointerArg(vecS);

5. Set the "NDRange" of the kernel using global and local dimensions of the kernel execution


        size_t globalDims[] = {NUMELEMENTS};  
        size_t localDims[] = {NUMELEMENTS};
        kernel->setLaunchAttributes(1, globalDims, localDims);  // 1 dimension

6. Dispatch the kernel synchronously to the device and wait for the device to complete execution

           kernel->dispatchKernelWaitComplete();

7. Finally, check for the results from the kernel execution

The complete C++ program for this sample can be seen in the SDK supplied along with this CLOC utility.

### CLOC samples:

You can also have a look at the samples given in the CLOC repo. There are SIX samples. Each of these samples contain the host CPP file and a CL file (which has the kernel). CPP file uses OKRA interfaces to create the context and launch the kernel. The CLOC utility is used to convert this kernel CL file to HSAIL/BRIG format. The CLOC uses D2 open source compiler downloadable from GITHUB. There are scripts to build the samples and run the same. Let us look at MatMul, matrix multiplication example:

It has the kernel:

 `kernel int matmul(global int *A, global int *B, global int *C, global int *N1, global int *P1) {`
   `int i = get_global_id(0);`
   `int j = get_global_id(1);`
   `int k;`
   `int P = *P1;`
   `int N = *N1;`

`// C[i][j]  for given i and j`

   `C[i*P+j] = 0;`
   `for (k=0;k<N;k++)`
      `C[i*P+j] += A[i*N+k] * B[k*P+j];`
`}`

The above kernel computes the product of two matrices A (dimension MxN) and B (dimension NXP) and puts the result in matrix C (dimension MXP). The above kernel for a workitem, computes one element of the product matrix C[i][j] in parallel. Since each of these elements can be computed independently, all the M*P elements are computed by individual work items. We have created two dimensional NDRANGE for this example with dimensions size MXP. Rest of the host program should be simple enough to understand. This kernel is compiled to HSAIL and loaded by the host program. 


### Conclusions :

This CLOC utility just illustrates the usage of HSA programs using OpenCL-like language to write the kernels. It also demonstrates that HSA is a standalone stack and does not require the runtime of any other language runtime (such as OpenCL runtime). One only needs to compile the kernel source into an HSAIL program. If one can write the HSAIL program directly, then one does not even need the device compiler.

However, this simple utility cannot address all the features of OpenCL, such as handling images, global offsets, and global variables.  Supporting these features requires the OpenCL run-time.