# Linux Commands, Virtual Machines, and File Systems

## 1. Basic Commands

*   **ls**: List directory contents.
*   **cat**: Concatenate and display file content.
*   **man**: Display the manual/help for a command.
*   **cd**: Change the current directory.
*   **touch**: Create an empty file or update timestamps.
*   **cp**: Copy files or directories.
*   **mv**: Move or rename files or directories.
*   **rmdir**: Remove empty directories.
*   **mkdir**: Create new directories.
*   **chmod**: Change file modes or access permissions.
*   **rm**: Remove files or directories.
*   **pwd**: Print the current working directory.
*   **ps**: Report a snapshot of the current processes.
*   **kill**: Send a signal to a process (usually to stop it).
*   **cd /etc**: Change directory to the `/etc` folder, which typically contains system configuration files.

## 6. Virtual Machines

### What is a VM
A Virtual Machine (VM) is a digital version of a physical computer. It runs an operating system and applications just like a physical computer.

### Key Components
*   **Host machine**: The physical hardware running the VM.
*   **Host OS**: The operating system running on the host machine.
*   **Hypervisor**: Software that creates and runs virtual machines (e.g., VirtualBox, VMware).
*   **Guest OS**: The operating system running inside the virtual machine.
*   **Virtual Hardware**: Emulated hardware components (CPU, RAM, Disk) assigned to the VM.

### VM Creation (Steps)
1.  Download an ISO image of the operating system.
2.  Open hypervisor software.
3.  Click "New" to create a VM.
4.  Allocate resources (RAM, CPU, Disk space).
5.  Mount the ISO image.
6.  Start the VM and install the OS.

### VM Management
*   **Start**: Boot up the VM.
*   **Pause**: Freeze the VM state.
*   **Stop**: Shut down the VM.
*   **Snapshot**: Save the current state of the VM to revert later.
*   **Restore**: Revert to a previous snapshot.
*   **Clone**: Create a copy of the VM.
*   **Export**: Save the VM as a file to move to another computer.

### VM Software
*   VirtualBox
*   VMware
*   Hyper-V
*   KVM

## 7. File System Concepts

### What is a file system
A method and data structure that the operating system uses to control how data is stored and retrieved. Without a file system, data placed in a storage medium would be one large body of data with no way to tell where one piece of information stops and the next begins.

### Representation of files
Files are typically represented by filenames, metadata (permissions, size, timestamps), and the actual data blocks on the disk.

### File Types
*   **Regular files**: Standard files containing text, data, or program instructions.
*   **Directory files**: Files that contain lists of other files (folders).
*   **Device files**: Special files used to interface with hardware drivers.

### Popular File Systems
*   **FAT (File Allocation Table)**: Older, widely supported, simple.
*   **GFS (Global File System)**: A shared disk file system for Linux computer clusters.
*   **NTFS (New Technology File System)**: Default file system for Windows.
*   **HFS/HFS+ (Hierarchical File System)**: Used by macOS (before APFS).
*   **UDF (Universal Disk Format)**: Used for optical media (DVDs/CDs).
*   **EXT (ext2, ext3, ext4)**: Standard file systems for Linux (Extended File System).
