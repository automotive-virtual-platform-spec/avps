.. role:: underline
    :class: underline

============================================
Automotive Virtual Platform - Requirements
============================================

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC 2119].

Architecture
----------------

The intended applicability of this specification is any type of computer
systems inside of vehicles, a.k.a. Electronic Control Units (ECUs).

There are no other assumptions about the high-level system architecture
at this time.

Conformance to specification
--------------------------------

**Optional features vs. optional requirements.**

| The intention of a standard is to maximize compatibility. For that
  reason, it is important to discuss how to interpret conformance
  (compliance) to this specification. The specification might in its
  current state be used either as guidance or as firm requirements,
  depending on project agreements. In an actual
| automotive end-product, there of course also remains the freedom to
  agree on deviations among partners, so the intention of this chapter
  is not to prescribe project agreements, but only to define what it
  means to follow, or be compliant with this specification.

| Several chapters essentially say: “if this feature is implemented…
  then it shall be implemented as follows”. The inclusion of this
  feature is optional, but adherence to the requirements is not. Note
  first that this is the feature of the virtualization platform, not the
  feature of an end-user product. Another way to understand this is that
  if the mentioned feature exists (in a compliant implementation) then
  it shall not be
| implemented in an alternative or incompatible way (an exception should
  only be made if this is explicitly offered in addition to the
  specified way).

The specification may also list some features as mandatory. End-user
products are, as noted, free to include or omit any features, so the
intention here is only to say that if a virtual platform implementation
(wants to claim that it follows the specification, then those features
must be available. While not every such feature might be used in an
end-user product, fulfilling the specification means they exist and are
already implemented as part of the platform implementation, and are
being offered by the hypervisor implementation / virtual platform, to
the buyer/user of that platform.

Virtualization support in hardware
--------------------------------------

When running on hardware that supports it, then the virtualization
hardware support for things like interrupts and timers, performance
monitoring, GPU, etc., are generally encouraged to be used. But it
should avoid contradicting the standard APIs as listed here. If in
doubt, the virtual platform shall follow the specification (provide the
feature as specified) and perhaps provide alternatives in addition to it
(see previous discussion Optional features vs. optional requirements).
In some cases, there is no conflict

because the optimized hardware support might be used “below the API”, in
other words in the implementation of the virtual platform components
while still fulfilling the specified API.

Whenever any conflict arises between specific hardware support for
virtualization and the standard virtual platform API, then we strongly
encourage raising this for community discussion to affect future
versions of the specification. It might be possible, through
collaboration, to adjust APIs so that these optimizations can be used,
when the hardware supports it. And if this is not possible, then a
specification like this can still explicitly document alternative
acceptable solutions, rather than non-standard optimizations being
deployed with undocumented/unknown consequences for portability and
other concerns.

Hardware emulation
----------------------

A virtualization platform may deal with the emulation of hardware
features for various reasons. Lacking explicit support in the hardware,
it might be the only way to implement hardware device sharing. In
particular, we want to note that for less capable hardware, the
hypervisor (or corresponding part of virtual platform) may need to
implement emulation of some hardware features that it does not have but
which are available on other hardware. It would typically provide much
lower performance, but if semantic compatibility can be achieved with
the virtual platform as it is specified in this document, then this
still supports portability and integration concerns.

General system
--------------

Booting guest virtual machines
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Discussion:**

| A boot protocol is an agreed way to boot an operating system kernel on
  hardware or virtual hardware. It provides information to OSes about
  the available hardware, usually by providing a device tree
| description. Certain hardware specifics are provided in an
  abstract/independent way by the hypervisor (or, typically, by the
  initial boot loader on real hardware). These can be base services like
  real-time clock, wake-up reason, etc.

Outside of the PC world, boot details have traditionally been very
hardware/platform specific.

The Embedded Base Boot Requirements (EBBR) specification from ARM.. unicode:: U+00AE has
provided a reasonable outline for a boot protocol that can also be
implemented on a virtual platform. The EBBR specification defines the
use of UEFI APIs as the way to do this.

A small subset of UEFI APIs is sufficient for this task and it is not
too difficult to handle. Some systems running in VMs do not implement
the EBBR protocol (e.g. ported legacy AUTOSAR.. unicode:: U+00AE Classic based systems and
other RTOS guests). These are typically implemented using a compile-time
definition of the hardware platform. It is therefore expected that some
of the code needs to be adjusted when porting such systems to a virtual
platform. However, requiring EBBR is a stable basis for operating
systems that can use it.

We expect two categories of boot information handling:

1) Static setup: The hypervisor exposes the devices at statically
defined addresses. This allows the system integrator to incorporate the
relevant devices into the guest at compile time and configure the
hypervisor indirectly. Thus, an explicit exposed device configuration
provides a consistent basis between the compile time configuration of
the guest and the environment exposed to the guest by the hypervisor at
runtime.

This is beneficial when dealing with specialized, small footprint OS
which commonly do not process platform specific information at boot-time
or when using manual or fully automatized SW configuration frameworks as
common for pre-compile configuration of AUTOSAR.. unicode:: U+00AE SW stacks.

2) Dynamic setup: The hypervisor decides where to place devices and
communicates that to the guest operating system at guest boot-time. Once
again, this can be done by device-tree dynamically generated and exposed
to the guest OS. Dynamic handling of boot information is more flexible
as it does not require a potentially err-prone re-configuration of the
guest. In turn, the guest needs to be able to process this information
at boot-time which is often only found with general-purpose OS such as
Linux.

In both cases the specification of platform layout benefits from
deciding on a firm standard for how the Hypervisor describes a
hardware/memory map to legacy system guests. The consensus seems to be
that Device Tree is the most popular and appropriate way, and an
independent specification is available at Device tree descriptions are
also a human readable specification and can be directly incorporated
into any kind of system architecture documentation.

The group found that Android and typical GNU/Linux style systems often
have different boot requirements. However, Android could be booted using
UEFI and it is therefore assumed that the EBBR requirements can be
applicable for running guests.

**AVPS Requirements:**


.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-1}
    - Virtual platforms that support a dynamic boot protocol MUST implement (the mandatory parts of*) EBBR.
  * - {AVPS-v2.0-2}
    - Since EBBR allows either ACPI or Device Tree implementation, this
      can be chosen according to what fits best for the chosen hardware
      architecture and situation.
  * - {AVPS-v2.0-3}
    - For systems that do not support a dynamic boot protocol (see
      discussion), the virtual hardware SHOULD still be described using a
      device tree format, so that guest-VM and hypervisor implementers
      can agree on the implementation using that formal description.

Storage
-------

**Discussion:**

When using hypervisor technology data on storage devices needs to adhere
to high-level security and safety requirements, such as isolation and
access restrictions. VIRTIO and its layer for block devices provides the
infrastructure for sharing block devices and establishing isolation of
storage spaces. This is because actual device access can be controlled
by the hypervisor. However, VIRTIO favors generality over using
hardware-specific features. This is problematic in case of specific
requirements regarding robustness and endurance measures often
associated with the use of persistent data storage such as flash
devices. In this context we can spot three relevant scenarios:

Features transparent to the guest OS. For these features, the required
functionality can be implemented close to the access point, e.g., inside
the actual driver. As an example, think of a flash device where the
flash translation layer (FTL) needs to be provided by software. This
contrasts with, for example, MMC flash devices, SD cards and USB thumb
drives where the FTL is transparent to the software.

Features established via driver extensions and workarounds at the level
of the guest OS. These are features which can be differentiated at the
level of (logical) block devices such that the guest OS uses different
block devices and the driver running in the backend enforces a dedicated
strategy for each (logical) block device.

E.g., guest OS and its application may require different write modes,
here reliable vs. normal write.

Features that call for an extension of the VIRTIO Block device driver
standard.

*Meeting automotive persistence requirements*

A typical automotive ECU is often required to meet some unique
requirements.

It should be said that the entire “system” (in this case defined as the
limits of one ECU) needs to fulfil these and a combination of features
in the hardware, virtualization layer, operating system kernel, and
user-space applications may fulfil them together.

Typical automotive persistence requirements are:

The ability to configure some specific data items (or storage
areas/paths in file system) that are guaranteed to “immediately” get
stored in persistent memory (i.e. within a reasonable and bounded time).
Although

the exact implementation might differ, it is typically considered as a
i.e. "Write Through mode" from the perspective of the user space program
in the guest, as opposed to a "Cached mode". In other words, data is
written through caches to the final persistent storage. Fulfilling this
requires analysis because systems normally use filesystem data caching
in RAM for performance reasons (and possibly inside Flash devices as
well). The key challenge with this approach is that there are well known
limits to Flash memory technology being “worn out” after a certain
number of write cycles.

*Data integrity in case of sudden power loss*

Data must not be “half-way” written or corrupted in any other sense.
This could be handled by journaling that can recognize “half-way”
written data upon next boot and roll back the data to a previous stable
state.

The challenge is that rolling back may violate some requirement that
trusts that data was “immediately stored” as described in 1). All in
all, requirement 2) must be evaluated in combination with requirement
1).

Hardware that loses power cannot execute code to write data from RAM
caches to persistent memory. The implementation that balances “write
through” with “data integrity upon power loss” may differ. Some systems
can include a hardware “warning” signal that power is about to fail
(while internal capacitors in the power module might continue to provide
power for a very short time after an external power source disappears).
This could allow the system to execute emergency write-through of
critical data.

Flash lifetime (read/write cycle maximums) must be guaranteed so that
hardware does not fail. A car is often required to have a lifetime of
hardware beyond 10-15 years.

As we can see, these requirements are interrelated and can be in
conflict. They are only solved by enabling a limited use of
write-through (1.), and simultaneously finding solutions for the other
two.

| The persistent storage software stack is already complex, from the
  definition of APIs that can control different data categories (req 1
  is only to be used for some data), storing data using a convenient
  application programming interface, operating-system kernel
  implementation of filesystems, and block-level storage drivers,
  flash-memory controllers which in themselves (in hardware) have
  several layers
| implementing the actual storage. Flash memory controllers have a block
  translation layer, which ensures that only valid and functioning flash
  cells are being used and that automatically weeds out failing cells,
  spreads the usage across cells (“wear levelling”), and implements
  strategies for freeing up cells and reshuffling data into contiguous
  blocks. When a virtualization layer is added, there can be another
  level of complexity inserted.

Further design study is needed here, and many companies are forced to do
this work on a particular solution on a single system. There is no
single answer but there is significant common work that could get done.
We would encourage the industry to continue this discussion and to
develop common design principles through collaboration on
implementation, analysis methods and tooling, and then to discuss how
standards may ensure the compatibility of these solutions.

Block Devices
~~~~~~~~~~~~~

**Discussion:**

While the conclusion from the introduction remains, that a particular
system must be analyzed and designed to meet its specific requirements,
the working group concluded that for the AVPS purpose, VIRTIO block
device standards could be sufficient in combination with the right
requests being made from user space programs (and running appropriate
hardware devices below).

With VIRTIO the options available for write cache usage are as below:

Option 1: WCE = on, i.e. device can be set in write-through mode, in
VIRTIO block device.

Option 2: WCE = off, i.e. the driver follows BLK_SYNC after BLK_WRITE.
The open device call with O_SYNC from user space in Linux ensures fsync
after the write operation. The file-system mount can also enable
synchronous file operation and it is available through O-option (and
only some guarantee to respect it 100%). The Linux API creates a block
request with FUA (Forced Unit Access) flag for ensuring that the
operation is performed to persistent storage and not through volatile
cache.

The conclusion is that VIRTIO does not break the native behavior. Even
in the native case write cache can be somewhat uncertain but VIRTIO does
not make it worse.

VIRTIO does not provide Total Blocks Written or other parts of
S.M.A.R.T. information from the physical disks. We agree that omitting
access to host-related information such as disk health data from the
virtual platform API is appropriate, because giving virtual machines
access to this might have subtle security related effects. Imagine for
example the ability for a malicious program to probe for behaviors that
cause declining disk health and then exploit those behaviors, or
consider generally the implication of VMs analyzing what other VMs are
doing.

.. note:: UFS devices provide LUN configuration (Logical Unit Number) also called
  as UFS provisioning support such that the devices can have more than one
  LUNs. A FUA to one LUN does not mean all caches will be flushed. eMMC
  does not provide such support. SCSI devices like HDD provide the support
  for multiple LUNs. Similarly, PCIe NVMe SSD can be configured to have
  more than one namespaces. One could map partitions onto LUNs/namespaces
  (some optimized for write-through and some for better average
  performance) and build from there.

**AVPS Requirements:**

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-4}
    - The platform MUST implement virtual block devices
      according to chapters 5.2 in [VIRTIO].
  * - {AVPS-v2.0-5}
    - The platform MUST implement support for the
      VIRTIO_BLK_F_FLUSH feature flag.
  * - {AVPS-v2.0-6}
    - The platform MUST implement support for the
      VIRTIO_BLK_F_CONFIG_WCE feature flag.
  * - {AVPS-v2.0-7}
    - The platform MUST implement support for the
      VIRTIO_BLK_F_DISCARD feature flag.


The platform MUST implement support for the VIRTIO_BLK_F_WRITE_ZEROS
feature flag.

Communication Networks
----------------------

Standard networks
~~~~~~~~~~~~~~~~~

**Discussion**:

Standard networks include those that are not automotive specific and not
dedicated for a special purpose like Automotive Audio Bus(R) (A2B).
Instead these are frequently used in the computing world, and for our
purposes nowadays that means almost always within the Ethernet family
(802.xx standards).

| These are typically IP based networks, but some of them simulate this
  level through other means (e.g. vsock, which does not use IP
  addressing). The physical layer is normally some variation of the
  Ethernet/Wi-Fi standard(s) (according to standards 802.*) or other
  transport that transparently exposes a similar network socket
  interface. Certain alternative networks will provide a channel with
  Ethernet-like
| capabilities within them (APIX.. unicode:: U+00AE, MOST.. unicode:: U+00AE 150, ...) but those are
  automotive-specific. These might be called out specifically where
  necessary, or just assumed to be exposed as standard Ethernet network
  interfaces to the rest of the system.

Some existing virtualization standards to consider are:

   | • VIRTIO-net = Layer 2 (Ethernet / MAC addresses)
   | • VIRTIO-vsock = Layer 4. Has its own socket type. Optimized by
     stripping away the IP
   | stack. Possibility to address VMs without using IP addresses.
     Primary function is Host (HV) to VM communication.

Virtual network interfaces ought to be exposed to user space code in the
guest OS as standard network interfaces. This minimizes custom code
appearing because the usage of virtualization is minimized.

MTU may differ depending on the actual network being used. There is a
feature flag that a network device can state its maximum (advised) MTU
and the guest application code might make use of this to avoid segmented
messages.

The guest may require a custom MAC address on a network interface. This
is important for example when setting up bridge devices which expose the
guest's MAC address to the outside network.

To avoid clashes the hypervisor must be able to set an explicit (stable
across reboots) MAC address in each VM.

In addition, the guest shall be able to set its own MAC address,
although the HV may be set up to deny this request for security reasons.

Offloading and similar features are considered optimizations and
therefore not absolutely required.

The virtual platform ought to provide virtual network interfaces using
the operating system’s normal interface concept (i.e. they should show
up as a network device) but the exact details of that may depend on the
operating system run in the VM, if the virtual platform includes
paravirtualization, which is very

likely. This ought therefore not be written as a requirement in the
kernel-to-hypervisor API, but it shall be considered when providing a
platform solution.

**AVPS Requirements**:

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-8}
    - If the platform implements virtual networking, it MUST
      use the VIRTIO-net required interface between drivers and Hypervisor.
  * - {AVPS-v2.0-9}
    - The hypervisor/equivalent MUST provide the ability to
      dedicate and expose any hardware network interface to one virtual
      machine.
  * - {AVPS-v2.0-10}
    - Implementations of VIRTIO-net MUST support the
      following feature flags:
  * - {AVPS-v2.0-11}
    - VIRTIO_NET_F_MTU
  * - {AVPS-v2.0-12}
    - VIRTIO_NET_F_MAC
  * - {AVPS-v2.0-13}
    - VIRTIO_NET_F_CTRL_MAC_ADDR
  * - {AVPS-v2.0-14}
    - The Hypervisor MAY implement a whitelist or other way
      to limit the ability to change MAC address from the VM.

VSock and inter-VM networking
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Discussion:**

VSock is a “virtual” (artificial) socket type in the sense that it does
not implement all the layers of a full network stack that would be
typical of something running on Ethernet, but instead provides a simpler
implementation of network communication directly between virtual
machines (or between VMs and the Hypervisor). The idea is to shortcut
anything that is unnecessary in this local communication case while
still providing the socket abstraction. Higher level network protocols
should be possible to implement without change.

When using the VSock (VIRTIO-vsock) standard, each VM has a logical ID
but the VM normally does not know about it. Example usage: Running an
agent in the VM that does something on behalf of the HV.

For the user-space programs the usage of vsock is very close to
transparent, but programs still need to open the special socket type
(AF_VSOCK). In other words, it involves writing some code that is custom
for the virtualization case, as opposed to native, and we recommend
system designers to consider this with caution for maximum portability.

Whereas vsock defines the application API, multiple different named
transport variations exist in different hypervisors, which means the
driver implementation differs depending on chosen hypervisor.
VIRTIO-vsock however locks this down to one chosen method.

**AVPS Requirements:**


.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-15}
    - The virtual platform MUST be able to configure
      virtual inter-VM
      networking interfaces (either through VSOCK or providing other
      virtual network interfaces that can be bridged)
  * - {AVPS-v2.0-16}
    - If the platform implements VSOCK, it MUST use the
      VIRTIO-vsock required API between drivers and Hypervisor.

Wi-Fi
~~~~~

**Discussion:**

Wi-Fi adds some additional characteristics not used in wired networks:
SSID, passwords/authentication, signal strength, preferred frequency…

There are many potential systems designs possible and no single way
forward for virtualizing Wi-Fi hardware. More discussion is needed to
converge on the most typical designs, as well as the capability (for
concurrent usage) of typical Wi-Fi hardware. Together this may determine
how much it would be worth to create a standard for virtualized Wi-Fi
hardware.

Examples of system designs could include:

Exposing Wi-Fi to only one VM and let that act as an explicit
gateway/router for the other VMs.

Let the Wi-Fi interface be shared on the Ethernet level, similar to how
other networks can be set up to be bridged in the HV. In this case some
of the network setup such as connecting to an access point, handling of
SSID and authentication would need to be done by the Hypervisor, or at
least one part of the system (e.g. delegate this task to a specific VM).

Virtualizing the Wi-Fi hardware, possibly using capabilities in some
Wi-Fi hardware that allow connecting to multiple access points at the
same time.

To do true sharing it would be useful to have a Wi-Fi controller that
can connect to more than one endpoint (Broadcom, Qualcomm, and others,
reportedly have such hardware solutions.)

A related proposal is MAC-VTAB to control pass-through of the MAC
address from host to VM. Ref:

**AVPS Requirements:**

.. todo:: This chapter sets no requirements currently since the capability of typical Wi-Fi hardware, the preferred system designs, and defining standards for a virtual platform interface needs more investigation.
  
  Potential for future work exists here.

Time-sensitive Networking (TSN)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Discussion:**

TSN adds the ability for ethernet networks to handle time-sensitive
communication including reserving guaranteed bandwidth, evaluating
maximum latency through a network of switches, and adding fine-grained
timestamps to network packets. It is a refinement of the previous
Audio-Video Bridging (AVB) standards, in order to serve other
time-sensitive networking.

It is not yet clear to us how TSN affects networking standards. Many
parts are implemented at a very low level, such as time-stamping packets
being done in some parts of the Ethernet hardware itself to achieve the
necessary precision. For those parts it might be reasonable to believe
that nothing changes in the

usage, compared to non-virtual platforms, or that little need to change
in the Virtual Platform API definitions compared to standard networks.

Other parts are however on a higher protocol level, such as negotiating
guaranteed bandwidth, and other monitoring and negotiation protocols.
These may or may not be affected by a virtual design and further study
is needed.

A future specification may include that the hypervisor shall provide a
virtual ethernet switch and implement the TSN negotiation protocols, as
well as the virtual low-level mechanisms (e.g. Qbv Gate Control Lists).
This requirement would be necessary only if TSN features are to be used
from the VM.

**AVPS Requirements**:

.. todo:: To be added in a later version.

  Potential for future work exists here.

Graphics
--------

Introduction:

The Graphics Processing Unit is one of the first and most commonly
considered shared functionality when placing multiple VMs on a single
hardware, and yet it is likely the most challenging. Standard
programming APIs are relatively stable for 2D, but significant progress
and change happens in the 3D programming standards, as well as feature
growth of GPUs, especially for built-in virtualization support.

GPU Device in 2D Mode
~~~~~~~~~~~~~~~~~~~~~

| VIRTIO-GPU is appropriate and applicable for 2D graphics but using the
  3D mode only is more common these days.

| In the unaccelerated 2D mode there is no support for DMA transfers
  from resources, just to
| them. Resources are initially simple 2D resources, consisting of a
  width, height and format along with an identifier. The guest must then
  attach a backing store to the resources for DMA transfers to work.

When attaching buffers use pixel format, size, and other metadata for
registering the stride. With uncommon screen resolutions, this might be
unaligned, and some custom strides might be needed to match.

**AVPS Requirements**: for 2D Graphics

**Device ID.**

.. list-table:: 
  :widths: 20 80

  * - {AVPS-v2.0-17}
    - The device ID MUST be set according to the requirement in chapter 5.7.1 in [VIRTIO-GPU].

**Virtqueues.**

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-18}
    - The virtqueues MUST be set up according to the requirement in chapter 5.7.2 in [VIRTIO-GPU].

**Feature bits.**

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-19}
    - The VIRTIO_GPU_F_VIRGL flag, described in chapter 5.7.3 in [VIRTIO-GPU], MUST NOT be set.
  * - {AVPS-v2.0-20}
    - The VIRTIO_GPU_F_EDID flag, described in chapter 5.7.3 in [VIRTIO-GPU], MUST be set and supported to allow the guest to use display size to calculate the DPI value.

**Device configuration layout.**

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-21}
    - The implementation MUST use the device configuration layout according to chapter 5.7.4 in [VIRTIO-GPU]. 
        * The implementation MUST NOT touch the reserved structure field as it is used for the 3D mode.

**Device Operation.**

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-22} 
    - The implementation MUST support the device operation concept (thecommand set and the operation flow) according to chapter 5.7.6 in [VIRTIO-GPU].
        * The implementation MUST support scatter-gather operations to fulfil the requirement in chapter 5.7.6.1 in [VIRTIO-GPU].
        * The implementation MUST be capable to perform DMA operations to client's attached resources to fulfil the requirement in chapter 5.7.6.1 in [VIRTIO-GPU].

**VGA Compatibility.**

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-23}
    - VGA compatibility, as described in chapter 5.7.7 in [VIRTIO-GPU], is optional.

GPU Device in 3D Mode
~~~~~~~~~~~~~~~~~~~~~

**Discussion**:

There is ongoing development in 3D APIs and this impacts setting a
standard for virtualization of 3D graphics. In addition, it is desirable to make use of hardware support
for virtualization in modern SoCs to get further improved isolation/separation and higher performance,
compared to a more abstract virtual graphics API.

**Input requirements for GPU Virtualization**

Since this is a particular challenging area we go through a list of
system design considerations:

- Security
- Safety
- Policy / QoS / Performance isolation / Resource reservation
- Power Management
- Boot flow
- Hypervisor implementation
- Portability (Upgrading of HW and SW) shall be easy/efficient. The base architecture shall be common enough such that components can be upgraded independently.
- Licensing of code involved
- Hardware blocks:
  
  - (GP)GPU
  - Framebuffer Composition
  - IOMMU / GIC ITS (isolated device memory, isolated device MSI handling)
  - Security
  - Each queue-pair needs to have an IOMMU unit attached
  - Partitioning vs. covert channels
  - Memory bus separation
  
  if safety-relevant use-case included
  
  - Targets all HW blocks (GPU, Composition, CPU/GIC) oPriority of request handling
  - Watchdog for progress and/or output results of graphics?
  - Generic hardware virtualization requirements / issues
  - Multiple queues to pass to clients
  - At least one device interrupt pre client
  - Partitioning of HW (e.g. for GPU, DSP, …)
  - Policy / configuration of queue handling
  - QoS / queue scheduling, covert channels vs. partitioning
  - IOMMU per client
  - Secure interrupts (MSI/ITS)

**Strategies**

There are 3 primary approaches to virtualization support:

#. API layering (e.g. VIRTIO/VirGL. Less performance, compatible everywhere)
#. Mediated hardware access
#. Direct hardware access (using HW support for virtualization) (typically ARM, Imagination, NVIDIA, and others). This is usually the most performant solution.

**1. API layering (VIRTIO-GPU with VirGL)**

Even using general APIs like VIRTIO, rendering operations will be
executed on the host GPU and therefore requires a GPU with 3D support on the host machine.
The guest side requires additional software in order to convert OpenGL
commands to the raw graphics stack state (Gallium state) and channel them through VIRTIO-GPU to the
host. Currently the 'mesa' library is used for this purpose. The backend then receives the raw graphics stack
state and interprets it using the *virglrenderer* library from the raw state into an OpenGL form, which
can be executed as entirely normal OpenGL on the host machine. The host also translates shaders from the
TGSI format used by Gallium into the GLSL format used by OpenGL. Currently TGSI is implemented in Mesa
and supported primarily in Linux.

The API is however stable and could potentially be used by other OSes in
a different implementation. It might be difficult to require this as a
cross-platform standard for virtualization.

The VIRTIO based solution should become more flexible and independent
from third party libraries on the guest side as soon as Vulkan support
within *virtio-gpu* is introduced. It will be achieved by the fact that
Vulkan uses Standard Portable Intermediate Representation as an
intermediate device-independent language and the language is already a
part of the standard itself, so no additional translation between the
guest and the host are required. It is still a work in progress
[VIRTIO-VULKAN].

Details of the VirGL approach:
- Run HW driver in a subsystem (i.e. VM)
- Transport for API commands (e.g. OpenGL), e.g. virtio-gpu
- Use generic drivers in client-VMs
- Slower than hardware-provided virtualization but allows to have hardware-independent software components in the client guests.

**2. Mediated hardware access**

Mediated hardware access is as it sounds a strategy where there is some
hardware support but the Hypervisor must take a fairly large
responsibility to implement the virtualization features. This has been
seen on some platform, primarily Intel-based. It is a less popular
design at this point so there are no further details here for now.

**3. Hardware support for virtualization**

Modern automotive SoCs have special features built in to support GPU
virtualization, specifically to allow more than one system (VM) to
access the graphics capabilities while ensuring separation. Such
features shall guarantee that critical work tasks (in one VM) can use
GPU capabilities unaffected by less critical tasks (other VMs).

Typical hardware features for supporting virtualization include:
- Tagging memory accesses with a number (VM ID or OS ID) that is used as
part of the address when doing address translation in the MMU.
Thus, it guarantees that a GPU operation belonging to a particular VM
can only access the memory belonging to that VM.

- Handling interrupts from GPU operations:
- Multiple separate interrupts that can be assigned to specific VMs
- Single interrupt line – hypervisor must direct to the correct VM

Hardware support for separate command queues/input/pipelines for GPU
operations (to be used by separate VMs)

*Assignment strategies for GPU calculation cores:*

| *Priority based*
| This feature can interrupt the processing of a lower priority job if a
  job appears in a higher priority queue. It provides a flexible model
  that is easy to understand, but context switching between jobs may use
  some resources.

*Partition based*
This feature enables dedicating certain parts of the GPU calculation
cores to specific VMs, thus guaranteeing their availability for critical
tasks.

Generalized design of virtualization capable GPUs

.. image:: images/figure-2.8.2.png
   :width: 6.40694in
   :height: 3.9375in

The intention with the general model is to note the similarities among
multiple hardware implementations of virtualization, even if the details
differ slightly:

There is generally one or several job queues for VMs to define the GPU
processing needs.

There is one interrupt queue per VM to notify the VMs when calculations
are completed, error conditions, etc. If the hardware cannot separate
the interrupts per VM, the Hypervisor needs to be involved in routing
the interrupt to the right VM. It is also possible that all VMs are
notified, and they need to look at their queues to know if this is a
relevant interrupt. There are security downsides to this of course.

In all solutions there is some method of allocating jobs to GPU cores
according to VM importance/priority/status.

Ultimately, these features are similar enough that initial system
planning can be done independent of hardware, and some basic level of VM
portability can be planned for over time. As is often the case, the
product requirements (number of VMs, GPU capability and performance)
still needs to be compared to the exact hardware capability, but that is
true also for non-virtualized systems. Ultimately, this specification
aims primarily to find common solutions for Hypervisors and cannot fully
address portability across hardware.

There appears however here to be an opportunity to make a formal
abstraction over these similarities, which we would like to encourage,
but we are not aware of such a fully unified API at this point.

Therefore, after this analysis the platform requirements for GPU
virtualizations are still short and there may still be room for improvement. 
Since graphical automotive systems are most likely to select a hardware
platform with virtualization support, we also conclude by requiring the
fully portable VIRTIO-GPU method as optional.

A short summary of what the Hypervisor / VP must ensure while
implementing a system with hardware

virtualization support:

- Set up the GPU to provide a set of queues with interrupts
- Pass queues to VMs through hypervisor configuration
- Pass (at least) one device interrupt to the guest
- Setup-component to run in HV (or dedicated VM)
- Configuration of queue handling policies (QoS, etc.), and/or configuration of partitioning of GPU resources (performance isolation)
- Minimum set of required policies? (E.g. should work defined by different VMs be scheduled using equal share or with different priorities?)

**AVPS Requirements:** for 3D Graphics

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-24}
    - VIRTIO-GPU is an optional feature.
  * - {AVPS-v2.0-25}
    - If the hardware supports graphics virtualization (according to the common model described above) then the VP shall implement it with APIs that
      promote future portability. In particular, the full driver stack shall aim for that graphical
      software can be written as  independently as possible. In effect, each VM can then behave as if 
      it had its own dedicated GPU.

Virtualization of framebuffer / composition
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Discussion**:

Virtualization approaches for framebuffer handling (for the composition
of the final display picture) may exist independently from the 3D object calculations.

These are the basic considerations:

- Need to be hardware-provided (software-based composition is too slow)
- It is generally safe to assume that modern hardware has this
- GPU and Display Composer hardware could also be used to implement composition work when there isn’t dedicated support for composition.
- It requires one (logical) composition engine per (logical) display
- Composition requirements:
  
  - At least one framebuffer for each client/VM
  - Separation of framebuffer and mask description
  - Mask description must be independently controllable by HV
  - Requirement for mask? 8-bit alpha channel? 1-bit?
  - Nested composition?
  - This would allow a guest to use a composition engine as well, e.g. video playing, overlay

Basic design of framebuffer composition in virtualized systems:

.. image:: images/figure-2.8.3.png
   :width: 6.925in
   :height: 3.5in

**AVPS Requirements:**

.. list-table:: 
  :widths: 20 80
  
  * - {AVPS-v2.0-26} 
    - The virtual platform shall support separating graphics output from VMs into different outputs, including a guarantee that VMs cannot view or modify the other VM’s output (security/safety property):
        * The requirement is only applicable if the hardware has support for multiple display outputs.
  * - {AVPS-v2.0-27}
    - If there is a single output, it shall still be possible to assign one out of several VMs to this display output, and the guarantee that other VMs cannot read or modify the output shall still apply.
  * - {AVPS-v2.0-28}
    - The virtual platform shall have the ability to compose graphics from several VMs into the final output:
        * The requirement is only applicable if the SoC has the corresponding support for hardware composition.
  * - {AVPS-v2.0-29}
    - The Virtual Platform shall implement support for defining the policy for combining the graphics, including masking, considering the capabilities provided by the hardware.
        * The capabilities of the image combination (simple masking / alpha blending / other) shall follow the hardware capabilities.

Additional output and safe-rendering features
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Discussion**:

Some hardware platforms include additional framebuffer and display
output features.

These are often tailored towards so-called safe rendering and are
intended to guarantee that the safety-critical graphics (could be
tell-tales in cluster display) is guaranteed to be displayed correctly
(and/or it is always noticed and reported if for some reason the
graphics cannot be displayed).

These features may guarantee the graphics output by letting a checksum
follow the bitmap data and check it at the end of the pipeline as near
to the display as possible, or it may have more advanced features that
can compare actual output to the intended output with allowance for
minor detail changes.

It is strongly recommended for the Virtual Platform implementation to
support the underlying hardware features for safety, but since the
capabilities are often hardware-dependent we do not include more
detailed requirements on the virtual platform implementation.

**AVPS Requirements**:

No platform requirements at this time. Each product implementation ought
to carefully plan its own requirements in this area.
