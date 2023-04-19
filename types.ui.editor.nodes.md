# Namespace: nodes

[ui](../wiki/types.ui).[editor](../wiki/types.ui.editor).nodes

## Interfaces

- [IBaseNode](../wiki/types.ui.editor.nodes.IBaseNode)
- [IPort](../wiki/types.ui.editor.nodes.IPort)
- [PN](../wiki/types.ui.editor.nodes.PN)

## Type Aliases

### NODE\_TYPE\_BOOL\_AND

 **NODE\_TYPE\_BOOL\_AND**: ``"node:bool:and"``

___

### NODE\_TYPE\_BOOL\_NOT

 **NODE\_TYPE\_BOOL\_NOT**: ``"node:bool:not"``

___

### NODE\_TYPE\_BOOL\_OR

 **NODE\_TYPE\_BOOL\_OR**: ``"node:bool:or"``

___

### NODE\_TYPE\_BOOL\_XOR

 **NODE\_TYPE\_BOOL\_XOR**: ``"node:bool:xor"``

___

### NODE\_TYPE\_CONSTANT

 **NODE\_TYPE\_CONSTANT**: ``"node:data:constant"``

___

### NODE\_TYPE\_DATA\_IF

 **NODE\_TYPE\_DATA\_IF**: ``"node:data:if"``

___

### NODE\_TYPE\_DATA\_TO\_ON\_CHANGE

 **NODE\_TYPE\_DATA\_TO\_ON\_CHANGE**: ``"node:converter:data-to-on-change"``

___

### NODE\_TYPE\_DATA\_TO\_ON\_TRUE

 **NODE\_TYPE\_DATA\_TO\_ON\_TRUE**: ``"node:converter:data-to-on-true"``

___

### NODE\_TYPE\_DATA\_TO\_TOKEN

 **NODE\_TYPE\_DATA\_TO\_TOKEN**: ``"node:converter:data-to-token"``

___

### NODE\_TYPE\_EVENT\_TO\_DATA

 **NODE\_TYPE\_EVENT\_TO\_DATA**: ``"node:converter:event-to-data"``

___

### NODE\_TYPE\_FLOW\_IF

 **NODE\_TYPE\_FLOW\_IF**: ``"node:flow:if"``

___

### NODE\_TYPE\_FLOW\_OPERATION

 **NODE\_TYPE\_FLOW\_OPERATION**: ``"node:flow:operation"``

___

### NODE\_TYPE\_FLOW\_SYNC

 **NODE\_TYPE\_FLOW\_SYNC**: ``"node:flow:sync"``

___

### NODE\_TYPE\_GROUP

 **NODE\_TYPE\_GROUP**: ``"node:group"``

___

### NODE\_TYPE\_MODULE

 **NODE\_TYPE\_MODULE**: ``"node:module"``

___

### NODE\_TYPE\_PLACE

 **NODE\_TYPE\_PLACE**: ``"node:petrinet:place"``

___

### NODE\_TYPE\_START

 **NODE\_TYPE\_START**: ``"node:flow:start"``

___

### NODE\_TYPE\_TOKEN\_TO\_DATA

 **NODE\_TYPE\_TOKEN\_TO\_DATA**: ``"node:converter:token-to-data"``

___

### NODE\_TYPE\_TRANSITION

 **NODE\_TYPE\_TRANSITION**: ``"node:petrinet:transition"``

___

### NODE\_TYPE\_VAR

 **NODE\_TYPE\_VAR**: ``"node:data:constant"``

___

### NODE\_TYPE\_WAIT\_FOR

 **NODE\_TYPE\_WAIT\_FOR**: ``"node:flow:wait-for"``

___

### PORT\_ACTION\_FIRE

 **PORT\_ACTION\_FIRE**: ``"transition.control.fire"``

___

### PORT\_ACTION\_FIRED

 **PORT\_ACTION\_FIRED**: ``"transition.control.fired"``

___

### PORT\_ACTION\_LOCK

 **PORT\_ACTION\_LOCK**: ``"transition.control.lock"``

___

### PORT\_ACTION\_RELEASE

 **PORT\_ACTION\_RELEASE**: ``"transition.control.release"``

___

### PORT\_AVOID\_TOKEN

 **PORT\_AVOID\_TOKEN**: ``"transition.input.avoid"``

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

**`Desc`**

[description]

___

### PORT\_CONSUME\_TOKEN

 **PORT\_CONSUME\_TOKEN**: ``"transition.input.consume"``

___

### PORT\_DATA

 **PORT\_DATA**: ``"data"``

___

### PORT\_EVENT

 **PORT\_EVENT**: ``"event"``

___

### PORT\_FLOW\_OP\_DONE

 **PORT\_FLOW\_OP\_DONE**: ``"flow.operation.done"``

___

### PORT\_FLOW\_OP\_ERROR

 **PORT\_FLOW\_OP\_ERROR**: ``"flow.operation.error"``

___

### PORT\_FLOW\_OP\_EXECUTE

 **PORT\_FLOW\_OP\_EXECUTE**: ``"flow.operation.start"``

___

### PORT\_FUNCTION

 **PORT\_FUNCTION**: ``"function"``

___

### PORT\_PLACE

 **PORT\_PLACE**: ``"place"``

___

### PORT\_PRODUCE\_TOKEN

 **PORT\_PRODUCE\_TOKEN**: ``"transition.output.produce"``

___

### PORT\_REQUIRE\_TOKEN

 **PORT\_REQUIRE\_TOKEN**: ``"transition.input.require"``

___

### PORT\_SERVICE\_DONE

 **PORT\_SERVICE\_DONE**: ``"service.done"``

___

### PORT\_SERVICE\_ERROR

 **PORT\_SERVICE\_ERROR**: ``"service.error"``

___

### PORT\_SERVICE\_RESULT

 **PORT\_SERVICE\_RESULT**: ``"service.result"``

___

### VALID\_ACTION\_PORTS

 **VALID\_ACTION\_PORTS**: [`PORT_ACTION_FIRE`](../wiki/types.ui.editor.nodes#port_action_fire-1) \| [`PORT_ACTION_FIRED`](../wiki/types.ui.editor.nodes#port_action_fired-1) \| [`PORT_ACTION_RELEASE`](../wiki/types.ui.editor.nodes#port_action_release-1) \| [`PORT_ACTION_LOCK`](../wiki/types.ui.editor.nodes#port_action_lock-1)

___

### VALID\_BASE\_PORTS

 **VALID\_BASE\_PORTS**: [`PORT_DATA`](../wiki/types.ui.editor.nodes#port_data-1) \| [`PORT_EVENT`](../wiki/types.ui.editor.nodes#port_event-1) \| [`PORT_FUNCTION`](../wiki/types.ui.editor.nodes#port_function-1)

___

### VALID\_FLOW\_PORTS

 **VALID\_FLOW\_PORTS**: [`PORT_FLOW_OP_EXECUTE`](../wiki/types.ui.editor.nodes#port_flow_op_execute-1) \| [`PORT_FLOW_OP_DONE`](../wiki/types.ui.editor.nodes#port_flow_op_done-1) \| [`PORT_FLOW_OP_ERROR`](../wiki/types.ui.editor.nodes#port_flow_op_error-1)

___

### VALID\_NODES

 **VALID\_NODES**: [`NODE_TYPE_GROUP`](../wiki/types.ui.editor.nodes#node_type_group-1) \| [`NODE_TYPE_CONSTANT`](../wiki/types.ui.editor.nodes#node_type_constant-1) \| [`NODE_TYPE_DATA_TO_TOKEN`](../wiki/types.ui.editor.nodes#node_type_data_to_token-1) \| [`NODE_TYPE_START`](../wiki/types.ui.editor.nodes#node_type_start-1) \| [`NODE_TYPE_FLOW_OPERATION`](../wiki/types.ui.editor.nodes#node_type_flow_operation-1) \| [`NODE_TYPE_FLOW_SYNC`](../wiki/types.ui.editor.nodes#node_type_flow_sync-1) \| [`NODE_TYPE_FLOW_IF`](../wiki/types.ui.editor.nodes#node_type_flow_if-1) \| [`NODE_TYPE_WAIT_FOR`](../wiki/types.ui.editor.nodes#node_type_wait_for-1) \| [`NODE_TYPE_PLACE`](../wiki/types.ui.editor.nodes#node_type_place-1) \| [`NODE_TYPE_TOKEN_TO_DATA`](../wiki/types.ui.editor.nodes#node_type_token_to_data-1) \| [`NODE_TYPE_TRANSITION`](../wiki/types.ui.editor.nodes#node_type_transition-1) \| [`NODE_TYPE_VAR`](../wiki/types.ui.editor.nodes#node_type_var-1) \| [`NODE_TYPE_MODULE`](../wiki/types.ui.editor.nodes#node_type_module-1) \| [`NODE_TYPE_DATA_IF`](../wiki/types.ui.editor.nodes#node_type_data_if-1) \| [`NODE_TYPE_BOOL_NOT`](../wiki/types.ui.editor.nodes#node_type_bool_not-1) \| [`NODE_TYPE_BOOL_OR`](../wiki/types.ui.editor.nodes#node_type_bool_or-1) \| [`NODE_TYPE_BOOL_AND`](../wiki/types.ui.editor.nodes#node_type_bool_and-1) \| [`NODE_TYPE_BOOL_XOR`](../wiki/types.ui.editor.nodes#node_type_bool_xor-1) \| [`NODE_TYPE_DATA_TO_ON_TRUE`](../wiki/types.ui.editor.nodes#node_type_data_to_on_true-1) \| [`NODE_TYPE_DATA_TO_ON_CHANGE`](../wiki/types.ui.editor.nodes#node_type_data_to_on_change-1) \| [`NODE_TYPE_EVENT_TO_DATA`](../wiki/types.ui.editor.nodes#node_type_event_to_data-1) \| [`VALID_PORTS`](../wiki/types.ui.editor.nodes#valid_ports-1)

___

### VALID\_PETRINET\_PORTS

 **VALID\_PETRINET\_PORTS**: [`PORT_AVOID_TOKEN`](../wiki/types.ui.editor.nodes#port_avoid_token-1) \| [`PORT_CONSUME_TOKEN`](../wiki/types.ui.editor.nodes#port_consume_token-1) \| [`PORT_REQUIRE_TOKEN`](../wiki/types.ui.editor.nodes#port_require_token-1) \| [`PORT_PRODUCE_TOKEN`](../wiki/types.ui.editor.nodes#port_produce_token-1) \| [`PORT_PLACE`](../wiki/types.ui.editor.nodes#port_place-1)

___

### VALID\_PORTS

 **VALID\_PORTS**: [`VALID_PETRINET_PORTS`](../wiki/types.ui.editor.nodes#valid_petrinet_ports-1) \| [`VALID_BASE_PORTS`](../wiki/types.ui.editor.nodes#valid_base_ports-1) \| [`VALID_FLOW_PORTS`](../wiki/types.ui.editor.nodes#valid_flow_ports-1) \| [`VALID_ACTION_PORTS`](../wiki/types.ui.editor.nodes#valid_action_ports-1) \| [`VALID_SERVICE_PORTS`](../wiki/types.ui.editor.nodes#valid_service_ports-1)

___

### VALID\_SERVICE\_PORTS

 **VALID\_SERVICE\_PORTS**: [`PORT_SERVICE_DONE`](../wiki/types.ui.editor.nodes#port_service_done-1) \| [`PORT_SERVICE_ERROR`](../wiki/types.ui.editor.nodes#port_service_error-1) \| [`PORT_SERVICE_RESULT`](../wiki/types.ui.editor.nodes#port_service_result-1)

## Variables

### NODE\_TYPE\_BOOL\_AND

 **NODE\_TYPE\_BOOL\_AND**: ``"node:bool:and"``

___

### NODE\_TYPE\_BOOL\_NOT

 **NODE\_TYPE\_BOOL\_NOT**: ``"node:bool:not"``

___

### NODE\_TYPE\_BOOL\_OR

 **NODE\_TYPE\_BOOL\_OR**: ``"node:bool:or"``

___

### NODE\_TYPE\_BOOL\_XOR

 **NODE\_TYPE\_BOOL\_XOR**: ``"node:bool:xor"``

___

### NODE\_TYPE\_CONSTANT

 **NODE\_TYPE\_CONSTANT**: ``"node:data:constant"``

___

### NODE\_TYPE\_DATA\_IF

 **NODE\_TYPE\_DATA\_IF**: ``"node:data:if"``

___

### NODE\_TYPE\_DATA\_TO\_ON\_CHANGE

 **NODE\_TYPE\_DATA\_TO\_ON\_CHANGE**: ``"node:converter:data-to-on-change"``

___

### NODE\_TYPE\_DATA\_TO\_ON\_TRUE

 **NODE\_TYPE\_DATA\_TO\_ON\_TRUE**: ``"node:converter:data-to-on-true"``

___

### NODE\_TYPE\_DATA\_TO\_TOKEN

 **NODE\_TYPE\_DATA\_TO\_TOKEN**: ``"node:converter:data-to-token"``

___

### NODE\_TYPE\_EVENT\_TO\_DATA

 **NODE\_TYPE\_EVENT\_TO\_DATA**: ``"node:converter:event-to-data"``

___

### NODE\_TYPE\_FLOW\_IF

 **NODE\_TYPE\_FLOW\_IF**: ``"node:flow:if"``

___

### NODE\_TYPE\_FLOW\_OPERATION

 **NODE\_TYPE\_FLOW\_OPERATION**: ``"node:flow:operation"``

___

### NODE\_TYPE\_FLOW\_SYNC

 **NODE\_TYPE\_FLOW\_SYNC**: ``"node:flow:sync"``

___

### NODE\_TYPE\_GROUP

 **NODE\_TYPE\_GROUP**: ``"node:group"``

___

### NODE\_TYPE\_MODULE

 **NODE\_TYPE\_MODULE**: ``"node:module"``

___

### NODE\_TYPE\_PLACE

 **NODE\_TYPE\_PLACE**: ``"node:petrinet:place"``

___

### NODE\_TYPE\_START

 **NODE\_TYPE\_START**: ``"node:flow:start"``

___

### NODE\_TYPE\_TOKEN\_TO\_DATA

 **NODE\_TYPE\_TOKEN\_TO\_DATA**: ``"node:converter:token-to-data"``

___

### NODE\_TYPE\_TRANSITION

 **NODE\_TYPE\_TRANSITION**: ``"node:petrinet:transition"``

___

### NODE\_TYPE\_VAR

 **NODE\_TYPE\_VAR**: ``"node:data:constant"``

___

### NODE\_TYPE\_WAIT\_FOR

 **NODE\_TYPE\_WAIT\_FOR**: ``"node:flow:wait-for"``

___

### PORT\_ACTION\_FIRE

 **PORT\_ACTION\_FIRE**: ``"transition.control.fire"``

___

### PORT\_ACTION\_FIRED

 **PORT\_ACTION\_FIRED**: ``"transition.control.fired"``

___

### PORT\_ACTION\_LOCK

 **PORT\_ACTION\_LOCK**: ``"transition.control.lock"``

___

### PORT\_ACTION\_RELEASE

 **PORT\_ACTION\_RELEASE**: ``"transition.control.release"``

___

### PORT\_AVOID\_TOKEN

 **PORT\_AVOID\_TOKEN**: ``"transition.input.avoid"``

___

### PORT\_CONSUME\_TOKEN

 **PORT\_CONSUME\_TOKEN**: ``"transition.input.consume"``

___

### PORT\_DATA

 **PORT\_DATA**: ``"data"``

___

### PORT\_EVENT

 **PORT\_EVENT**: ``"event"``

___

### PORT\_FLOW\_OP\_DONE

 **PORT\_FLOW\_OP\_DONE**: ``"flow.operation.done"``

___

### PORT\_FLOW\_OP\_ERROR

 **PORT\_FLOW\_OP\_ERROR**: ``"flow.operation.error"``

___

### PORT\_FLOW\_OP\_EXECUTE

 **PORT\_FLOW\_OP\_EXECUTE**: ``"flow.operation.start"``

___

### PORT\_FUNCTION

 **PORT\_FUNCTION**: ``"function"``

___

### PORT\_PLACE

 **PORT\_PLACE**: ``"place"``

___

### PORT\_PRODUCE\_TOKEN

 **PORT\_PRODUCE\_TOKEN**: ``"transition.output.produce"``

___

### PORT\_REQUIRE\_TOKEN

 **PORT\_REQUIRE\_TOKEN**: ``"transition.input.require"``

___

### PORT\_SERVICE\_DONE

 **PORT\_SERVICE\_DONE**: ``"service.done"``

___

### PORT\_SERVICE\_ERROR

 **PORT\_SERVICE\_ERROR**: ``"service.error"``

___

### PORT\_SERVICE\_RESULT

 **PORT\_SERVICE\_RESULT**: ``"service.result"``

___

### VALID\_ACTION\_PORTS

 **VALID\_ACTION\_PORTS**: [`VALID_ACTION_PORTS`](../wiki/types.ui.editor.nodes#valid_action_ports-1)[]

___

### VALID\_BASE\_PORTS

 **VALID\_BASE\_PORTS**: [`VALID_BASE_PORTS`](../wiki/types.ui.editor.nodes#valid_base_ports-1)[]

___

### VALID\_FLOW\_PORTS

 **VALID\_FLOW\_PORTS**: [`VALID_FLOW_PORTS`](../wiki/types.ui.editor.nodes#valid_flow_ports-1)[]

___

### VALID\_NODES

 **VALID\_NODES**: [`VALID_NODES`](../wiki/types.ui.editor.nodes#valid_nodes-1)[]

___

### VALID\_PETRINET\_PORTS

 **VALID\_PETRINET\_PORTS**: [`VALID_PETRINET_PORTS`](../wiki/types.ui.editor.nodes#valid_petrinet_ports-1)[]

___

### VALID\_PORTS

 **VALID\_PORTS**: [`VALID_PORTS`](../wiki/types.ui.editor.nodes#valid_ports-1)[]

___

### VALID\_SERVICE\_PORTS

 **VALID\_SERVICE\_PORTS**: (``"service.done"`` \| ``"service.error"`` \| ``"service.result"``)[]
