# Namespace: nodes

[ui](../wiki/types.ui).[editor](../wiki/types.ui.editor).nodes

## Table of contents

### Interfaces

- [IBaseNode](../wiki/types.ui.editor.nodes.IBaseNode)
- [IPort](../wiki/types.ui.editor.nodes.IPort)
- [PN](../wiki/types.ui.editor.nodes.PN)

### Type Aliases

- [NODE\_TYPE\_BOOL\_AND](../wiki/types.ui.editor.nodes#node_type_bool_and)
- [NODE\_TYPE\_BOOL\_NOT](../wiki/types.ui.editor.nodes#node_type_bool_not)
- [NODE\_TYPE\_BOOL\_OR](../wiki/types.ui.editor.nodes#node_type_bool_or)
- [NODE\_TYPE\_BOOL\_XOR](../wiki/types.ui.editor.nodes#node_type_bool_xor)
- [NODE\_TYPE\_CONSTANT](../wiki/types.ui.editor.nodes#node_type_constant)
- [NODE\_TYPE\_DATA\_IF](../wiki/types.ui.editor.nodes#node_type_data_if)
- [NODE\_TYPE\_DATA\_TO\_ON\_CHANGE](../wiki/types.ui.editor.nodes#node_type_data_to_on_change)
- [NODE\_TYPE\_DATA\_TO\_ON\_TRUE](../wiki/types.ui.editor.nodes#node_type_data_to_on_true)
- [NODE\_TYPE\_DATA\_TO\_TOKEN](../wiki/types.ui.editor.nodes#node_type_data_to_token)
- [NODE\_TYPE\_EVENT\_TO\_DATA](../wiki/types.ui.editor.nodes#node_type_event_to_data)
- [NODE\_TYPE\_FLOW\_IF](../wiki/types.ui.editor.nodes#node_type_flow_if)
- [NODE\_TYPE\_FLOW\_OPERATION](../wiki/types.ui.editor.nodes#node_type_flow_operation)
- [NODE\_TYPE\_FLOW\_SYNC](../wiki/types.ui.editor.nodes#node_type_flow_sync)
- [NODE\_TYPE\_GROUP](../wiki/types.ui.editor.nodes#node_type_group)
- [NODE\_TYPE\_MODULE](../wiki/types.ui.editor.nodes#node_type_module)
- [NODE\_TYPE\_PLACE](../wiki/types.ui.editor.nodes#node_type_place)
- [NODE\_TYPE\_START](../wiki/types.ui.editor.nodes#node_type_start)
- [NODE\_TYPE\_TOKEN\_TO\_DATA](../wiki/types.ui.editor.nodes#node_type_token_to_data)
- [NODE\_TYPE\_TRANSITION](../wiki/types.ui.editor.nodes#node_type_transition)
- [NODE\_TYPE\_VAR](../wiki/types.ui.editor.nodes#node_type_var)
- [NODE\_TYPE\_WAIT\_FOR](../wiki/types.ui.editor.nodes#node_type_wait_for)
- [PORT\_ACTION\_FIRE](../wiki/types.ui.editor.nodes#port_action_fire)
- [PORT\_ACTION\_FIRED](../wiki/types.ui.editor.nodes#port_action_fired)
- [PORT\_ACTION\_LOCK](../wiki/types.ui.editor.nodes#port_action_lock)
- [PORT\_ACTION\_RELEASE](../wiki/types.ui.editor.nodes#port_action_release)
- [PORT\_AVOID\_TOKEN](../wiki/types.ui.editor.nodes#port_avoid_token)
- [PORT\_CONSUME\_TOKEN](../wiki/types.ui.editor.nodes#port_consume_token)
- [PORT\_DATA](../wiki/types.ui.editor.nodes#port_data)
- [PORT\_EVENT](../wiki/types.ui.editor.nodes#port_event)
- [PORT\_FLOW\_OP\_DONE](../wiki/types.ui.editor.nodes#port_flow_op_done)
- [PORT\_FLOW\_OP\_ERROR](../wiki/types.ui.editor.nodes#port_flow_op_error)
- [PORT\_FLOW\_OP\_EXECUTE](../wiki/types.ui.editor.nodes#port_flow_op_execute)
- [PORT\_FUNCTION](../wiki/types.ui.editor.nodes#port_function)
- [PORT\_PLACE](../wiki/types.ui.editor.nodes#port_place)
- [PORT\_PRODUCE\_TOKEN](../wiki/types.ui.editor.nodes#port_produce_token)
- [PORT\_REQUIRE\_TOKEN](../wiki/types.ui.editor.nodes#port_require_token)
- [PORT\_SERVICE\_DONE](../wiki/types.ui.editor.nodes#port_service_done)
- [PORT\_SERVICE\_ERROR](../wiki/types.ui.editor.nodes#port_service_error)
- [PORT\_SERVICE\_RESULT](../wiki/types.ui.editor.nodes#port_service_result)
- [VALID\_ACTION\_PORTS](../wiki/types.ui.editor.nodes#valid_action_ports)
- [VALID\_BASE\_PORTS](../wiki/types.ui.editor.nodes#valid_base_ports)
- [VALID\_FLOW\_PORTS](../wiki/types.ui.editor.nodes#valid_flow_ports)
- [VALID\_NODES](../wiki/types.ui.editor.nodes#valid_nodes)
- [VALID\_PETRINET\_PORTS](../wiki/types.ui.editor.nodes#valid_petrinet_ports)
- [VALID\_PORTS](../wiki/types.ui.editor.nodes#valid_ports)
- [VALID\_SERVICE\_PORTS](../wiki/types.ui.editor.nodes#valid_service_ports)

### Variables

- [NODE\_TYPE\_BOOL\_AND](../wiki/types.ui.editor.nodes#node_type_bool_and-1)
- [NODE\_TYPE\_BOOL\_NOT](../wiki/types.ui.editor.nodes#node_type_bool_not-1)
- [NODE\_TYPE\_BOOL\_OR](../wiki/types.ui.editor.nodes#node_type_bool_or-1)
- [NODE\_TYPE\_BOOL\_XOR](../wiki/types.ui.editor.nodes#node_type_bool_xor-1)
- [NODE\_TYPE\_CONSTANT](../wiki/types.ui.editor.nodes#node_type_constant-1)
- [NODE\_TYPE\_DATA\_IF](../wiki/types.ui.editor.nodes#node_type_data_if-1)
- [NODE\_TYPE\_DATA\_TO\_ON\_CHANGE](../wiki/types.ui.editor.nodes#node_type_data_to_on_change-1)
- [NODE\_TYPE\_DATA\_TO\_ON\_TRUE](../wiki/types.ui.editor.nodes#node_type_data_to_on_true-1)
- [NODE\_TYPE\_DATA\_TO\_TOKEN](../wiki/types.ui.editor.nodes#node_type_data_to_token-1)
- [NODE\_TYPE\_EVENT\_TO\_DATA](../wiki/types.ui.editor.nodes#node_type_event_to_data-1)
- [NODE\_TYPE\_FLOW\_IF](../wiki/types.ui.editor.nodes#node_type_flow_if-1)
- [NODE\_TYPE\_FLOW\_OPERATION](../wiki/types.ui.editor.nodes#node_type_flow_operation-1)
- [NODE\_TYPE\_FLOW\_SYNC](../wiki/types.ui.editor.nodes#node_type_flow_sync-1)
- [NODE\_TYPE\_GROUP](../wiki/types.ui.editor.nodes#node_type_group-1)
- [NODE\_TYPE\_MODULE](../wiki/types.ui.editor.nodes#node_type_module-1)
- [NODE\_TYPE\_PLACE](../wiki/types.ui.editor.nodes#node_type_place-1)
- [NODE\_TYPE\_START](../wiki/types.ui.editor.nodes#node_type_start-1)
- [NODE\_TYPE\_TOKEN\_TO\_DATA](../wiki/types.ui.editor.nodes#node_type_token_to_data-1)
- [NODE\_TYPE\_TRANSITION](../wiki/types.ui.editor.nodes#node_type_transition-1)
- [NODE\_TYPE\_VAR](../wiki/types.ui.editor.nodes#node_type_var-1)
- [NODE\_TYPE\_WAIT\_FOR](../wiki/types.ui.editor.nodes#node_type_wait_for-1)
- [PORT\_ACTION\_FIRE](../wiki/types.ui.editor.nodes#port_action_fire-1)
- [PORT\_ACTION\_FIRED](../wiki/types.ui.editor.nodes#port_action_fired-1)
- [PORT\_ACTION\_LOCK](../wiki/types.ui.editor.nodes#port_action_lock-1)
- [PORT\_ACTION\_RELEASE](../wiki/types.ui.editor.nodes#port_action_release-1)
- [PORT\_AVOID\_TOKEN](../wiki/types.ui.editor.nodes#port_avoid_token-1)
- [PORT\_CONSUME\_TOKEN](../wiki/types.ui.editor.nodes#port_consume_token-1)
- [PORT\_DATA](../wiki/types.ui.editor.nodes#port_data-1)
- [PORT\_EVENT](../wiki/types.ui.editor.nodes#port_event-1)
- [PORT\_FLOW\_OP\_DONE](../wiki/types.ui.editor.nodes#port_flow_op_done-1)
- [PORT\_FLOW\_OP\_ERROR](../wiki/types.ui.editor.nodes#port_flow_op_error-1)
- [PORT\_FLOW\_OP\_EXECUTE](../wiki/types.ui.editor.nodes#port_flow_op_execute-1)
- [PORT\_FUNCTION](../wiki/types.ui.editor.nodes#port_function-1)
- [PORT\_PLACE](../wiki/types.ui.editor.nodes#port_place-1)
- [PORT\_PRODUCE\_TOKEN](../wiki/types.ui.editor.nodes#port_produce_token-1)
- [PORT\_REQUIRE\_TOKEN](../wiki/types.ui.editor.nodes#port_require_token-1)
- [PORT\_SERVICE\_DONE](../wiki/types.ui.editor.nodes#port_service_done-1)
- [PORT\_SERVICE\_ERROR](../wiki/types.ui.editor.nodes#port_service_error-1)
- [PORT\_SERVICE\_RESULT](../wiki/types.ui.editor.nodes#port_service_result-1)
- [VALID\_ACTION\_PORTS](../wiki/types.ui.editor.nodes#valid_action_ports-1)
- [VALID\_BASE\_PORTS](../wiki/types.ui.editor.nodes#valid_base_ports-1)
- [VALID\_FLOW\_PORTS](../wiki/types.ui.editor.nodes#valid_flow_ports-1)
- [VALID\_NODES](../wiki/types.ui.editor.nodes#valid_nodes-1)
- [VALID\_PETRINET\_PORTS](../wiki/types.ui.editor.nodes#valid_petrinet_ports-1)
- [VALID\_PORTS](../wiki/types.ui.editor.nodes#valid_ports-1)
- [VALID\_SERVICE\_PORTS](../wiki/types.ui.editor.nodes#valid_service_ports-1)

## Type Aliases

### NODE\_TYPE\_BOOL\_AND

Ƭ **NODE\_TYPE\_BOOL\_AND**: ``"node:bool:and"``

#### Defined in

[lib/types/ui/editor/INodes.ts:81](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L81)

[lib/types/ui/editor/INodes.ts:196](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L196)

___

### NODE\_TYPE\_BOOL\_NOT

Ƭ **NODE\_TYPE\_BOOL\_NOT**: ``"node:bool:not"``

#### Defined in

[lib/types/ui/editor/INodes.ts:79](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L79)

[lib/types/ui/editor/INodes.ts:194](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L194)

___

### NODE\_TYPE\_BOOL\_OR

Ƭ **NODE\_TYPE\_BOOL\_OR**: ``"node:bool:or"``

#### Defined in

[lib/types/ui/editor/INodes.ts:80](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L80)

[lib/types/ui/editor/INodes.ts:195](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L195)

___

### NODE\_TYPE\_BOOL\_XOR

Ƭ **NODE\_TYPE\_BOOL\_XOR**: ``"node:bool:xor"``

#### Defined in

[lib/types/ui/editor/INodes.ts:82](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L82)

[lib/types/ui/editor/INodes.ts:197](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L197)

___

### NODE\_TYPE\_CONSTANT

Ƭ **NODE\_TYPE\_CONSTANT**: ``"node:data:constant"``

#### Defined in

[lib/types/ui/editor/INodes.ts:63](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L63)

[lib/types/ui/editor/INodes.ts:179](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L179)

___

### NODE\_TYPE\_DATA\_IF

Ƭ **NODE\_TYPE\_DATA\_IF**: ``"node:data:if"``

#### Defined in

[lib/types/ui/editor/INodes.ts:78](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L78)

[lib/types/ui/editor/INodes.ts:193](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L193)

___

### NODE\_TYPE\_DATA\_TO\_ON\_CHANGE

Ƭ **NODE\_TYPE\_DATA\_TO\_ON\_CHANGE**: ``"node:converter:data-to-on-change"``

#### Defined in

[lib/types/ui/editor/INodes.ts:67](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L67)

[lib/types/ui/editor/INodes.ts:202](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L202)

___

### NODE\_TYPE\_DATA\_TO\_ON\_TRUE

Ƭ **NODE\_TYPE\_DATA\_TO\_ON\_TRUE**: ``"node:converter:data-to-on-true"``

#### Defined in

[lib/types/ui/editor/INodes.ts:66](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L66)

[lib/types/ui/editor/INodes.ts:204](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L204)

___

### NODE\_TYPE\_DATA\_TO\_TOKEN

Ƭ **NODE\_TYPE\_DATA\_TO\_TOKEN**: ``"node:converter:data-to-token"``

#### Defined in

[lib/types/ui/editor/INodes.ts:64](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L64)

[lib/types/ui/editor/INodes.ts:180](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L180)

___

### NODE\_TYPE\_EVENT\_TO\_DATA

Ƭ **NODE\_TYPE\_EVENT\_TO\_DATA**: ``"node:converter:event-to-data"``

#### Defined in

[lib/types/ui/editor/INodes.ts:68](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L68)

[lib/types/ui/editor/INodes.ts:206](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L206)

___

### NODE\_TYPE\_FLOW\_IF

Ƭ **NODE\_TYPE\_FLOW\_IF**: ``"node:flow:if"``

#### Defined in

[lib/types/ui/editor/INodes.ts:73](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L73)

[lib/types/ui/editor/INodes.ts:199](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L199)

___

### NODE\_TYPE\_FLOW\_OPERATION

Ƭ **NODE\_TYPE\_FLOW\_OPERATION**: ``"node:flow:operation"``

#### Defined in

[lib/types/ui/editor/INodes.ts:71](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L71)

[lib/types/ui/editor/INodes.ts:183](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L183)

___

### NODE\_TYPE\_FLOW\_SYNC

Ƭ **NODE\_TYPE\_FLOW\_SYNC**: ``"node:flow:sync"``

#### Defined in

[lib/types/ui/editor/INodes.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L72)

[lib/types/ui/editor/INodes.ts:198](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L198)

___

### NODE\_TYPE\_GROUP

Ƭ **NODE\_TYPE\_GROUP**: ``"node:group"``

#### Defined in

[lib/types/ui/editor/INodes.ts:62](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L62)

[lib/types/ui/editor/INodes.ts:178](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L178)

___

### NODE\_TYPE\_MODULE

Ƭ **NODE\_TYPE\_MODULE**: ``"node:module"``

#### Defined in

[lib/types/ui/editor/INodes.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L83)

[lib/types/ui/editor/INodes.ts:191](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L191)

___

### NODE\_TYPE\_PLACE

Ƭ **NODE\_TYPE\_PLACE**: ``"node:petrinet:place"``

#### Defined in

[lib/types/ui/editor/INodes.ts:75](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L75)

[lib/types/ui/editor/INodes.ts:185](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L185)

___

### NODE\_TYPE\_START

Ƭ **NODE\_TYPE\_START**: ``"node:flow:start"``

#### Defined in

[lib/types/ui/editor/INodes.ts:70](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L70)

[lib/types/ui/editor/INodes.ts:182](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L182)

___

### NODE\_TYPE\_TOKEN\_TO\_DATA

Ƭ **NODE\_TYPE\_TOKEN\_TO\_DATA**: ``"node:converter:token-to-data"``

#### Defined in

[lib/types/ui/editor/INodes.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L65)

[lib/types/ui/editor/INodes.ts:186](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L186)

___

### NODE\_TYPE\_TRANSITION

Ƭ **NODE\_TYPE\_TRANSITION**: ``"node:petrinet:transition"``

#### Defined in

[lib/types/ui/editor/INodes.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L76)

[lib/types/ui/editor/INodes.ts:188](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L188)

___

### NODE\_TYPE\_VAR

Ƭ **NODE\_TYPE\_VAR**: ``"node:data:constant"``

#### Defined in

[lib/types/ui/editor/INodes.ts:77](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L77)

[lib/types/ui/editor/INodes.ts:190](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L190)

___

### NODE\_TYPE\_WAIT\_FOR

Ƭ **NODE\_TYPE\_WAIT\_FOR**: ``"node:flow:wait-for"``

#### Defined in

[lib/types/ui/editor/INodes.ts:74](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L74)

[lib/types/ui/editor/INodes.ts:200](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L200)

___

### PORT\_ACTION\_FIRE

Ƭ **PORT\_ACTION\_FIRE**: ``"transition.control.fire"``

#### Defined in

[lib/types/ui/editor/INodes.ts:35](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L35)

[lib/types/ui/editor/INodes.ts:147](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L147)

___

### PORT\_ACTION\_FIRED

Ƭ **PORT\_ACTION\_FIRED**: ``"transition.control.fired"``

#### Defined in

[lib/types/ui/editor/INodes.ts:36](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L36)

[lib/types/ui/editor/INodes.ts:148](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L148)

___

### PORT\_ACTION\_LOCK

Ƭ **PORT\_ACTION\_LOCK**: ``"transition.control.lock"``

#### Defined in

[lib/types/ui/editor/INodes.ts:38](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L38)

[lib/types/ui/editor/INodes.ts:151](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L151)

___

### PORT\_ACTION\_RELEASE

Ƭ **PORT\_ACTION\_RELEASE**: ``"transition.control.release"``

#### Defined in

[lib/types/ui/editor/INodes.ts:37](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L37)

[lib/types/ui/editor/INodes.ts:149](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L149)

___

### PORT\_AVOID\_TOKEN

Ƭ **PORT\_AVOID\_TOKEN**: ``"transition.input.avoid"``

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

**`Desc`**

[description]

#### Defined in

[lib/types/ui/editor/INodes.ts:7](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L7)

[lib/types/ui/editor/INodes.ts:109](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L109)

___

### PORT\_CONSUME\_TOKEN

Ƭ **PORT\_CONSUME\_TOKEN**: ``"transition.input.consume"``

#### Defined in

[lib/types/ui/editor/INodes.ts:8](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L8)

[lib/types/ui/editor/INodes.ts:110](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L110)

___

### PORT\_DATA

Ƭ **PORT\_DATA**: ``"data"``

#### Defined in

[lib/types/ui/editor/INodes.ts:20](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L20)

[lib/types/ui/editor/INodes.ts:126](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L126)

___

### PORT\_EVENT

Ƭ **PORT\_EVENT**: ``"event"``

#### Defined in

[lib/types/ui/editor/INodes.ts:21](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L21)

[lib/types/ui/editor/INodes.ts:127](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L127)

___

### PORT\_FLOW\_OP\_DONE

Ƭ **PORT\_FLOW\_OP\_DONE**: ``"flow.operation.done"``

#### Defined in

[lib/types/ui/editor/INodes.ts:27](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L27)

[lib/types/ui/editor/INodes.ts:138](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L138)

___

### PORT\_FLOW\_OP\_ERROR

Ƭ **PORT\_FLOW\_OP\_ERROR**: ``"flow.operation.error"``

#### Defined in

[lib/types/ui/editor/INodes.ts:28](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L28)

[lib/types/ui/editor/INodes.ts:139](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L139)

___

### PORT\_FLOW\_OP\_EXECUTE

Ƭ **PORT\_FLOW\_OP\_EXECUTE**: ``"flow.operation.start"``

#### Defined in

[lib/types/ui/editor/INodes.ts:26](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L26)

[lib/types/ui/editor/INodes.ts:136](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L136)

___

### PORT\_FUNCTION

Ƭ **PORT\_FUNCTION**: ``"function"``

#### Defined in

[lib/types/ui/editor/INodes.ts:22](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L22)

[lib/types/ui/editor/INodes.ts:128](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L128)

___

### PORT\_PLACE

Ƭ **PORT\_PLACE**: ``"place"``

#### Defined in

[lib/types/ui/editor/INodes.ts:11](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L11)

[lib/types/ui/editor/INodes.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L116)

___

### PORT\_PRODUCE\_TOKEN

Ƭ **PORT\_PRODUCE\_TOKEN**: ``"transition.output.produce"``

#### Defined in

[lib/types/ui/editor/INodes.ts:10](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L10)

[lib/types/ui/editor/INodes.ts:114](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L114)

___

### PORT\_REQUIRE\_TOKEN

Ƭ **PORT\_REQUIRE\_TOKEN**: ``"transition.input.require"``

#### Defined in

[lib/types/ui/editor/INodes.ts:9](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L9)

[lib/types/ui/editor/INodes.ts:112](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L112)

___

### PORT\_SERVICE\_DONE

Ƭ **PORT\_SERVICE\_DONE**: ``"service.done"``

#### Defined in

[lib/types/ui/editor/INodes.ts:46](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L46)

[lib/types/ui/editor/INodes.ts:160](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L160)

___

### PORT\_SERVICE\_ERROR

Ƭ **PORT\_SERVICE\_ERROR**: ``"service.error"``

#### Defined in

[lib/types/ui/editor/INodes.ts:47](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L47)

[lib/types/ui/editor/INodes.ts:161](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L161)

___

### PORT\_SERVICE\_RESULT

Ƭ **PORT\_SERVICE\_RESULT**: ``"service.result"``

#### Defined in

[lib/types/ui/editor/INodes.ts:48](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L48)

[lib/types/ui/editor/INodes.ts:162](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L162)

___

### VALID\_ACTION\_PORTS

Ƭ **VALID\_ACTION\_PORTS**: [`PORT_ACTION_FIRE`](../wiki/types.ui.editor.nodes#port_action_fire-1) \| [`PORT_ACTION_FIRED`](../wiki/types.ui.editor.nodes#port_action_fired-1) \| [`PORT_ACTION_RELEASE`](../wiki/types.ui.editor.nodes#port_action_release-1) \| [`PORT_ACTION_LOCK`](../wiki/types.ui.editor.nodes#port_action_lock-1)

#### Defined in

[lib/types/ui/editor/INodes.ts:40](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L40)

[lib/types/ui/editor/INodes.ts:153](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L153)

___

### VALID\_BASE\_PORTS

Ƭ **VALID\_BASE\_PORTS**: [`PORT_DATA`](../wiki/types.ui.editor.nodes#port_data-1) \| [`PORT_EVENT`](../wiki/types.ui.editor.nodes#port_event-1) \| [`PORT_FUNCTION`](../wiki/types.ui.editor.nodes#port_function-1)

#### Defined in

[lib/types/ui/editor/INodes.ts:24](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L24)

[lib/types/ui/editor/INodes.ts:130](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L130)

___

### VALID\_FLOW\_PORTS

Ƭ **VALID\_FLOW\_PORTS**: [`PORT_FLOW_OP_EXECUTE`](../wiki/types.ui.editor.nodes#port_flow_op_execute-1) \| [`PORT_FLOW_OP_DONE`](../wiki/types.ui.editor.nodes#port_flow_op_done-1) \| [`PORT_FLOW_OP_ERROR`](../wiki/types.ui.editor.nodes#port_flow_op_error-1)

#### Defined in

[lib/types/ui/editor/INodes.ts:30](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L30)

[lib/types/ui/editor/INodes.ts:141](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L141)

___

### VALID\_NODES

Ƭ **VALID\_NODES**: [`NODE_TYPE_GROUP`](../wiki/types.ui.editor.nodes#node_type_group-1) \| [`NODE_TYPE_CONSTANT`](../wiki/types.ui.editor.nodes#node_type_constant-1) \| [`NODE_TYPE_DATA_TO_TOKEN`](../wiki/types.ui.editor.nodes#node_type_data_to_token-1) \| [`NODE_TYPE_START`](../wiki/types.ui.editor.nodes#node_type_start-1) \| [`NODE_TYPE_FLOW_OPERATION`](../wiki/types.ui.editor.nodes#node_type_flow_operation-1) \| [`NODE_TYPE_FLOW_SYNC`](../wiki/types.ui.editor.nodes#node_type_flow_sync-1) \| [`NODE_TYPE_FLOW_IF`](../wiki/types.ui.editor.nodes#node_type_flow_if-1) \| [`NODE_TYPE_WAIT_FOR`](../wiki/types.ui.editor.nodes#node_type_wait_for-1) \| [`NODE_TYPE_PLACE`](../wiki/types.ui.editor.nodes#node_type_place-1) \| [`NODE_TYPE_TOKEN_TO_DATA`](../wiki/types.ui.editor.nodes#node_type_token_to_data-1) \| [`NODE_TYPE_TRANSITION`](../wiki/types.ui.editor.nodes#node_type_transition-1) \| [`NODE_TYPE_VAR`](../wiki/types.ui.editor.nodes#node_type_var-1) \| [`NODE_TYPE_MODULE`](../wiki/types.ui.editor.nodes#node_type_module-1) \| [`NODE_TYPE_DATA_IF`](../wiki/types.ui.editor.nodes#node_type_data_if-1) \| [`NODE_TYPE_BOOL_NOT`](../wiki/types.ui.editor.nodes#node_type_bool_not-1) \| [`NODE_TYPE_BOOL_OR`](../wiki/types.ui.editor.nodes#node_type_bool_or-1) \| [`NODE_TYPE_BOOL_AND`](../wiki/types.ui.editor.nodes#node_type_bool_and-1) \| [`NODE_TYPE_BOOL_XOR`](../wiki/types.ui.editor.nodes#node_type_bool_xor-1) \| [`NODE_TYPE_DATA_TO_ON_TRUE`](../wiki/types.ui.editor.nodes#node_type_data_to_on_true-1) \| [`NODE_TYPE_DATA_TO_ON_CHANGE`](../wiki/types.ui.editor.nodes#node_type_data_to_on_change-1) \| [`NODE_TYPE_EVENT_TO_DATA`](../wiki/types.ui.editor.nodes#node_type_event_to_data-1) \| [`VALID_PORTS`](../wiki/types.ui.editor.nodes#valid_ports-1)

#### Defined in

[lib/types/ui/editor/INodes.ts:85](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L85)

[lib/types/ui/editor/INodes.ts:209](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L209)

___

### VALID\_PETRINET\_PORTS

Ƭ **VALID\_PETRINET\_PORTS**: [`PORT_AVOID_TOKEN`](../wiki/types.ui.editor.nodes#port_avoid_token-1) \| [`PORT_CONSUME_TOKEN`](../wiki/types.ui.editor.nodes#port_consume_token-1) \| [`PORT_REQUIRE_TOKEN`](../wiki/types.ui.editor.nodes#port_require_token-1) \| [`PORT_PRODUCE_TOKEN`](../wiki/types.ui.editor.nodes#port_produce_token-1) \| [`PORT_PLACE`](../wiki/types.ui.editor.nodes#port_place-1)

#### Defined in

[lib/types/ui/editor/INodes.ts:13](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L13)

[lib/types/ui/editor/INodes.ts:118](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L118)

___

### VALID\_PORTS

Ƭ **VALID\_PORTS**: [`VALID_PETRINET_PORTS`](../wiki/types.ui.editor.nodes#valid_petrinet_ports-1) \| [`VALID_BASE_PORTS`](../wiki/types.ui.editor.nodes#valid_base_ports-1) \| [`VALID_FLOW_PORTS`](../wiki/types.ui.editor.nodes#valid_flow_ports-1) \| [`VALID_ACTION_PORTS`](../wiki/types.ui.editor.nodes#valid_action_ports-1) \| [`VALID_SERVICE_PORTS`](../wiki/types.ui.editor.nodes#valid_service_ports-1)

#### Defined in

[lib/types/ui/editor/INodes.ts:55](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L55)

[lib/types/ui/editor/INodes.ts:170](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L170)

___

### VALID\_SERVICE\_PORTS

Ƭ **VALID\_SERVICE\_PORTS**: [`PORT_SERVICE_DONE`](../wiki/types.ui.editor.nodes#port_service_done-1) \| [`PORT_SERVICE_ERROR`](../wiki/types.ui.editor.nodes#port_service_error-1) \| [`PORT_SERVICE_RESULT`](../wiki/types.ui.editor.nodes#port_service_result-1)

#### Defined in

[lib/types/ui/editor/INodes.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L50)

[lib/types/ui/editor/INodes.ts:164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L164)

## Variables

### NODE\_TYPE\_BOOL\_AND

• **NODE\_TYPE\_BOOL\_AND**: ``"node:bool:and"``

#### Defined in

[lib/types/ui/editor/INodes.ts:81](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L81)

[lib/types/ui/editor/INodes.ts:196](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L196)

___

### NODE\_TYPE\_BOOL\_NOT

• **NODE\_TYPE\_BOOL\_NOT**: ``"node:bool:not"``

#### Defined in

[lib/types/ui/editor/INodes.ts:79](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L79)

[lib/types/ui/editor/INodes.ts:194](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L194)

___

### NODE\_TYPE\_BOOL\_OR

• **NODE\_TYPE\_BOOL\_OR**: ``"node:bool:or"``

#### Defined in

[lib/types/ui/editor/INodes.ts:80](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L80)

[lib/types/ui/editor/INodes.ts:195](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L195)

___

### NODE\_TYPE\_BOOL\_XOR

• **NODE\_TYPE\_BOOL\_XOR**: ``"node:bool:xor"``

#### Defined in

[lib/types/ui/editor/INodes.ts:82](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L82)

[lib/types/ui/editor/INodes.ts:197](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L197)

___

### NODE\_TYPE\_CONSTANT

• **NODE\_TYPE\_CONSTANT**: ``"node:data:constant"``

#### Defined in

[lib/types/ui/editor/INodes.ts:63](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L63)

[lib/types/ui/editor/INodes.ts:179](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L179)

___

### NODE\_TYPE\_DATA\_IF

• **NODE\_TYPE\_DATA\_IF**: ``"node:data:if"``

#### Defined in

[lib/types/ui/editor/INodes.ts:78](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L78)

[lib/types/ui/editor/INodes.ts:193](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L193)

___

### NODE\_TYPE\_DATA\_TO\_ON\_CHANGE

• **NODE\_TYPE\_DATA\_TO\_ON\_CHANGE**: ``"node:converter:data-to-on-change"``

#### Defined in

[lib/types/ui/editor/INodes.ts:67](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L67)

[lib/types/ui/editor/INodes.ts:202](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L202)

___

### NODE\_TYPE\_DATA\_TO\_ON\_TRUE

• **NODE\_TYPE\_DATA\_TO\_ON\_TRUE**: ``"node:converter:data-to-on-true"``

#### Defined in

[lib/types/ui/editor/INodes.ts:66](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L66)

[lib/types/ui/editor/INodes.ts:204](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L204)

___

### NODE\_TYPE\_DATA\_TO\_TOKEN

• **NODE\_TYPE\_DATA\_TO\_TOKEN**: ``"node:converter:data-to-token"``

#### Defined in

[lib/types/ui/editor/INodes.ts:64](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L64)

[lib/types/ui/editor/INodes.ts:180](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L180)

___

### NODE\_TYPE\_EVENT\_TO\_DATA

• **NODE\_TYPE\_EVENT\_TO\_DATA**: ``"node:converter:event-to-data"``

#### Defined in

[lib/types/ui/editor/INodes.ts:68](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L68)

[lib/types/ui/editor/INodes.ts:206](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L206)

___

### NODE\_TYPE\_FLOW\_IF

• **NODE\_TYPE\_FLOW\_IF**: ``"node:flow:if"``

#### Defined in

[lib/types/ui/editor/INodes.ts:73](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L73)

[lib/types/ui/editor/INodes.ts:199](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L199)

___

### NODE\_TYPE\_FLOW\_OPERATION

• **NODE\_TYPE\_FLOW\_OPERATION**: ``"node:flow:operation"``

#### Defined in

[lib/types/ui/editor/INodes.ts:71](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L71)

[lib/types/ui/editor/INodes.ts:183](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L183)

___

### NODE\_TYPE\_FLOW\_SYNC

• **NODE\_TYPE\_FLOW\_SYNC**: ``"node:flow:sync"``

#### Defined in

[lib/types/ui/editor/INodes.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L72)

[lib/types/ui/editor/INodes.ts:198](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L198)

___

### NODE\_TYPE\_GROUP

• **NODE\_TYPE\_GROUP**: ``"node:group"``

#### Defined in

[lib/types/ui/editor/INodes.ts:62](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L62)

[lib/types/ui/editor/INodes.ts:178](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L178)

___

### NODE\_TYPE\_MODULE

• **NODE\_TYPE\_MODULE**: ``"node:module"``

#### Defined in

[lib/types/ui/editor/INodes.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L83)

[lib/types/ui/editor/INodes.ts:191](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L191)

___

### NODE\_TYPE\_PLACE

• **NODE\_TYPE\_PLACE**: ``"node:petrinet:place"``

#### Defined in

[lib/types/ui/editor/INodes.ts:75](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L75)

[lib/types/ui/editor/INodes.ts:185](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L185)

___

### NODE\_TYPE\_START

• **NODE\_TYPE\_START**: ``"node:flow:start"``

#### Defined in

[lib/types/ui/editor/INodes.ts:70](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L70)

[lib/types/ui/editor/INodes.ts:182](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L182)

___

### NODE\_TYPE\_TOKEN\_TO\_DATA

• **NODE\_TYPE\_TOKEN\_TO\_DATA**: ``"node:converter:token-to-data"``

#### Defined in

[lib/types/ui/editor/INodes.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L65)

[lib/types/ui/editor/INodes.ts:186](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L186)

___

### NODE\_TYPE\_TRANSITION

• **NODE\_TYPE\_TRANSITION**: ``"node:petrinet:transition"``

#### Defined in

[lib/types/ui/editor/INodes.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L76)

[lib/types/ui/editor/INodes.ts:188](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L188)

___

### NODE\_TYPE\_VAR

• **NODE\_TYPE\_VAR**: ``"node:data:constant"``

#### Defined in

[lib/types/ui/editor/INodes.ts:77](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L77)

[lib/types/ui/editor/INodes.ts:190](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L190)

___

### NODE\_TYPE\_WAIT\_FOR

• **NODE\_TYPE\_WAIT\_FOR**: ``"node:flow:wait-for"``

#### Defined in

[lib/types/ui/editor/INodes.ts:74](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L74)

[lib/types/ui/editor/INodes.ts:200](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L200)

___

### PORT\_ACTION\_FIRE

• **PORT\_ACTION\_FIRE**: ``"transition.control.fire"``

#### Defined in

[lib/types/ui/editor/INodes.ts:35](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L35)

[lib/types/ui/editor/INodes.ts:147](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L147)

___

### PORT\_ACTION\_FIRED

• **PORT\_ACTION\_FIRED**: ``"transition.control.fired"``

#### Defined in

[lib/types/ui/editor/INodes.ts:36](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L36)

[lib/types/ui/editor/INodes.ts:148](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L148)

___

### PORT\_ACTION\_LOCK

• **PORT\_ACTION\_LOCK**: ``"transition.control.lock"``

#### Defined in

[lib/types/ui/editor/INodes.ts:38](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L38)

[lib/types/ui/editor/INodes.ts:151](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L151)

___

### PORT\_ACTION\_RELEASE

• **PORT\_ACTION\_RELEASE**: ``"transition.control.release"``

#### Defined in

[lib/types/ui/editor/INodes.ts:37](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L37)

[lib/types/ui/editor/INodes.ts:149](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L149)

___

### PORT\_AVOID\_TOKEN

• **PORT\_AVOID\_TOKEN**: ``"transition.input.avoid"``

#### Defined in

[lib/types/ui/editor/INodes.ts:7](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L7)

[lib/types/ui/editor/INodes.ts:109](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L109)

___

### PORT\_CONSUME\_TOKEN

• **PORT\_CONSUME\_TOKEN**: ``"transition.input.consume"``

#### Defined in

[lib/types/ui/editor/INodes.ts:8](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L8)

[lib/types/ui/editor/INodes.ts:110](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L110)

___

### PORT\_DATA

• **PORT\_DATA**: ``"data"``

#### Defined in

[lib/types/ui/editor/INodes.ts:20](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L20)

[lib/types/ui/editor/INodes.ts:126](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L126)

___

### PORT\_EVENT

• **PORT\_EVENT**: ``"event"``

#### Defined in

[lib/types/ui/editor/INodes.ts:21](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L21)

[lib/types/ui/editor/INodes.ts:127](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L127)

___

### PORT\_FLOW\_OP\_DONE

• **PORT\_FLOW\_OP\_DONE**: ``"flow.operation.done"``

#### Defined in

[lib/types/ui/editor/INodes.ts:27](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L27)

[lib/types/ui/editor/INodes.ts:138](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L138)

___

### PORT\_FLOW\_OP\_ERROR

• **PORT\_FLOW\_OP\_ERROR**: ``"flow.operation.error"``

#### Defined in

[lib/types/ui/editor/INodes.ts:28](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L28)

[lib/types/ui/editor/INodes.ts:139](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L139)

___

### PORT\_FLOW\_OP\_EXECUTE

• **PORT\_FLOW\_OP\_EXECUTE**: ``"flow.operation.start"``

#### Defined in

[lib/types/ui/editor/INodes.ts:26](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L26)

[lib/types/ui/editor/INodes.ts:136](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L136)

___

### PORT\_FUNCTION

• **PORT\_FUNCTION**: ``"function"``

#### Defined in

[lib/types/ui/editor/INodes.ts:22](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L22)

[lib/types/ui/editor/INodes.ts:128](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L128)

___

### PORT\_PLACE

• **PORT\_PLACE**: ``"place"``

#### Defined in

[lib/types/ui/editor/INodes.ts:11](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L11)

[lib/types/ui/editor/INodes.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L116)

___

### PORT\_PRODUCE\_TOKEN

• **PORT\_PRODUCE\_TOKEN**: ``"transition.output.produce"``

#### Defined in

[lib/types/ui/editor/INodes.ts:10](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L10)

[lib/types/ui/editor/INodes.ts:114](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L114)

___

### PORT\_REQUIRE\_TOKEN

• **PORT\_REQUIRE\_TOKEN**: ``"transition.input.require"``

#### Defined in

[lib/types/ui/editor/INodes.ts:9](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L9)

[lib/types/ui/editor/INodes.ts:112](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L112)

___

### PORT\_SERVICE\_DONE

• **PORT\_SERVICE\_DONE**: ``"service.done"``

#### Defined in

[lib/types/ui/editor/INodes.ts:46](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L46)

[lib/types/ui/editor/INodes.ts:160](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L160)

___

### PORT\_SERVICE\_ERROR

• **PORT\_SERVICE\_ERROR**: ``"service.error"``

#### Defined in

[lib/types/ui/editor/INodes.ts:47](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L47)

[lib/types/ui/editor/INodes.ts:161](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L161)

___

### PORT\_SERVICE\_RESULT

• **PORT\_SERVICE\_RESULT**: ``"service.result"``

#### Defined in

[lib/types/ui/editor/INodes.ts:48](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L48)

[lib/types/ui/editor/INodes.ts:162](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L162)

___

### VALID\_ACTION\_PORTS

• **VALID\_ACTION\_PORTS**: [`VALID_ACTION_PORTS`](../wiki/types.ui.editor.nodes#valid_action_ports-1)[]

#### Defined in

[lib/types/ui/editor/INodes.ts:40](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L40)

[lib/types/ui/editor/INodes.ts:153](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L153)

___

### VALID\_BASE\_PORTS

• **VALID\_BASE\_PORTS**: [`VALID_BASE_PORTS`](../wiki/types.ui.editor.nodes#valid_base_ports-1)[]

#### Defined in

[lib/types/ui/editor/INodes.ts:24](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L24)

[lib/types/ui/editor/INodes.ts:130](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L130)

___

### VALID\_FLOW\_PORTS

• **VALID\_FLOW\_PORTS**: [`VALID_FLOW_PORTS`](../wiki/types.ui.editor.nodes#valid_flow_ports-1)[]

#### Defined in

[lib/types/ui/editor/INodes.ts:30](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L30)

[lib/types/ui/editor/INodes.ts:141](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L141)

___

### VALID\_NODES

• **VALID\_NODES**: [`VALID_NODES`](../wiki/types.ui.editor.nodes#valid_nodes-1)[]

#### Defined in

[lib/types/ui/editor/INodes.ts:85](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L85)

[lib/types/ui/editor/INodes.ts:209](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L209)

___

### VALID\_PETRINET\_PORTS

• **VALID\_PETRINET\_PORTS**: [`VALID_PETRINET_PORTS`](../wiki/types.ui.editor.nodes#valid_petrinet_ports-1)[]

#### Defined in

[lib/types/ui/editor/INodes.ts:13](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L13)

[lib/types/ui/editor/INodes.ts:118](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L118)

___

### VALID\_PORTS

• **VALID\_PORTS**: [`VALID_PORTS`](../wiki/types.ui.editor.nodes#valid_ports-1)[]

#### Defined in

[lib/types/ui/editor/INodes.ts:55](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L55)

[lib/types/ui/editor/INodes.ts:170](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L170)

___

### VALID\_SERVICE\_PORTS

• **VALID\_SERVICE\_PORTS**: (``"service.done"`` \| ``"service.error"`` \| ``"service.result"``)[]

#### Defined in

[lib/types/ui/editor/INodes.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L50)

[lib/types/ui/editor/INodes.ts:164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/INodes.ts#L164)
