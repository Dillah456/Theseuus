

# Lesson 1 : Memory Staging
## Primary Storage
Primary storage is a computer’s most prevalent(lazim) storage type and is used for temporary data needs.
Because the needed information can be directly sourced by the computer’s central processing unit (CPU), this storage is quickly accessible, which aligns with its primary purpose running applications.

When you open an application, you would prefer that it open and operate quickly so  that you can begin working this speed is possible because applications run in the primary storage area.There are some cons to primary storage. It requires a constant power supply if power is lost, anything that was stored in primary storage will also be lost. Additionally, semiconductors, the material of which primary storage is made, are expensive. Luckily, primary storage is available in a variety of sizes to minimize extraneous cost.

Examples :
1. RAM
2. Cache Memory
	1. Known as CPU Memory
	2. A Physical Dedicated memory to the CPU and the first pace a processor looks for instruction on how to run program
	3. Cache memory stores details like website images or passwords so that the next time that information is required, it can be accessed more quickly

## Secondary Stage
Secondary storage is used for long-term, permanent data storage. You, the user, control what is housed there by either saving or deleting data. Secondary storage can be housed inside the computer, like a hard drive, or outside the computer, like a compact disc (CD) or flash drive. Because the CPU cannot access it directly, data stored secondarily is slower to be retrieved. Requests for data in secondary storage actually must route through RAM, a form of primary storage that you might recall, and then back to the CPU. Luckily, secondary storage is not volatile. If power is lost, data is not lost. Secondary storage space can be quite large and is less expensive than primary storage

Examples :
1. CDs
2. External Hard Drives
3. Flash Drives
4. Magnetic Device

# Lesson 2 :  Storing and Processing Data
A computer essentially performs two main functions: storing files or data, and executing commands, such as running programs. A computer uses two types of storage to perform these functions: temporary and permanent. The temporary storage area inside a computer is referred to as memory and is used to execute commands. You may have heard this referred to as RAM. 
RAM is built with millions of transistors and capacitors that store information in pairs. The data can be written in any order, hence the term random access memory.

Permanent storage is the function used to save files or data, like on a computer’s hard drive.

## Computer Requires Power
[ 
If we conjoin explanation from AWS and out own Experience memory has two form by how the power used
1. Volatile -> Memory only run by applying Electricity
2. Non Volatile -> Electricity still needed as Activation only
]
Definition AWS1: Memory is a temporary area used to store information for actively running application.

### Memory and Compuer performance
Speed, size, type, and cost are the key considerations when it comes to memory. 
* **Speed**, When it comes to speed, the important word to remember is megahertz (MHz). This refers to the number of cycles the RAM can perform each second. Higher numbers mean the RAM can process more data per second, which, in many circumstances, can make a computer perform faster.
* **Size**, When it comes to size, memory is measured in bytes, and most computers today have multiple gigabytes of memory. How can we know if a computer is lacking in memory? The most common indicator of low memory is that the computer may struggle to run multiple programs or large programs at the same time.
* **Type** ,When it comes to selecting RAM, it is important to select the type that is compatible with your computer. There are two types, DRAM and SRAM. Each store information in a different fashion. DRAM is more common, but needs to be given a new electric charge every few milliseconds to retain its data. SRAM on the other hand stores its information in memory cells made of four to six transistors. SRAM can hold onto its data so long as the system has power. Generally, SRAM is more expensive than DRAM. 
* **Cost**, In order for computers to perform well, their memory needs to be fast, and it needs to be able to store a lot. Generally, the more RAM your system has, the larger the digital countertop you have to work on and the faster your programs will run.

# Lesson 3 : Cache, Package, and Access
Modern computers process information by converting text, numbers, pictures, audio, and nearly any other form of content, into data by using the binary numeral system.These data are represented as a string of bits, or binary digits, each of which has a value of 1 or 0. The most common unit of storage is the byte, equal to 8 bits.

Electronic data is stored in digital storage where the CPU of a computer can access it directly or indirectly and manipulate it by performing computations.Almost all computers store data using a memory hierarchy based on response time (how fast the data can be accessed).
1. Faster, more expensive, and smaller storage elements are placed closer to the CPU. Examples: Cache and SRAM are housed on this level (Level 1).
2. Slower, less expensive, and larger storage elements are placed further from the CPU. 
   Examples: DRAM and hard disks are housed at these levels (Levels 2 and 3).

### Level 1 is internal memory. 
This consists of processor registers and cache and SRAM memory.
With processor registers, data is stored in the CPU. Commonly used registers are the
accumulator, program counter, address register, and so on. They are very fast, very expensive, and small in size and capacity.

Cache and SRAM memory is the fastest storage type. It temporarily stores frequently requested data and instructions, resulting in a faster CPU performance speed. It is critical to remember that cache storage is temporary and volatile. It is very fast, very expensive, and small in size and capacity.

  
### Level 2 is main memory or primary storage. 
This is RAM storage. It is the only storage directly accessible by the CPU. Any data actively operated on currently by the computer is stored there. It is volatile storage. All data is temporary and will be removed if the power supply is interrupted. It is fast, affordable, and medium in size and capacity.

### Level 3 is online mass storage, 
Such as hard disk drives and solid state drives (SSDs). These are not directly accessible by the CPU. They are accessed by the computer through input/output channels whereby the desired data is transferred to the primary storage so that the CPU can access it. They are nonvolatile storage. 
They retain data when power supply is interrupted. They are slow, very affordable, large in size, and very large in capacity.

### Level 4 is offline bulk storage, 
Which includes tertiary storage and offline storage, Tertiary storage is primarily used for archiving rarely accessed information. It typically involves a robotic mechanism that will mount and dismount removable mass storage media. It is useful for extraordinarily large data stores. It is very slow, affordable, large in size, and very large in capacity. An example is a linear tape open (LTO) cartridge.
Offline storage cannot be accessed without human interaction. It must be inserted or connected by a human operator. It is used to transfer information. It is slow, affordable, small in size, and large in capacity. Examples include digital video disc (DVD), CD, universal serial bus (USB) Flash, secure digital (SD) card, and portable SSD

### Cache 
Cache or SRAM memory is a storage element used by the CPU to provide high-speed data access.It holds copies of frequently requested data and instructions from earlier computations so they are readily available to the CPU.If the CPU needs to read or write a location in RAM, it first checks for a corresponding entry in the cache.If the CPU finds that the data is in the cache, a cache hit has occurred. The data is then read from the cache.If the CPU does not find the data in the cache, a cache miss has occurred. The cache creates a new entry and copies data from RAM, then the request is fulfilled from the cache

## Random Access Memory
RAM is a semiconductor memory module located close to the CPU so that it can directly read, write, and store data within. It is used as the main memory or primary storage in modern computers. It stores any data currently active and being operated on by the CPU. It uses random access to ensure that the CPU can directly access and retrieve data immediately on demand, no matter where its location or position might be. (Compared to sequential access, which requires data retrieval in a specified order.) It is considered volatile. Stored data is lost when power to the storage location is interrupted. The two main types of random access semiconductor memory are cache or SRAM and DRAM.

### DRAM Packaging
DRAM packaging is necessary because DRAM is a chip that is very fragile and requires protection. When several DRAM chips are fixed in a circuit board, this constitutes a memory package.

There are two main types:
1. Single inline memory modules (SIMMs) were used in the 1980s and 1990s but are now considered obsolete. SIMMs came in 30 and 72 pin sets and typically featured 32 bit data transfer rates.
2. Dual inline memory modules (DIMMs) are commonly used today. DIMMs are dual inline: They have pins on both sides of the chip. DIMMS commonly have 168 pin connectors or more and feature a 64 bit data transfer rate

## DIMM Packaging
DIMM types are differentiated by variation in the integrated circuit architectures within the DRAM packages. Examples of DRAM packages for DIMMs include:

* Unbuffered DIMMs (U-DIMMs)
	* Commonly used in desktops and laptops
	* Faster, more affordable, less stable
* Registered DIMMs (R-DIMMs)
	* Commonly used with servers
	* More stable and reduce strain on the CPU’s memory controller
* Fully buffered DIMMs (FB-DIMMs)
	* Used in larger memory systems
	* More reliable due to improved error detection methods and improved
	* ability to maintain signal integrity

# Lesson 4 : Troubleshoot Faulty RAM
RAM temporarily stores information that devices need in order to work efficiently. Without RAM, the device will not run at all. RAM resides on a memory module, which is a physical circuit board fitted into the slots of the motherboard.

Symptoms of faulty RAM are
* Programs operate more slowly after working for a few hours.
* The system randomly restarts.
* Recently used files have become corrupted.
* A blue screen appears when the system is starting

Random access memory (RAM) temporarily stores information that devices need in order to work efficiently. Without RAM, the device would be extremely slow or may not run at all. RAM resides on a memory module, which is a physical circuit board fitted into the slots of the motherboard.
There are a variety of RAM troubleshooting steps that you can follow in no required order. When troubleshooting RAM, it is important to critically evaluate exactly what the computer is doing before deciding on a troubleshooting step. This can help minimize time spent on performing troubleshooting tasks.The steps for troubleshooting can be categorized as [[#Hardware-Focused Steps]]or [[#Software-Focused Steps]].

#### Software-Focused Steps
* Regularly back up all important files. If the system is slowing down or showing other symptoms of failing, back up files immediately.
* Use an updated virus scanner to check for possible viruses, as some viruses can mimic memory errors.
* Remove any new software you may have installed and recheck the system.
* Ensure that the motherboard has the appropriate BIOS update. Sometimes a BIOS issue could result in the computer being unable to recognize the RAM. Exercise caution with BIOS upgrades as they can damage the motherboard if completed incorrectly.
* Check if the system properties section shows the correct configuration of RAM.
* Check if any of the power on self test (POST) messages suggest issues with the RAM that are result of an automatic diagnostic process that identifies issues with hardware, software, or peripheral devices upon start up

#### Hardware-Focused Steps
* Look for the computer manual and disconnect power.
	* Use the computer’s manual to gather the model numbers of the memory modules and motherboard. The associated installation guides can offer troubleshooting advice also. If
	  you do not have a copy of the manuals or installation guides, they might be found on the
	  computer and motherboard manufacturer’s websites.
	* Disconnect the power to the computer and then ensure that there is no residual power by
	  pressing and holding the power button for 30 seconds. Then, open the computer case to
	  examine and assess the hardware
* Ensure RAM compatibility.
	* Compare the installed RAM to the requirements outlined in the computer manual to
	  ensure that appropriate RAM is installed. If you have purchased replacement RAM,
	  compare it to the information in the computer manual to ensure that it is compatible with
	  the computer. You can also check if the RAM you have bought has been tested on the
	  model of your computer (if it is branded) by visiting the motherboard manufacturer’s
	  website
* Confirm correct RAM installation.
	* Confirm the RAM has been installed properly. In some motherboards, the slots need to be filled in a particular order or DIMMs need to be in a particular order.
* Clean the motherboard and memory module. 
	* Another step is to inspect the memory modules and their slots. Remove the memory modules from the slots and clean the motherboard slots and memory module connectors. Use a soft cloth. Avoid using a vacuum cleaner, as it can harm the components. If the memory slots of the motherboard are damaged, the motherboard might have to be replaced
	* Put the memory modules back in their slots gently and carefully, listening for the “click” sound that indicates proper seating.
* Perform isolation testing.
	* Isolation testing can be used to rule out potentially faulty hardware from a computer. Because a computer only needs 1 CPU and 1 stick of RAM to complete a successful POST, you can remove additional RAM and continue testing for successful POST until you locate the faulty hardware
* Check system configuration.
	* If you have upgraded the memory modules, revert to the original configuration and check if the system works. If it does not, the motherboard might have to be replaced.
	* Remove any new hardware you may have installed and check if the system works.
* Ask for a computer technician.
	* If the problem continues, install a memory diagnostic program to test your computer for faulty RAM. There are a variety of programs available online.
	* If the system is still not operating correctly, get help from a computer technician. Provide the technician with the details of the steps you followed and your observations to help them focus their troubleshooting activities.


QA
* Cache Miss