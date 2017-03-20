Directions on using Powershell for Azure scripts to clone an existing VM. Also, there is a complimentary script for deleting a VM and its resources (or all content in a resource group with the same resource name).

Reference:
* [Create a copy of a specialized Windows VM running in Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-windows-vhd-copy?toc=%2fazure%2fvirtual-machines%2fwindows%2ftoc.json)
* [Create a VM from a specialized disk](https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-windows-create-vm-specialized?toc=%2fazure%2fvirtual-machines%2fwindows%2ftoc.json)

# Prerequisites
1. Windows OS
1. Download and install from: [Azure PowerShell](https://docs.microsoft.com/en-us/powershell/azureps-cmdlets-docs/)
1. Download and install from: [AzCopy](https://docs.microsoft.com/en-us/azure/storage/storage-use-azcopy)
1. Recommended: [Windows PowerShell Integrated Scripting Environment (ISE)](https://msdn.microsoft.com/en-us/powershell/scripting/getting-started/fundamental/windows-powershell-integrated-scripting-environment--ise-)