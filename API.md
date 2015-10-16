Vulcanus Unus utilizes [JSON-RPC 2.0](http://www.jsonrpc.org/specification) for its API.

# Methods
## State
### State.ReadSwitch
**Permissions:**

* ReadData

**Parameters:**

1. _Number_ switchId

**Returns:**

_Boolean_

### State.WriteSwitch
**Permissions:**

* WriteSwitchState

**Parameters:**

1. _Number_ switchId
2. _Boolean_ state
3. [_Number_ duration]

**Returns:**

_Boolean_

### State.ToggleSwitch
**Permissions:**

* WriteSwitchState

**Parameters:**

1. _Number_ switchId
2. [_Number_ duration]

**Returns:**

_Boolean_
## Session
### Session.Start
### Session.Stop
### Session.ReadSessions
### Session.KillSession
## Configuration
### Configuration.ReadSwitch
### Configuration.WriteSwitch
### Configuration.RemoveSwitch
## Context
### Context.ReadTimestamp
### Context.WriteTimestamp
## Authorization
### Authorization.ReadClients
### Authorization.ReadClient
### Authorization.WriteClient
### Authorization.RemoveClient

# Notifications