|EventId|EventType|Collection Mechanism|Notes|
|---|---|---|---|
|1|ProcessCreation|PsSetCreateProcessNotifyRoutineEx||
|2|OpenProcess|ObRegisterCallbacks.PostOperation.Operation OB_OPERATION_HANDLE_CREATE||
|3|Duplicatehandle|ObRegisterCallbacks.PostOperation.Operation OB_OPERATION_HANDLE_DUPLICATE||
|4|ImageLoad|PsSetLoadImageNotifyRoutine||
|5|RegistryKeyCreate|CmRegisterCallbackEx||
|6|RegistryKeyDelete|CmRegisterCallbackEx||
|7|RegistrySetValue|CmRegisterCallbackEx||
|8|ProcessReParenting|PsSetCreateProcessNotifyRoutineEx||
|9|ProcessTerminate|PsSetCreateProcessNotifyRoutine||
|10|FileRename| FltRegisterCallback - IRP_MJ_SET_INFORMATION ||
|11|RPCClientCall|ETW - Microsoft-Windows-RPC|RPC events are collected around the interfaces specified in the [MSRPC-to-ATTACK](https://github.com/jsecurity101/MSRPC-to-ATTACK) project|
|12|RPCServerCall|ETW - Microsoft-Windows-RPC|RPC events are collected around the interfaces specified in the [MSRPC-to-ATTACK](https://github.com/jsecurity101/MSRPC-to-ATTACK) project|
|13|NetworkTCPEvent|ETW - Microsoft-Windows-Kernel-Network||
|14|RegistrySaveKey|CmRegisterCallbackEx||
|15|DotNetLoad|ETW - Microsoft-Windows-DotNETRuntime||
|16|AMSI|ETW - Microsoft-Antimalware-Scan-Interface||
|17|ThreadImpersonation|Kernel - PsReferenceImpersonationToken| Will not pick up on token impersonation action but actions taken with an impersonation token |
|18|RemoteThreadCreation|PsSetCreateThreadNotifyRoutine||
|19|SchedTaskCreate|Microsoft-Windows-TaskScheduler||
|20|SchedTaskStart|Microsoft-Windows-TaskScheduler||
|21|File Create|FltRegisterCallback - IRP_MJ_CREATE ||
|22|File Delete|FltRegisterCallback - IRP_MJ_SET_INFORMATION||
|23|Named Pipe Create|FltRegisterCallback - IRP_MJ_CREATE_NAMED_PIPE ||
|24|Named Pipe Connect/Open|FltRegisterCallback - IRP_MJ_CREATE_NAMED_PIPE ||
|25|WMI Permanant Subscription| Microsoft-Windows-WMI-Activity ||
|26|QueueUserAPC|ETW - Microsoft-Windows-Threat-Intelligence ||
|27|DriverLoad| PsSetLoadImageNotifyRoutine ||
|28|DPAPI - CryptUnprotectData|ETW - Microsoft-Windows-Crypto-DPAPI ||
|29|WriteProcessMemory|ETW - Microsoft-Windows-Threat-Intelligence ||
|30|ReadProcessMemory|ETW - Microsoft-Windows-Threat-Intelligence ||
|31|TokenImpersonation|UM DLL Extension - Thread Query | Periodically queries the system for threads that are executing as SYSTEM where the process is HIGH IL|
|32|Remote Virtual Memory Allocation|ETW - Microsoft-Windows-Threat-Intelligence ||