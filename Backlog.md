# Event Addition
- [x] Add ThreatIntelligence ETW Events
- [ ] Add Logon Events 

# Event Enrichment
- [x] Add ProcStartKey to each event
- [ ] Add binary hashes
- [ ] Add binary signatures
- [ ] Add call stacks in kernel

# Code Improvements:
- [x] (UM) Add `Exit` functions
- [ ] (UM) Change ETW event processing to TDH functions [In Development]
- [ ] (KM/UM) Move away from ETW Manifest provider and move to tracelogging. This will remove the EventLog, that's okay as the EventViewer sucks. 
- [ ] (KM) Update minifilter to have non-paged pool allocation 
- [ ] (KM) Change static memory allocation to dynamic
- [ ] (KM) Add multi-threading for minifilter