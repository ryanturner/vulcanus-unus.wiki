Vulcanus Unus utilizes [JSON-RPC 2.0](http://www.jsonrpc.org/specification) for its API.

# Methods
## State
### State.ReadSwitch

This method reads the state of a switch, passing its switch ID and returning the boolean of its status.

**Permissions:**

* ReadData

**Parameters:**

1. _Number_ switchId

**Returns:**

_Boolean_

### State.WriteSwitch

This method writes the state of a switch, passing its switch ID and the boolean of its status, as well as an optional value of duration (in milliseconds). It returns the new state.

**Permissions:**

* WriteSwitchState

**Parameters:**

1. _Number_ switchId
2. _Boolean_ state
3. [_Number_ duration]

**Returns:**

_Boolean_

### State.ToggleSwitch

This method toggles the state of a switch, passing its switch ID and an optional value of duration (in milliseconds). It returns the new state.

**Permissions:**

* WriteSwitchState

**Parameters:**

1. _Number_ switchId
2. [_Number_ duration]

**Returns:**

_Boolean_

## Session
### Session.Start

This method makes the server aware that a session has started, and it receives back a string with the session ID.

**Permissions:**

**Parameters:**

**Returns:**

_String_

### Session.Stop

This method makes the server aware that a session has been requested to stop.

**Permissions:**

**Parameters:**

1. _String_ id

**Returns:**

### Session.ReadSessions

This method makes the server aware that a session has been requested to stop.

**Permissions:**

**Parameters:**

**Returns:**

_Array_ Session

### Session.KillSession

This method makes the server aware that a session has been requested to stop.

**Permissions:**

**Parameters:**

1. _String_ id

**Returns:**

## Configuration
### Configuration.Read

This method reads the entire device's configuration.

**Permissions:**

* ReadData

**Parameters:**

**Returns:**

_Array_ Switch

### Configuration.ReadSwitch

This method reads a switch's configuration.

**Permissions:**

* ReadData

**Parameters:**

1. _Number_ id

**Returns:**

_Object_ Switch

### Configuration.WriteSwitch

This method writes a switch's configuration.

**Permissions:**

* WriteSwitchConfiguration

**Parameters:**

1. _String_ label
2. _Number_ groupId
3. _Boolean_ isGroupMaster
4. _Number_ ioPort
5. _Number_ defaultDuration
6. [_Number_ id]

**Returns:**

### Configuration.RemoveSwitch

This method writes a removes a switch.

**Permissions:**

* RemoveSwitch

**Parameters:**

1. _Number_ id

**Returns:**

## Context
### Context.ReadTimestamp
### Context.WriteTimestamp
## Authorization
### Authorization.ReadClients
### Authorization.ReadClient
### Authorization.WriteClient
### Authorization.RemoveClient
# Notifications