# Day 54 Virtualizatoin & cloud 
- Servers Before Virtualizaoin:
  - There was a one-to-one relationship between physical server and an operating system
  - In the operating system, apps providing services (web server, email server, etc) would run.
  - One physical server would be used for each service.
    - this is inefficint for many reasons:
      - Each physical server is expensive and takes up space, power, etc.
      - The resources on each physical server (CPU, RAM, storage, NIC) are typically under-used    

 - Virtualizatoin
   - Virtullizatoin allows us to break the one-to-one relationship of hardware to OS, allowing mulitiple OS's to run a single physical server
   - Each instance is called a **VM (Virtual Machine)**
   - A ***hypervisor*** is used to manage and allocate the hardware resources (CPU, RAM, etc) to each VM
     - hypervisor's are also calle VMM (Virtual Machine Monitor)
     
   - Type 1 Hypervisor:
     - The type of hypervisro which runs diretly on top of the hardware .
       - ex. VMware ESXI, Microsoft Hyper-V
     - Type 1 is a also called bare-metal hypervisors because they run directly on the hardware (metal) [ aka native hypervisor]
     - This is the type of hypervisor used in data center environments, because the actual hypervisor itself requries less resources to operate/run. -> more avalible resources
  
   - Type 2 Hypervisor:
     - Type 2 hypervisor run as a program on an operating system like a regular computer program.
       - ex. VMware Workstation, Oracle VirtualBox, etc
     - The os running directly on the hardware is called the *Host OS*, and the OS runnin in the VM is called a *Guest OS*.
     - Type 2 is also clled hosted hypervisor
     - Type 2 is rarely used in data center environments, it is mainly used on personal devices
       - ex. if a mac/linux user needs to run an app that is only supported on windows, or vice versa.   
