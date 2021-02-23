---
layout: default
---
# Nebula Logger: Documentation
# Classes
## logger-engine

### [FlowLogEntry](/jongpie/NebulaLogger/wiki/logger-engine/FlowLogEntry.md)


Handles adding new log entryies in Flow



### [FlowRecordLogEntry](/jongpie/NebulaLogger/wiki/logger-engine/FlowRecordLogEntry.md)


Handles adding new log entryies in Flow for a particular SObject record



### [LogEntryEventBuilder](/jongpie/NebulaLogger/wiki/logger-engine/LogEntryEventBuilder.md)


Builder class that generates each LogEntryEvent__c record



### [LogMessage](/jongpie/NebulaLogger/wiki/logger-engine/LogMessage.md)


Provides the ability to generate string messages on demand, using String.format()



### [Logger](/jongpie/NebulaLogger/wiki/logger-engine/Logger.md)


The core class for logging


## log-management

### [LogBatchPurgeScheduler](/jongpie/NebulaLogger/wiki/log-management/LogBatchPurgeScheduler.md)


Schedulable class used to schedule the batch job LogBatchPurger



### [LogBatchPurger](/jongpie/NebulaLogger/wiki/log-management/LogBatchPurger.md)


Batch class used to delete old logs, based on Log__c.LogRetentionDate__c <= :System.today()


## packaging

### [LoggerInstallHandler](/jongpie/NebulaLogger/wiki/packaging/LoggerInstallHandler.md)


Automatically enables org default settings when installing the managed package


