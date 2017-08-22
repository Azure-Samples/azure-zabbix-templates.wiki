Welcome to the azure-zabbix-templates wiki!
# Trouble Shooting

If diagnostic data does not show up in portal, please go through following check items:

1. Make sure VM diagnostic extension installed
Note that only data from Linux VM diagnostic extension would be collected. For now, VM diagnostic is not turned on by default. Please go through [Install diagnostics extension](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/tutorial-monitoring#install-diagnostics-extension) for detail.

2. Make sure `conf.json` contains VMs and storage account information.
Generated conf.json should contain VMs that has enabled diagnostic.
Using a tool like [Azure storage explorer](https://azure.microsoft.com/en-us/features/storage-explorer/) and navigate to tables of the diagnostic storage account, should be able to see tables naming 'WADMetrics***' with diagnostic entries.

3. Make sure `conf.json` works well on VM
On the master VM:
Run `/opt/azure-zabbix/bin/discovery`, should have output
```
{"data":[{"{#VMNAME}":"vmname1"},{"{#VMNAME}":"vmname2"}]}
```

  This is used for zabbix discovery.

  Run: `/opt/azure-zabbix/bin/vmdiag query -s vmname1`, should have output:
```
- azure.monitoring.vm._Memory_AvailableMemory[vmname1] 1503385680 6584008704
- azure.monitoring.vm._Memory_AvailableSwap[vmname1] 1503385680 0
```

Run: `/opt/azure-zabbix/bin/report vmname1` would manually report data to zabbix.

Please note that `zabbix_sender` is required for reporting to work.

4. Make sure discovery items generated on zabbix
ON zabbix portal, navigate to 'Hosts' -> 'Your server'-> Items, should be able to see generated items like 'Memory_PercentUsedMemory'. If not, try disable and re-enable server.


