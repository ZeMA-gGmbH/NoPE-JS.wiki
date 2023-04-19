# Namespace: editor

[types](../wiki/types).[ui](../wiki/types.ui).editor

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

## Table of contents

### References

- [EDGE\_TYPE\_INFO\_CONSUME\_DATA](../wiki/types.ui.editor#edge_type_info_consume_data)
- [EDGE\_TYPE\_INFO\_CONSUME\_EVENT](../wiki/types.ui.editor#edge_type_info_consume_event)
- [EDGE\_TYPE\_INFO\_CONSUME\_PATH](../wiki/types.ui.editor#edge_type_info_consume_path)
- [EDGE\_TYPE\_INFO\_IS\_SUB\_INFO](../wiki/types.ui.editor#edge_type_info_is_sub_info)
- [EDGE\_TYPE\_LOGIC\_AVOIDS](../wiki/types.ui.editor#edge_type_logic_avoids)
- [EDGE\_TYPE\_LOGIC\_CONSUME\_TOKEN](../wiki/types.ui.editor#edge_type_logic_consume_token)
- [EDGE\_TYPE\_LOGIC\_PRODUCE\_TOKEN](../wiki/types.ui.editor#edge_type_logic_produce_token)
- [EDGE\_TYPE\_LOGIC\_RELEASES](../wiki/types.ui.editor#edge_type_logic_releases)
- [EDGE\_TYPE\_LOGIC\_REMOVE\_RELEASES](../wiki/types.ui.editor#edge_type_logic_remove_releases)
- [EDGE\_TYPE\_LOGIC\_REQUIRES](../wiki/types.ui.editor#edge_type_logic_requires)
- [EDGE\_TYPE\_LOGIC\_TRIGGERS](../wiki/types.ui.editor#edge_type_logic_triggers)
- [EDGE\_TYPE\_PLANNER\_AVOIDS](../wiki/types.ui.editor#edge_type_planner_avoids)
- [EDGE\_TYPE\_PLANNER\_LEADS\_TO](../wiki/types.ui.editor#edge_type_planner_leads_to)
- [EDGE\_TYPE\_PLANNER\_RELEASES](../wiki/types.ui.editor#edge_type_planner_releases)
- [EDGE\_TYPE\_PLANNER\_REQUIRES](../wiki/types.ui.editor#edge_type_planner_requires)
- [IBaseEdge](../wiki/types.ui.editor#ibaseedge)
- [IBaseNode](../wiki/types.ui.editor#ibasenode)
- [IPort](../wiki/types.ui.editor#iport)
- [NODE\_TYPE\_BOOL\_AND](../wiki/types.ui.editor#node_type_bool_and)
- [NODE\_TYPE\_BOOL\_NOT](../wiki/types.ui.editor#node_type_bool_not)
- [NODE\_TYPE\_BOOL\_OR](../wiki/types.ui.editor#node_type_bool_or)
- [NODE\_TYPE\_BOOL\_XOR](../wiki/types.ui.editor#node_type_bool_xor)
- [NODE\_TYPE\_CONSTANT](../wiki/types.ui.editor#node_type_constant)
- [NODE\_TYPE\_DATA\_IF](../wiki/types.ui.editor#node_type_data_if)
- [NODE\_TYPE\_DATA\_TO\_ON\_CHANGE](../wiki/types.ui.editor#node_type_data_to_on_change)
- [NODE\_TYPE\_DATA\_TO\_ON\_TRUE](../wiki/types.ui.editor#node_type_data_to_on_true)
- [NODE\_TYPE\_DATA\_TO\_TOKEN](../wiki/types.ui.editor#node_type_data_to_token)
- [NODE\_TYPE\_EVENT\_TO\_DATA](../wiki/types.ui.editor#node_type_event_to_data)
- [NODE\_TYPE\_FLOW\_IF](../wiki/types.ui.editor#node_type_flow_if)
- [NODE\_TYPE\_FLOW\_OPERATION](../wiki/types.ui.editor#node_type_flow_operation)
- [NODE\_TYPE\_FLOW\_SYNC](../wiki/types.ui.editor#node_type_flow_sync)
- [NODE\_TYPE\_GROUP](../wiki/types.ui.editor#node_type_group)
- [NODE\_TYPE\_MODULE](../wiki/types.ui.editor#node_type_module)
- [NODE\_TYPE\_PLACE](../wiki/types.ui.editor#node_type_place)
- [NODE\_TYPE\_START](../wiki/types.ui.editor#node_type_start)
- [NODE\_TYPE\_TOKEN\_TO\_DATA](../wiki/types.ui.editor#node_type_token_to_data)
- [NODE\_TYPE\_TRANSITION](../wiki/types.ui.editor#node_type_transition)
- [NODE\_TYPE\_VAR](../wiki/types.ui.editor#node_type_var)
- [NODE\_TYPE\_WAIT\_FOR](../wiki/types.ui.editor#node_type_wait_for)
- [PE](../wiki/types.ui.editor#pe)
- [PN](../wiki/types.ui.editor#pn)
- [PORT\_ACTION\_FIRE](../wiki/types.ui.editor#port_action_fire)
- [PORT\_ACTION\_FIRED](../wiki/types.ui.editor#port_action_fired)
- [PORT\_ACTION\_LOCK](../wiki/types.ui.editor#port_action_lock)
- [PORT\_ACTION\_RELEASE](../wiki/types.ui.editor#port_action_release)
- [PORT\_AVOID\_TOKEN](../wiki/types.ui.editor#port_avoid_token)
- [PORT\_CONSUME\_TOKEN](../wiki/types.ui.editor#port_consume_token)
- [PORT\_DATA](../wiki/types.ui.editor#port_data)
- [PORT\_EVENT](../wiki/types.ui.editor#port_event)
- [PORT\_FLOW\_OP\_DONE](../wiki/types.ui.editor#port_flow_op_done)
- [PORT\_FLOW\_OP\_ERROR](../wiki/types.ui.editor#port_flow_op_error)
- [PORT\_FLOW\_OP\_EXECUTE](../wiki/types.ui.editor#port_flow_op_execute)
- [PORT\_FUNCTION](../wiki/types.ui.editor#port_function)
- [PORT\_PLACE](../wiki/types.ui.editor#port_place)
- [PORT\_PRODUCE\_TOKEN](../wiki/types.ui.editor#port_produce_token)
- [PORT\_REQUIRE\_TOKEN](../wiki/types.ui.editor#port_require_token)
- [PORT\_SERVICE\_DONE](../wiki/types.ui.editor#port_service_done)
- [PORT\_SERVICE\_ERROR](../wiki/types.ui.editor#port_service_error)
- [PORT\_SERVICE\_RESULT](../wiki/types.ui.editor#port_service_result)
- [TRenderConfigureServicePage](../wiki/types.ui.editor#trenderconfigureservicepage)
- [VALID\_ACTION\_PORTS](../wiki/types.ui.editor#valid_action_ports)
- [VALID\_BASE\_PORTS](../wiki/types.ui.editor#valid_base_ports)
- [VALID\_EDGES](../wiki/types.ui.editor#valid_edges)
- [VALID\_FLOW\_PORTS](../wiki/types.ui.editor#valid_flow_ports)
- [VALID\_NODES](../wiki/types.ui.editor#valid_nodes)
- [VALID\_PETRINET\_PORTS](../wiki/types.ui.editor#valid_petrinet_ports)
- [VALID\_PORTS](../wiki/types.ui.editor#valid_ports)
- [VALID\_SERVICE\_PORTS](../wiki/types.ui.editor#valid_service_ports)

### Namespaces

- [callbacks](../wiki/types.ui.editor.callbacks)
- [edges](../wiki/types.ui.editor.edges)
- [nodes](../wiki/types.ui.editor.nodes)

### Interfaces

- [IServiceEditPage](../wiki/types.ui.editor.IServiceEditPage)

### Type Aliases

- [TGetPorts](../wiki/types.ui.editor#tgetports)
- [TServiceGetPortsReturn](../wiki/types.ui.editor#tservicegetportsreturn)

## References

### EDGE\_TYPE\_INFO\_CONSUME\_DATA

Re-exports [EDGE_TYPE_INFO_CONSUME_DATA](../wiki/types.ui.editor.edges#edge_type_info_consume_data-1)

___

### EDGE\_TYPE\_INFO\_CONSUME\_EVENT

Re-exports [EDGE_TYPE_INFO_CONSUME_EVENT](../wiki/types.ui.editor.edges#edge_type_info_consume_event-1)

___

### EDGE\_TYPE\_INFO\_CONSUME\_PATH

Re-exports [EDGE_TYPE_INFO_CONSUME_PATH](../wiki/types.ui.editor.edges#edge_type_info_consume_path-1)

___

### EDGE\_TYPE\_INFO\_IS\_SUB\_INFO

Re-exports [EDGE_TYPE_INFO_IS_SUB_INFO](../wiki/types.ui.editor.edges#edge_type_info_is_sub_info-1)

___

### EDGE\_TYPE\_LOGIC\_AVOIDS

Re-exports [EDGE_TYPE_LOGIC_AVOIDS](../wiki/types.ui.editor.edges#edge_type_logic_avoids-1)

___

### EDGE\_TYPE\_LOGIC\_CONSUME\_TOKEN

Re-exports [EDGE_TYPE_LOGIC_CONSUME_TOKEN](../wiki/types.ui.editor.edges#edge_type_logic_consume_token-1)

___

### EDGE\_TYPE\_LOGIC\_PRODUCE\_TOKEN

Re-exports [EDGE_TYPE_LOGIC_PRODUCE_TOKEN](../wiki/types.ui.editor.edges#edge_type_logic_produce_token-1)

___

### EDGE\_TYPE\_LOGIC\_RELEASES

Re-exports [EDGE_TYPE_LOGIC_RELEASES](../wiki/types.ui.editor.edges#edge_type_logic_releases-1)

___

### EDGE\_TYPE\_LOGIC\_REMOVE\_RELEASES

Re-exports [EDGE_TYPE_LOGIC_REMOVE_RELEASES](../wiki/types.ui.editor.edges#edge_type_logic_remove_releases-1)

___

### EDGE\_TYPE\_LOGIC\_REQUIRES

Re-exports [EDGE_TYPE_LOGIC_REQUIRES](../wiki/types.ui.editor.edges#edge_type_logic_requires-1)

___

### EDGE\_TYPE\_LOGIC\_TRIGGERS

Re-exports [EDGE_TYPE_LOGIC_TRIGGERS](../wiki/types.ui.editor.edges#edge_type_logic_triggers-1)

___

### EDGE\_TYPE\_PLANNER\_AVOIDS

Re-exports [EDGE_TYPE_PLANNER_AVOIDS](../wiki/types.ui.editor.edges#edge_type_planner_avoids-1)

___

### EDGE\_TYPE\_PLANNER\_LEADS\_TO

Re-exports [EDGE_TYPE_PLANNER_LEADS_TO](../wiki/types.ui.editor.edges#edge_type_planner_leads_to-1)

___

### EDGE\_TYPE\_PLANNER\_RELEASES

Re-exports [EDGE_TYPE_PLANNER_RELEASES](../wiki/types.ui.editor.edges#edge_type_planner_releases-1)

___

### EDGE\_TYPE\_PLANNER\_REQUIRES

Re-exports [EDGE_TYPE_PLANNER_REQUIRES](../wiki/types.ui.editor.edges#edge_type_planner_requires-1)

___

### IBaseEdge

Re-exports [IBaseEdge](../wiki/types.ui.editor.edges.IBaseEdge)

___

### IBaseNode

Re-exports [IBaseNode](../wiki/types.ui.editor.nodes.IBaseNode)

___

### IPort

Re-exports [IPort](../wiki/types.ui.editor.nodes.IPort)

___

### NODE\_TYPE\_BOOL\_AND

Re-exports [NODE_TYPE_BOOL_AND](../wiki/types.ui.editor.nodes#node_type_bool_and-1)

___

### NODE\_TYPE\_BOOL\_NOT

Re-exports [NODE_TYPE_BOOL_NOT](../wiki/types.ui.editor.nodes#node_type_bool_not-1)

___

### NODE\_TYPE\_BOOL\_OR

Re-exports [NODE_TYPE_BOOL_OR](../wiki/types.ui.editor.nodes#node_type_bool_or-1)

___

### NODE\_TYPE\_BOOL\_XOR

Re-exports [NODE_TYPE_BOOL_XOR](../wiki/types.ui.editor.nodes#node_type_bool_xor-1)

___

### NODE\_TYPE\_CONSTANT

Re-exports [NODE_TYPE_CONSTANT](../wiki/types.ui.editor.nodes#node_type_constant-1)

___

### NODE\_TYPE\_DATA\_IF

Re-exports [NODE_TYPE_DATA_IF](../wiki/types.ui.editor.nodes#node_type_data_if-1)

___

### NODE\_TYPE\_DATA\_TO\_ON\_CHANGE

Re-exports [NODE_TYPE_DATA_TO_ON_CHANGE](../wiki/types.ui.editor.nodes#node_type_data_to_on_change-1)

___

### NODE\_TYPE\_DATA\_TO\_ON\_TRUE

Re-exports [NODE_TYPE_DATA_TO_ON_TRUE](../wiki/types.ui.editor.nodes#node_type_data_to_on_true-1)

___

### NODE\_TYPE\_DATA\_TO\_TOKEN

Re-exports [NODE_TYPE_DATA_TO_TOKEN](../wiki/types.ui.editor.nodes#node_type_data_to_token-1)

___

### NODE\_TYPE\_EVENT\_TO\_DATA

Re-exports [NODE_TYPE_EVENT_TO_DATA](../wiki/types.ui.editor.nodes#node_type_event_to_data-1)

___

### NODE\_TYPE\_FLOW\_IF

Re-exports [NODE_TYPE_FLOW_IF](../wiki/types.ui.editor.nodes#node_type_flow_if-1)

___

### NODE\_TYPE\_FLOW\_OPERATION

Re-exports [NODE_TYPE_FLOW_OPERATION](../wiki/types.ui.editor.nodes#node_type_flow_operation-1)

___

### NODE\_TYPE\_FLOW\_SYNC

Re-exports [NODE_TYPE_FLOW_SYNC](../wiki/types.ui.editor.nodes#node_type_flow_sync-1)

___

### NODE\_TYPE\_GROUP

Re-exports [NODE_TYPE_GROUP](../wiki/types.ui.editor.nodes#node_type_group-1)

___

### NODE\_TYPE\_MODULE

Re-exports [NODE_TYPE_MODULE](../wiki/types.ui.editor.nodes#node_type_module-1)

___

### NODE\_TYPE\_PLACE

Re-exports [NODE_TYPE_PLACE](../wiki/types.ui.editor.nodes#node_type_place-1)

___

### NODE\_TYPE\_START

Re-exports [NODE_TYPE_START](../wiki/types.ui.editor.nodes#node_type_start-1)

___

### NODE\_TYPE\_TOKEN\_TO\_DATA

Re-exports [NODE_TYPE_TOKEN_TO_DATA](../wiki/types.ui.editor.nodes#node_type_token_to_data-1)

___

### NODE\_TYPE\_TRANSITION

Re-exports [NODE_TYPE_TRANSITION](../wiki/types.ui.editor.nodes#node_type_transition-1)

___

### NODE\_TYPE\_VAR

Re-exports [NODE_TYPE_VAR](../wiki/types.ui.editor.nodes#node_type_var-1)

___

### NODE\_TYPE\_WAIT\_FOR

Re-exports [NODE_TYPE_WAIT_FOR](../wiki/types.ui.editor.nodes#node_type_wait_for-1)

___

### PE

Re-exports [PE](../wiki/types.ui.editor.edges.PE)

___

### PN

Re-exports [PN](../wiki/types.ui.editor.nodes.PN)

___

### PORT\_ACTION\_FIRE

Re-exports [PORT_ACTION_FIRE](../wiki/types.ui.editor.nodes#port_action_fire-1)

___

### PORT\_ACTION\_FIRED

Re-exports [PORT_ACTION_FIRED](../wiki/types.ui.editor.nodes#port_action_fired-1)

___

### PORT\_ACTION\_LOCK

Re-exports [PORT_ACTION_LOCK](../wiki/types.ui.editor.nodes#port_action_lock-1)

___

### PORT\_ACTION\_RELEASE

Re-exports [PORT_ACTION_RELEASE](../wiki/types.ui.editor.nodes#port_action_release-1)

___

### PORT\_AVOID\_TOKEN

Re-exports [PORT_AVOID_TOKEN](../wiki/types.ui.editor.nodes#port_avoid_token-1)

___

### PORT\_CONSUME\_TOKEN

Re-exports [PORT_CONSUME_TOKEN](../wiki/types.ui.editor.nodes#port_consume_token-1)

___

### PORT\_DATA

Re-exports [PORT_DATA](../wiki/types.ui.editor.nodes#port_data-1)

___

### PORT\_EVENT

Re-exports [PORT_EVENT](../wiki/types.ui.editor.nodes#port_event-1)

___

### PORT\_FLOW\_OP\_DONE

Re-exports [PORT_FLOW_OP_DONE](../wiki/types.ui.editor.nodes#port_flow_op_done-1)

___

### PORT\_FLOW\_OP\_ERROR

Re-exports [PORT_FLOW_OP_ERROR](../wiki/types.ui.editor.nodes#port_flow_op_error-1)

___

### PORT\_FLOW\_OP\_EXECUTE

Re-exports [PORT_FLOW_OP_EXECUTE](../wiki/types.ui.editor.nodes#port_flow_op_execute-1)

___

### PORT\_FUNCTION

Re-exports [PORT_FUNCTION](../wiki/types.ui.editor.nodes#port_function-1)

___

### PORT\_PLACE

Re-exports [PORT_PLACE](../wiki/types.ui.editor.nodes#port_place-1)

___

### PORT\_PRODUCE\_TOKEN

Re-exports [PORT_PRODUCE_TOKEN](../wiki/types.ui.editor.nodes#port_produce_token-1)

___

### PORT\_REQUIRE\_TOKEN

Re-exports [PORT_REQUIRE_TOKEN](../wiki/types.ui.editor.nodes#port_require_token-1)

___

### PORT\_SERVICE\_DONE

Re-exports [PORT_SERVICE_DONE](../wiki/types.ui.editor.nodes#port_service_done-1)

___

### PORT\_SERVICE\_ERROR

Re-exports [PORT_SERVICE_ERROR](../wiki/types.ui.editor.nodes#port_service_error-1)

___

### PORT\_SERVICE\_RESULT

Re-exports [PORT_SERVICE_RESULT](../wiki/types.ui.editor.nodes#port_service_result-1)

___

### TRenderConfigureServicePage

Re-exports [TRenderConfigureServicePage](../wiki/types.ui#trenderconfigureservicepage)

___

### VALID\_ACTION\_PORTS

Re-exports [VALID_ACTION_PORTS](../wiki/types.ui.editor.nodes#valid_action_ports-1)

___

### VALID\_BASE\_PORTS

Re-exports [VALID_BASE_PORTS](../wiki/types.ui.editor.nodes#valid_base_ports-1)

___

### VALID\_EDGES

Re-exports [VALID_EDGES](../wiki/types.ui.editor.edges#valid_edges-1)

___

### VALID\_FLOW\_PORTS

Re-exports [VALID_FLOW_PORTS](../wiki/types.ui.editor.nodes#valid_flow_ports-1)

___

### VALID\_NODES

Re-exports [VALID_NODES](../wiki/types.ui.editor.nodes#valid_nodes-1)

___

### VALID\_PETRINET\_PORTS

Re-exports [VALID_PETRINET_PORTS](../wiki/types.ui.editor.nodes#valid_petrinet_ports-1)

___

### VALID\_PORTS

Re-exports [VALID_PORTS](../wiki/types.ui.editor.nodes#valid_ports-1)

___

### VALID\_SERVICE\_PORTS

Re-exports [VALID_SERVICE_PORTS](../wiki/types.ui.editor.nodes#valid_service_ports-1)

## Type Aliases

### TGetPorts

Ƭ **TGetPorts**<`T`, `Extension`\>: (`options?`: [`IRenderData`](../wiki/types.ui.IRenderData) & { `input`: `T`  } & `Extension`) => `Promise`<[`TServiceGetPortsReturn`](../wiki/types.ui.editor#tservicegetportsreturn)\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`PN`](../wiki/types.ui.editor.nodes.PN) |
| `Extension` | {} |

#### Type declaration

▸ (`options?`): `Promise`<[`TServiceGetPortsReturn`](../wiki/types.ui.editor#tservicegetportsreturn)\>

Function, used to define the Ports of a service.

##### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`IRenderData`](../wiki/types.ui.IRenderData) & { `input`: `T`  } & `Extension` |

##### Returns

`Promise`<[`TServiceGetPortsReturn`](../wiki/types.ui.editor#tservicegetportsreturn)\>

#### Defined in

[lib/types/ui/editor/IServiceEditPage.ts:29](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/IServiceEditPage.ts#L29)

___

### TServiceGetPortsReturn

Ƭ **TServiceGetPortsReturn**: `Object`

Type to define the Ports of a UI:

#### Type declaration

| Name | Type |
| :------ | :------ |
| `inputs` | { `id`: `string` ; `label`: `string` ; `type?`: [`PORT_DATA`](../wiki/types.ui.editor.nodes#port_data-1) \| [`PORT_FUNCTION`](../wiki/types.ui.editor.nodes#port_function-1)  }[] |
| `outputs` | { `id`: `string` ; `label`: `string` ; `type?`: [`PORT_DATA`](../wiki/types.ui.editor.nodes#port_data-1) \| [`PORT_FUNCTION`](../wiki/types.ui.editor.nodes#port_function-1)  }[] |

#### Defined in

[lib/types/ui/editor/IServiceEditPage.ts:13](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/IServiceEditPage.ts#L13)
