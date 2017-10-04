Directions on using Powershell for Azure scripts to clone an existing VM. Also, there is a complimentary script for deleting a VM and its resources (or all content in a resource group with the same resource name).

# Reference:
* [Create a copy of a specialized Windows VM running in Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-windows-vhd-copy?toc=%2fazure%2fvirtual-machines%2fwindows%2ftoc.json)
* [Create a VM from a specialized disk](https://docs.microsoft.com/en-us/azure/virtual-machines/virtual-machines-windows-create-vm-specialized?toc=%2fazure%2fvirtual-machines%2fwindows%2ftoc.json)

# Prerequisites
1. Azure subscription, including a login with owner rights to the source and target resource groups below.
1. Windows client OS
1. Tools (ensure the latest versions are installed)
   1. Download and install: [Azure PowerShell](https://docs.microsoft.com/en-us/powershell/azureps-cmdlets-docs/)
   1. Download and install: [AzCopy](https://docs.microsoft.com/en-us/azure/storage/storage-use-azcopy). Scripts leveraging AzCopy (i.e. AzureCloneVM.ps1) assume the default installation location _C:\Program Files (x86)\Microsoft SDKs\Azure\AzCopy\AzCopy.exe_, so either install in the default location or edit scripts.
   1. Recommended: [Windows PowerShell Integrated Scripting Environment (ISE)](https://msdn.microsoft.com/en-us/powershell/scripting/getting-started/fundamental/windows-powershell-integrated-scripting-environment--ise-)

# Cloning a VM
1. In PowerShell ISE, open the script: [AzureCloneVM.ps1](https://github.com/kcigeospatial/Cloud-Tools/blob/master/Azure/VMs/AzureCloneVM.ps1)
1. Edit the required parameters concerning subscription name, resource groups, and source and target VM names. Additional parameters are available for edit as well- modify as needed.

![azureclonevm1](https://cloud.githubusercontent.com/assets/2981722/24124999/acb27c64-0d9c-11e7-818f-7e71403a09d6.PNG)

1. Run the Script. Can take up to an hour.
1. When the script has finished, the new VM should be running and available.  If unsuccessful, troubleshoot error messages.

# Deleting a VM
1. In PowerShell ISE, open the script: [AzureDeleteResourcesFromGroupByName.ps1](https://github.com/kcigeospatial/Cloud-Tools/blob/master/Azure/VMs/AzureDeleteResourcesFromGroupByName.ps1)
1. Edit the required parameters concerning subscription name, resource group, and source and target VM (or resource name) name. **The script will delete every item in the resource group with that name**.

![azuredeleteresources1](https://cloud.githubusercontent.com/assets/2981722/24125146/7541e7a0-0d9d-11e7-8d40-bc4e8aba30ea.PNG)

1. Run the Script. Can take up to an hour.
1. When the script has finished, the new VM and all accompanying resources of the same name should be deleted.  If unsuccessful, troubleshoot error messages.