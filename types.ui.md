# Namespace: ui

[types](../wiki/types).ui

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

## Table of contents

### References

- [EDGE\_TYPE\_INFO\_CONSUME\_DATA](../wiki/types.ui#edge_type_info_consume_data)
- [EDGE\_TYPE\_INFO\_CONSUME\_EVENT](../wiki/types.ui#edge_type_info_consume_event)
- [EDGE\_TYPE\_INFO\_CONSUME\_PATH](../wiki/types.ui#edge_type_info_consume_path)
- [EDGE\_TYPE\_INFO\_IS\_SUB\_INFO](../wiki/types.ui#edge_type_info_is_sub_info)
- [EDGE\_TYPE\_LOGIC\_AVOIDS](../wiki/types.ui#edge_type_logic_avoids)
- [EDGE\_TYPE\_LOGIC\_CONSUME\_TOKEN](../wiki/types.ui#edge_type_logic_consume_token)
- [EDGE\_TYPE\_LOGIC\_PRODUCE\_TOKEN](../wiki/types.ui#edge_type_logic_produce_token)
- [EDGE\_TYPE\_LOGIC\_RELEASES](../wiki/types.ui#edge_type_logic_releases)
- [EDGE\_TYPE\_LOGIC\_REMOVE\_RELEASES](../wiki/types.ui#edge_type_logic_remove_releases)
- [EDGE\_TYPE\_LOGIC\_REQUIRES](../wiki/types.ui#edge_type_logic_requires)
- [EDGE\_TYPE\_LOGIC\_TRIGGERS](../wiki/types.ui#edge_type_logic_triggers)
- [EDGE\_TYPE\_PLANNER\_AVOIDS](../wiki/types.ui#edge_type_planner_avoids)
- [EDGE\_TYPE\_PLANNER\_LEADS\_TO](../wiki/types.ui#edge_type_planner_leads_to)
- [EDGE\_TYPE\_PLANNER\_RELEASES](../wiki/types.ui#edge_type_planner_releases)
- [EDGE\_TYPE\_PLANNER\_REQUIRES](../wiki/types.ui#edge_type_planner_requires)
- [IAdaptDataCallback](../wiki/types.ui#iadaptdatacallback)
- [IAdditionalSelectionContextMenuEntry](../wiki/types.ui#iadditionalselectioncontextmenuentry)
- [IBaseEdge](../wiki/types.ui#ibaseedge)
- [IBaseElement](../wiki/types.ui#ibaseelement)
- [IBaseNode](../wiki/types.ui#ibasenode)
- [IBasicLayoutComponent](../wiki/types.ui#ibasiclayoutcomponent)
- [IBreak](../wiki/types.ui#ibreak)
- [IButton](../wiki/types.ui#ibutton)
- [ICallback](../wiki/types.ui#icallback)
- [ICheckbox](../wiki/types.ui#icheckbox)
- [IColor](../wiki/types.ui#icolor)
- [ICustomDropDown](../wiki/types.ui#icustomdropdown)
- [ICustomHTML](../wiki/types.ui#icustomhtml)
- [ICustomRender](../wiki/types.ui#icustomrender)
- [IHotKeyAction](../wiki/types.ui#ihotkeyaction)
- [ILayout](../wiki/types.ui#ilayout)
- [ILayoutOptions](../wiki/types.ui#ilayoutoptions)
- [IMenu](../wiki/types.ui#imenu)
- [IMenuCheckbox](../wiki/types.ui#imenucheckbox)
- [IMenubar](../wiki/types.ui#imenubar)
- [IMinProvidedDataSet](../wiki/types.ui#iminprovideddataset)
- [IPanel](../wiki/types.ui#ipanel)
- [IPanelControl](../wiki/types.ui#ipanelcontrol)
- [IPanelInstance](../wiki/types.ui#ipanelinstance)
- [IPanelOptions](../wiki/types.ui#ipaneloptions)
- [IPanels](../wiki/types.ui#ipanels)
- [IPort](../wiki/types.ui#iport)
- [IPossiblePanels](../wiki/types.ui#ipossiblepanels)
- [IRadioButton](../wiki/types.ui#iradiobutton)
- [IRadioMenuItemDescription](../wiki/types.ui#iradiomenuitemdescription)
- [IRenderHTML](../wiki/types.ui#irenderhtml)
- [IRenderMarkdown](../wiki/types.ui#irendermarkdown)
- [IRenderW2UIElement](../wiki/types.ui#irenderw2uielement)
- [ISelectionConfig](../wiki/types.ui#iselectionconfig)
- [ISelectionContextMenuEntry](../wiki/types.ui#iselectioncontextmenuentry)
- [ISelectionElement](../wiki/types.ui#iselectionelement)
- [ISelectionGroup](../wiki/types.ui#iselectiongroup)
- [ISelectionTemplate](../wiki/types.ui#iselectiontemplate)
- [IServiceEditPage](../wiki/types.ui#iserviceeditpage)
- [ISpacer](../wiki/types.ui#ispacer)
- [ITab](../wiki/types.ui#itab)
- [ITabProps](../wiki/types.ui#itabprops)
- [ITextColor](../wiki/types.ui#itextcolor)
- [IToolbar](../wiki/types.ui#itoolbar)
- [IToolbarConfig](../wiki/types.ui#itoolbarconfig)
- [IToolbarElements](../wiki/types.ui#itoolbarelements)
- [IW2UISelection](../wiki/types.ui#iw2uiselection)
- [NODE\_TYPE\_BOOL\_AND](../wiki/types.ui#node_type_bool_and)
- [NODE\_TYPE\_BOOL\_NOT](../wiki/types.ui#node_type_bool_not)
- [NODE\_TYPE\_BOOL\_OR](../wiki/types.ui#node_type_bool_or)
- [NODE\_TYPE\_BOOL\_XOR](../wiki/types.ui#node_type_bool_xor)
- [NODE\_TYPE\_CONSTANT](../wiki/types.ui#node_type_constant)
- [NODE\_TYPE\_DATA\_IF](../wiki/types.ui#node_type_data_if)
- [NODE\_TYPE\_DATA\_TO\_ON\_CHANGE](../wiki/types.ui#node_type_data_to_on_change)
- [NODE\_TYPE\_DATA\_TO\_ON\_TRUE](../wiki/types.ui#node_type_data_to_on_true)
- [NODE\_TYPE\_DATA\_TO\_TOKEN](../wiki/types.ui#node_type_data_to_token)
- [NODE\_TYPE\_EVENT\_TO\_DATA](../wiki/types.ui#node_type_event_to_data)
- [NODE\_TYPE\_FLOW\_IF](../wiki/types.ui#node_type_flow_if)
- [NODE\_TYPE\_FLOW\_OPERATION](../wiki/types.ui#node_type_flow_operation)
- [NODE\_TYPE\_FLOW\_SYNC](../wiki/types.ui#node_type_flow_sync)
- [NODE\_TYPE\_GROUP](../wiki/types.ui#node_type_group)
- [NODE\_TYPE\_MODULE](../wiki/types.ui#node_type_module)
- [NODE\_TYPE\_PLACE](../wiki/types.ui#node_type_place)
- [NODE\_TYPE\_START](../wiki/types.ui#node_type_start)
- [NODE\_TYPE\_TOKEN\_TO\_DATA](../wiki/types.ui#node_type_token_to_data)
- [NODE\_TYPE\_TRANSITION](../wiki/types.ui#node_type_transition)
- [NODE\_TYPE\_VAR](../wiki/types.ui#node_type_var)
- [NODE\_TYPE\_WAIT\_FOR](../wiki/types.ui#node_type_wait_for)
- [PE](../wiki/types.ui#pe)
- [PN](../wiki/types.ui#pn)
- [PORT\_ACTION\_FIRE](../wiki/types.ui#port_action_fire)
- [PORT\_ACTION\_FIRED](../wiki/types.ui#port_action_fired)
- [PORT\_ACTION\_LOCK](../wiki/types.ui#port_action_lock)
- [PORT\_ACTION\_RELEASE](../wiki/types.ui#port_action_release)
- [PORT\_AVOID\_TOKEN](../wiki/types.ui#port_avoid_token)
- [PORT\_CONSUME\_TOKEN](../wiki/types.ui#port_consume_token)
- [PORT\_DATA](../wiki/types.ui#port_data)
- [PORT\_EVENT](../wiki/types.ui#port_event)
- [PORT\_FLOW\_OP\_DONE](../wiki/types.ui#port_flow_op_done)
- [PORT\_FLOW\_OP\_ERROR](../wiki/types.ui#port_flow_op_error)
- [PORT\_FLOW\_OP\_EXECUTE](../wiki/types.ui#port_flow_op_execute)
- [PORT\_FUNCTION](../wiki/types.ui#port_function)
- [PORT\_PLACE](../wiki/types.ui#port_place)
- [PORT\_PRODUCE\_TOKEN](../wiki/types.ui#port_produce_token)
- [PORT\_REQUIRE\_TOKEN](../wiki/types.ui#port_require_token)
- [PORT\_SERVICE\_DONE](../wiki/types.ui#port_service_done)
- [PORT\_SERVICE\_ERROR](../wiki/types.ui#port_service_error)
- [PORT\_SERVICE\_RESULT](../wiki/types.ui#port_service_result)
- [TGetPorts](../wiki/types.ui#tgetports)
- [TRenderAngularComponentAtElement](../wiki/types.ui#trenderangularcomponentatelement)
- [TRenderFunction](../wiki/types.ui#trenderfunction)
- [TRenderFunctionResult](../wiki/types.ui#trenderfunctionresult)
- [TRendering](../wiki/types.ui#trendering)
- [TServiceGetPortsReturn](../wiki/types.ui#tservicegetportsreturn)
- [VALID\_ACTION\_PORTS](../wiki/types.ui#valid_action_ports)
- [VALID\_BASE\_PORTS](../wiki/types.ui#valid_base_ports)
- [VALID\_EDGES](../wiki/types.ui#valid_edges)
- [VALID\_FLOW\_PORTS](../wiki/types.ui#valid_flow_ports)
- [VALID\_NODES](../wiki/types.ui#valid_nodes)
- [VALID\_PETRINET\_PORTS](../wiki/types.ui#valid_petrinet_ports)
- [VALID\_PORTS](../wiki/types.ui#valid_ports)
- [VALID\_SERVICE\_PORTS](../wiki/types.ui#valid_service_ports)
- [ValidPanels](../wiki/types.ui#validpanels)
- [callbacks](../wiki/types.ui#callbacks)
- [edges](../wiki/types.ui#edges)
- [nodes](../wiki/types.ui#nodes)

### Namespaces

- [editor](../wiki/types.ui.editor)
- [layout](../wiki/types.ui.layout)

### Interfaces

- [IDynamicUiRenderData](../wiki/types.ui.IDynamicUiRenderData)
- [IRenderData](../wiki/types.ui.IRenderData)
- [IUiDefinition](../wiki/types.ui.IUiDefinition)
- [TInstanceManagerPageResult](../wiki/types.ui.TInstanceManagerPageResult)

### Type Aliases

- [IUiTheme](../wiki/types.ui#iuitheme)
- [TInstanceManagerPage](../wiki/types.ui#tinstancemanagerpage)
- [TLibraries](../wiki/types.ui#tlibraries)
- [TRenderConfigureServicePage](../wiki/types.ui#trenderconfigureservicepage)
- [TRenderInstancePage](../wiki/types.ui#trenderinstancepage)
- [TSession](../wiki/types.ui#tsession)
- [TSettingsObject](../wiki/types.ui#tsettingsobject)
- [TSimpleSchema](../wiki/types.ui#tsimpleschema)
- [TcreateLayoutOptions](../wiki/types.ui#tcreatelayoutoptions)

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

### IAdaptDataCallback

Re-exports [IAdaptDataCallback](../wiki/types.ui.layout#iadaptdatacallback)

___

### IAdditionalSelectionContextMenuEntry

Re-exports [IAdditionalSelectionContextMenuEntry](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry)

___

### IBaseEdge

Re-exports [IBaseEdge](../wiki/types.ui.editor.edges.IBaseEdge)

___

### IBaseElement

Re-exports [IBaseElement](../wiki/types.ui.layout.IBaseElement)

___

### IBaseNode

Re-exports [IBaseNode](../wiki/types.ui.editor.nodes.IBaseNode)

___

### IBasicLayoutComponent

Re-exports [IBasicLayoutComponent](../wiki/types.ui.layout.IBasicLayoutComponent)

___

### IBreak

Re-exports [IBreak](../wiki/types.ui.layout.IBreak)

___

### IButton

Re-exports [IButton](../wiki/types.ui.layout.IButton)

___

### ICallback

Re-exports [ICallback](../wiki/types.ui.layout#icallback)

___

### ICheckbox

Re-exports [ICheckbox](../wiki/types.ui.layout.ICheckbox)

___

### IColor

Re-exports [IColor](../wiki/types.ui.layout.IColor)

___

### ICustomDropDown

Re-exports [ICustomDropDown](../wiki/types.ui.layout.ICustomDropDown)

___

### ICustomHTML

Re-exports [ICustomHTML](../wiki/types.ui.layout.ICustomHTML)

___

### ICustomRender

Re-exports [ICustomRender](../wiki/types.ui.layout.ICustomRender)

___

### IHotKeyAction

Re-exports [IHotKeyAction](../wiki/types.ui.layout.IHotKeyAction)

___

### ILayout

Re-exports [ILayout](../wiki/types.ui.layout.ILayout)

___

### ILayoutOptions

Re-exports [ILayoutOptions](../wiki/types.ui.layout.ILayoutOptions)

___

### IMenu

Re-exports [IMenu](../wiki/types.ui.layout.IMenu)

___

### IMenuCheckbox

Re-exports [IMenuCheckbox](../wiki/types.ui.layout.IMenuCheckbox)

___

### IMenubar

Re-exports [IMenubar](../wiki/types.ui.layout.IMenubar)

___

### IMinProvidedDataSet

Re-exports [IMinProvidedDataSet](../wiki/types.ui.layout.IMinProvidedDataSet)

___

### IPanel

Re-exports [IPanel](../wiki/types.ui.layout.IPanel)

___

### IPanelControl

Re-exports [IPanelControl](../wiki/types.ui.layout.IPanelControl)

___

### IPanelInstance

Re-exports [IPanelInstance](../wiki/types.ui.layout.IPanelInstance)

___

### IPanelOptions

Re-exports [IPanelOptions](../wiki/types.ui.layout.IPanelOptions)

___

### IPanels

Re-exports [IPanels](../wiki/types.ui.layout#ipanels)

___

### IPort

Re-exports [IPort](../wiki/types.ui.editor.nodes.IPort)

___

### IPossiblePanels

Re-exports [IPossiblePanels](../wiki/types.ui.layout#ipossiblepanels)

___

### IRadioButton

Re-exports [IRadioButton](../wiki/types.ui.layout.IRadioButton)

___

### IRadioMenuItemDescription

Re-exports [IRadioMenuItemDescription](../wiki/types.ui.layout.IRadioMenuItemDescription)

___

### IRenderHTML

Re-exports [IRenderHTML](../wiki/types.ui.layout.IRenderHTML)

___

### IRenderMarkdown

Re-exports [IRenderMarkdown](../wiki/types.ui.layout.IRenderMarkdown)

___

### IRenderW2UIElement

Re-exports [IRenderW2UIElement](../wiki/types.ui.layout.IRenderW2UIElement)

___

### ISelectionConfig

Re-exports [ISelectionConfig](../wiki/types.ui.layout.ISelectionConfig)

___

### ISelectionContextMenuEntry

Re-exports [ISelectionContextMenuEntry](../wiki/types.ui.layout.ISelectionContextMenuEntry)

___

### ISelectionElement

Re-exports [ISelectionElement](../wiki/types.ui.layout.ISelectionElement)

___

### ISelectionGroup

Re-exports [ISelectionGroup](../wiki/types.ui.layout.ISelectionGroup)

___

### ISelectionTemplate

Re-exports [ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate)

___

### IServiceEditPage

Re-exports [IServiceEditPage](../wiki/types.ui.editor.IServiceEditPage)

___

### ISpacer

Re-exports [ISpacer](../wiki/types.ui.layout.ISpacer)

___

### ITab

Re-exports [ITab](../wiki/types.ui.layout.ITab)

___

### ITabProps

Re-exports [ITabProps](../wiki/types.ui.layout.ITabProps)

___

### ITextColor

Re-exports [ITextColor](../wiki/types.ui.layout.ITextColor)

___

### IToolbar

Re-exports [IToolbar](../wiki/types.ui.layout.IToolbar)

___

### IToolbarConfig

Re-exports [IToolbarConfig](../wiki/types.ui.layout.IToolbarConfig)

___

### IToolbarElements

Re-exports [IToolbarElements](../wiki/types.ui.layout#itoolbarelements)

___

### IW2UISelection

Re-exports [IW2UISelection](../wiki/types.ui.layout.IW2UISelection)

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

### TGetPorts

Re-exports [TGetPorts](../wiki/types.ui.editor#tgetports)

___

### TRenderAngularComponentAtElement

Re-exports [TRenderAngularComponentAtElement](../wiki/types.ui.layout#trenderangularcomponentatelement)

___

### TRenderFunction

Re-exports [TRenderFunction](../wiki/types.ui.layout#trenderfunction)

___

### TRenderFunctionResult

Re-exports [TRenderFunctionResult](../wiki/types.ui.layout#trenderfunctionresult)

___

### TRendering

Re-exports [TRendering](../wiki/types.ui.layout#trendering)

___

### TServiceGetPortsReturn

Re-exports [TServiceGetPortsReturn](../wiki/types.ui.editor#tservicegetportsreturn)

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

___

### ValidPanels

Re-exports [ValidPanels](../wiki/types.ui.layout#validpanels-1)

___

### callbacks

Re-exports [callbacks](../wiki/types.ui.editor.callbacks)

___

### edges

Re-exports [edges](../wiki/types.ui.editor.edges)

___

### nodes

Re-exports [nodes](../wiki/types.ui.editor.nodes)

## Type Aliases

### IUiTheme

Ƭ **IUiTheme**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `colors` | { `danger`: `string` ; `dark`: `string` ; `info`: `string` ; `light`: `string` ; `primary`: `string` ; `secondary`: `string` ; `success`: `string` ; `warning`: `string`  } |
| `colors.danger` | `string` |
| `colors.dark` | `string` |
| `colors.info` | `string` |
| `colors.light` | `string` |
| `colors.primary` | `string` |
| `colors.secondary` | `string` |
| `colors.success` | `string` |
| `colors.warning` | `string` |
| `font` | { `color`: `string` ; `computedFont`: `string` ; `size`: `number` ; `type`: `string`  } |
| `font.color` | `string` |
| `font.computedFont` | `string` |
| `font.size` | `number` |
| `font.type` | `string` |

#### Defined in

[lib/types/ui/helpers.interface.ts:208](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L208)

___

### TInstanceManagerPage

Ƭ **TInstanceManagerPage**<`T`, `Extension`\>: (`div`: `HTMLDivElement`, `options`: [`IDynamicUiRenderData`](../wiki/types.ui.IDynamicUiRenderData) & { `createInstance`: (`description`: `Partial`<[`IInstanceCreationMsg`](../wiki/types.nope.IInstanceCreationMsg)\>, `options?`: { `assignmentValid?`: [`TValidAsssignmentChecker`](../wiki/types.nope#tvalidasssignmentchecker) ; `selector?`: [`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction)  }) => `Promise`<`T` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)\> ; `ctorName`: `string` ; `instances`: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[]  } & `Extension`) => `Promise`<[`TInstanceManagerPageResult`](../wiki/types.ui.TInstanceManagerPageResult)\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`INopeModule`](../wiki/modules.INopeModule) = [`INopeModule`](../wiki/modules.INopeModule) |
| `Extension` | {} |

#### Type declaration

▸ (`div`, `options`): `Promise`<[`TInstanceManagerPageResult`](../wiki/types.ui.TInstanceManagerPageResult)\>

UI to define an instance.

##### Parameters

| Name | Type |
| :------ | :------ |
| `div` | `HTMLDivElement` |
| `options` | [`IDynamicUiRenderData`](../wiki/types.ui.IDynamicUiRenderData) & { `createInstance`: (`description`: `Partial`<[`IInstanceCreationMsg`](../wiki/types.nope.IInstanceCreationMsg)\>, `options?`: { `assignmentValid?`: [`TValidAsssignmentChecker`](../wiki/types.nope#tvalidasssignmentchecker) ; `selector?`: [`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction)  }) => `Promise`<`T` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)\> ; `ctorName`: `string` ; `instances`: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[]  } & `Extension` |

##### Returns

`Promise`<[`TInstanceManagerPageResult`](../wiki/types.ui.TInstanceManagerPageResult)\>

#### Defined in

[lib/types/ui/render.callbacks.ts:32](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/render.callbacks.ts#L32)

___

### TLibraries

Ƭ **TLibraries**: `Object`

Type containing the external libraries.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `ace` | typeof `ace` | Ace is an embeddable code editor written in JavaScript. It matches the features and performance of native editors such as Sublime, Vim and TextMate. It can be easily embedded in any web page and JavaScript application. Ace is maintained as the primary editor for Cloud9 IDE and is the successor of the Mozilla Skywriter (Bespin) project. For more details checkout: https://ace.c9.io/#nav=about |
| `gojs` | typeof `go` | GoJS is a JavaScript library that lets you easily create interactive diagrams in modern web browsers. GoJS supports graphical templates and data-binding of graphical object properties to model data. You only need to save and restore the model, consisting of simple JavaScript objects holding whatever properties your app needs. Many predefined tools and commands implement the standard behaviors that most diagrams need. Customization of appearance and behavior is mostly a matter of setting properties. For more details checkout: https://gojs.net/latest/ |
| `jQuery` | `any` | jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers. With a combination of versatility and extensibility, jQuery has changed the way that millions of people write JavaScript. Contains jQuery. See: https://jquery.com/ |
| `jsoneditor` | `any` | Contains a library for a dynamic JSON-Editor. This contains a tree-view, with edit options. For more details checkout: https://github.com/josdejong/jsoneditor |
| `nope` | `any` | The Nope Library. It contains only the Browser build. |
| `plotly` | typeof `plotly` | Built on top of d3.js and stack.gl, Plotly.js is a high-level, declarative charting library. plotly.js ships with over 40 chart types, including 3D charts, statistical graphs, and SVG maps. plotly.js is free and open source and you can view the source, report issues or contribute on GitHub. For Tutorials and more checkout: https://plotly.com/javascript/ |
| `w2ui` | `any` | - |
| `w2uiHelpers` | { `nopeW2ui`: `any` ; `w2alert`: (...`args`: `any`) => `any` ; `w2confirm`: (...`args`: `any`) => `any` ; `w2grid`: (...`args`: `any`) => `any` ; `w2popup`: (...`args`: `any`) => `any` ; `w2prompt`: (...`args`: `any`) => `any` ; `w2utils`: `any`  } | Out of the box w2ui is an all-in-one solution. It contains common UI widgets: Grid, Forms, Toolbars, Layout, Sidebar, Tabs, Popup and various field controls. You do not need to put together a collection of mismatched plugins to accomplish your goals. Contains the original w2ui Library. https://w2ui.com/web/ |
| `w2uiHelpers.nopeW2ui` | `any` | The Custom W2UI-Helper provided by the nope-ui package. |
| `w2uiHelpers.w2alert` | (...`args`: `any`) => `any` | - |
| `w2uiHelpers.w2confirm` | (...`args`: `any`) => `any` | - |
| `w2uiHelpers.w2grid` | (...`args`: `any`) => `any` | - |
| `w2uiHelpers.w2popup` | (...`args`: `any`) => `any` | - |
| `w2uiHelpers.w2prompt` | (...`args`: `any`) => `any` | - |
| `w2uiHelpers.w2utils` | `any` | - |

#### Defined in

[lib/types/ui/helpers.interface.ts:55](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L55)

___

### TRenderConfigureServicePage

Ƭ **TRenderConfigureServicePage**<`T`, `Extension`\>: (`div`: `HTMLDivElement`, `options`: [`IRenderData`](../wiki/types.ui.IRenderData) & { `input`: `T`  } & `Extension`) => `Promise`<[`IServiceEditPage`](../wiki/types.ui.editor.IServiceEditPage)\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`PN`](../wiki/types.ui.editor.nodes.PN) |
| `Extension` | {} |

#### Type declaration

▸ (`div`, `options`): `Promise`<[`IServiceEditPage`](../wiki/types.ui.editor.IServiceEditPage)\>

Helper to configurate a service

##### Parameters

| Name | Type |
| :------ | :------ |
| `div` | `HTMLDivElement` |
| `options` | [`IRenderData`](../wiki/types.ui.IRenderData) & { `input`: `T`  } & `Extension` |

##### Returns

`Promise`<[`IServiceEditPage`](../wiki/types.ui.editor.IServiceEditPage)\>

#### Defined in

[lib/types/ui/editor/render.callbacks.ts:11](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/render.callbacks.ts#L11)

___

### TRenderInstancePage

Ƭ **TRenderInstancePage**<`T`, `Extension`\>: (`div`: `HTMLDivElement`, `options`: [`IDynamicUiRenderData`](../wiki/types.ui.IDynamicUiRenderData) & { `input`: `T` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)  } & `Extension`) => `Promise`<[`TRenderFunctionResult`](../wiki/types.ui.layout#trenderfunctionresult)\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`INopeModule`](../wiki/modules.INopeModule) = [`INopeModule`](../wiki/modules.INopeModule) |
| `Extension` | {} |

#### Type declaration

▸ (`div`, `options`): `Promise`<[`TRenderFunctionResult`](../wiki/types.ui.layout#trenderfunctionresult)\>

Helper used, to render the instance details

##### Parameters

| Name | Type |
| :------ | :------ |
| `div` | `HTMLDivElement` |
| `options` | [`IDynamicUiRenderData`](../wiki/types.ui.IDynamicUiRenderData) & { `input`: `T` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)  } & `Extension` |

##### Returns

`Promise`<[`TRenderFunctionResult`](../wiki/types.ui.layout#trenderfunctionresult)\>

#### Defined in

[lib/types/ui/render.callbacks.ts:18](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/render.callbacks.ts#L18)

___

### TSession

Ƭ **TSession**: `Object`

Descripting a session, which the ui has established.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `connection` | ``"mqtt"`` \| ``"io-client"`` |
| `dataServer` | `string` |
| `forwardData` | `boolean` |
| `name` | `string` |
| `port` | `number` |
| `required` | `boolean` |
| `uri` | `string` |

#### Defined in

[lib/types/ui/helpers.interface.ts:29](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L29)

___

### TSettingsObject

Ƭ **TSettingsObject**: `Object`

#### Index signature

▪ [index: `string`]: `string` \| `number` \| `boolean`

#### Defined in

[lib/types/ui/helpers.interface.ts:26](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L26)

___

### TSimpleSchema

Ƭ **TSimpleSchema**: `Object`

A Schema to receive an object from the url (use the query pattern)

#### Index signature

▪ [index: `string`]: ``"number"`` \| ``"integer"`` \| ``"string"`` \| ``"boolean"`` \| { `parse`: (`data`: `string`) => `any` ; `validate`: (`data`: `string`) => `boolean`  }

#### Defined in

[lib/types/ui/helpers.interface.ts:40](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L40)

___

### TcreateLayoutOptions

Ƭ **TcreateLayoutOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `colors?` | `any` | To define. |
| `divId` | `string` | ID of the div. given via `<div id="blabla" #blabla></div>` |
| `height?` | `string` \| `number` | The height, that should be set e.g. `100%` or `100px` |
| `id` | `string` | Id of the Layout |
| `onResizeCallback?` | (`event`: `any`, `panels?`: [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels)) => `void` | Function which is called during resizing. Receives the `event` and the `panels` (containg all panels of the layout) |
| `width?` | `string` \| `number` | The width, that should be set e.g. `100%` or `100px` |

#### Defined in

[lib/types/ui/helpers.interface.ts:128](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L128)
