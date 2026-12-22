--- 
title: ovh_pabx_dialplan_extension_rules
hide_title: false
hide_table_of_contents: false
keywords:
  - ovh_pabx_dialplan_extension_rules
  - telephony
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ovh_pabx_dialplan_extension_rules resource in the ovh telephony service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ovh_pabx_dialplan_extension_rules</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ovh_pabx_dialplan_extension_rules" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.telephony.ovh_pabx_dialplan_extension_rules" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

successful operation

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="rule_id" /></td>
    <td><code>integer</code></td>
    <td> (wire: ruleId)</td>
</tr>
<tr>
    <td><CopyableCode code="action" /></td>
    <td><code>string</code></td>
    <td>The action made by the rule (bridge, endless_playback, hangup, hunting, ivr, playback, readDtmf, setCallerName, sleep, tts, voicemail)</td>
</tr>
<tr>
    <td><CopyableCode code="action_param" /></td>
    <td><code>string</code></td>
    <td>The parameter of the chosen action (wire: actionParam)</td>
</tr>
<tr>
    <td><CopyableCode code="negative_action" /></td>
    <td><code>boolean</code></td>
    <td>If true, the rule will be executed only when the result of the conditions is false (wire: negativeAction)</td>
</tr>
<tr>
    <td><CopyableCode code="position" /></td>
    <td><code>integer</code></td>
    <td>The position of the rule in the extension (the rules are executed following this order)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Dialplan rule

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="rule_id" /></td>
    <td><code>integer</code></td>
    <td> (wire: ruleId)</td>
</tr>
<tr>
    <td><CopyableCode code="action" /></td>
    <td><code>string</code></td>
    <td>The action made by the rule (bridge, endless_playback, hangup, hunting, ivr, playback, readDtmf, setCallerName, sleep, tts, voicemail)</td>
</tr>
<tr>
    <td><CopyableCode code="action_param" /></td>
    <td><code>string</code></td>
    <td>The parameter of the chosen action (wire: actionParam)</td>
</tr>
<tr>
    <td><CopyableCode code="negative_action" /></td>
    <td><code>boolean</code></td>
    <td>If true, the rule will be executed only when the result of the conditions is false (wire: negativeAction)</td>
</tr>
<tr>
    <td><CopyableCode code="position" /></td>
    <td><code>integer</code></td>
    <td>The position of the rule in the extension (the rules are executed following this order)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-dialplan_id"><code>dialplan_id</code></a>, <a href="#parameter-extension_id"><code>extension_id</code></a>, <a href="#parameter-rule_id"><code>rule_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get an extension rule. Returns the rule: action (such as playback, bridge, voicemail or TTS), parameter, position and whether it runs when the conditions are false.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-dialplan_id"><code>dialplan_id</code></a>, <a href="#parameter-extension_id"><code>extension_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td><a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List extension rules. Returns the identifiers of the rules of the extension. A rule is an action, such as play a sound or forward the call.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-dialplan_id"><code>dialplan_id</code></a>, <a href="#parameter-extension_id"><code>extension_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a>, <a href="#parameter-action"><code>action</code></a>, <a href="#parameter-negative_action"><code>negative_action</code></a>, <a href="#parameter-position"><code>position</code></a></td>
    <td></td>
    <td>Create an extension rule. Creates a rule in the extension: an action such as playback, bridge, IVR, voicemail or TTS, its parameter and its position.</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-dialplan_id"><code>dialplan_id</code></a>, <a href="#parameter-extension_id"><code>extension_id</code></a>, <a href="#parameter-rule_id"><code>rule_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Update an extension rule. Updates the action of the rule, its parameter, its position in the extension and whether it runs when the conditions are false.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-billing_account"><code>billing_account</code></a>, <a href="#parameter-dialplan_id"><code>dialplan_id</code></a>, <a href="#parameter-extension_id"><code>extension_id</code></a>, <a href="#parameter-rule_id"><code>rule_id</code></a>, <a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Delete an extension rule. Deletes the rule from the extension of the dialplan. Its action no longer runs when the extension is executed.</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-api_host">
    <td><CopyableCode code="api_host" /></td>
    <td><code>string</code></td>
    <td>The OVHcloud API host. Selected by OVH_ENDPOINT (ovh-eu, ovh-ca or ovh-us; default ovh-eu). (default: api.eu.ovhcloud.com, x-stackQL-envVarSelector: &#123;"envVar":"OVH_ENDPOINT","default":"ovh-eu","values":&#123;"ovh-eu":"api.eu.ovhcloud.com","ovh-ca":"api.ca.ovhcloud.com","ovh-us":"api.us.ovhcloud.com"&#125;&#125;)</td>
</tr>
<tr id="parameter-billing_account">
    <td><CopyableCode code="billing_account" /></td>
    <td><code>string</code></td>
    <td>The name of your billingAccount (wire: billingAccount)</td>
</tr>
<tr id="parameter-dialplan_id">
    <td><CopyableCode code="dialplan_id" /></td>
    <td><code>integer</code></td>
    <td> (wire: dialplanId)</td>
</tr>
<tr id="parameter-extension_id">
    <td><CopyableCode code="extension_id" /></td>
    <td><code>integer</code></td>
    <td> (wire: extensionId)</td>
</tr>
<tr id="parameter-rule_id">
    <td><CopyableCode code="rule_id" /></td>
    <td><code>integer</code></td>
    <td> (wire: ruleId)</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td> (wire: serviceName)</td>
</tr>
<tr id="parameter-x_pagination_mode">
    <td><CopyableCode code="x_pagination_mode" /></td>
    <td><code>string</code></td>
    <td>Sent as CachedObjectList-Pages by default so the list returns the full objects rather than their identifiers. (wire: X-Pagination-Mode)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

Get an extension rule. Returns the rule: action (such as playback, bridge, voicemail or TTS), parameter, position and whether it runs when the conditions are false.

```sql
SELECT
rule_id,
action,
action_param,
negative_action,
position
FROM ovh.telephony.ovh_pabx_dialplan_extension_rules
WHERE billing_account = '{{ billing_account }}' -- required
AND dialplan_id = '{{ dialplan_id }}' -- required
AND extension_id = '{{ extension_id }}' -- required
AND rule_id = '{{ rule_id }}' -- required
AND service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

List extension rules. Returns the identifiers of the rules of the extension. A rule is an action, such as play a sound or forward the call.

```sql
SELECT
rule_id,
action,
action_param,
negative_action,
position
FROM ovh.telephony.ovh_pabx_dialplan_extension_rules
WHERE billing_account = '{{ billing_account }}' -- required
AND dialplan_id = '{{ dialplan_id }}' -- required
AND extension_id = '{{ extension_id }}' -- required
AND service_name = '{{ service_name }}' -- required
AND x_pagination_mode = '{{ x_pagination_mode }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Create an extension rule. Creates a rule in the extension: an action such as playback, bridge, IVR, voicemail or TTS, its parameter and its position.

```sql
INSERT INTO ovh.telephony.ovh_pabx_dialplan_extension_rules (
action,
action_param,
negative_action,
position,
billing_account,
dialplan_id,
extension_id,
service_name
)
SELECT 
'{{ action }}' /* required */,
'{{ action_param }}',
{{ negative_action }} /* required */,
{{ position }} /* required */,
'{{ billing_account }}',
'{{ dialplan_id }}',
'{{ extension_id }}',
'{{ service_name }}'
RETURNING
rule_id,
action,
action_param,
negative_action,
position
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ovh_pabx_dialplan_extension_rules
  props:
    - name: billing_account
      value: "{{ billing_account }}"
      description: Required parameter for the ovh_pabx_dialplan_extension_rules resource.
    - name: dialplan_id
      value: {{ dialplan_id }}
      description: Required parameter for the ovh_pabx_dialplan_extension_rules resource.
    - name: extension_id
      value: {{ extension_id }}
      description: Required parameter for the ovh_pabx_dialplan_extension_rules resource.
    - name: service_name
      value: "{{ service_name }}"
      description: Required parameter for the ovh_pabx_dialplan_extension_rules resource.
    - name: action
      value: "{{ action }}"
      description: |
        The action made by the rule
      valid_values: ['bridge', 'endless_playback', 'hangup', 'hunting', 'ivr', 'playback', 'readDtmf', 'setCallerName', 'sleep', 'tts', 'voicemail']
    - name: action_param
      value: "{{ action_param }}"
      description: |
        The parameter of the chosen action
    - name: negative_action
      value: {{ negative_action }}
      description: |
        If true, the rule will be executed only when the result of the conditions is false
    - name: position
      value: {{ position }}
      description: |
        The position of the rule in the extension (the rules are executed following this order)
`}</CodeBlock>

</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="replace"
    values={[
        { label: 'replace', value: 'replace' }
    ]}
>
<TabItem value="replace">

Update an extension rule. Updates the action of the rule, its parameter, its position in the extension and whether it runs when the conditions are false.

```sql
REPLACE ovh.telephony.ovh_pabx_dialplan_extension_rules
SET 
action = '{{ action }}',
action_param = '{{ action_param }}',
negative_action = {{ negative_action }},
position = {{ position }}
WHERE 
billing_account = '{{ billing_account }}' --required
AND dialplan_id = '{{ dialplan_id }}' --required
AND extension_id = '{{ extension_id }}' --required
AND rule_id = '{{ rule_id }}' --required
AND service_name = '{{ service_name }}' --required;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete"
    values={[
        { label: 'delete', value: 'delete' }
    ]}
>
<TabItem value="delete">

Delete an extension rule. Deletes the rule from the extension of the dialplan. Its action no longer runs when the extension is executed.

```sql
DELETE FROM ovh.telephony.ovh_pabx_dialplan_extension_rules
WHERE billing_account = '{{ billing_account }}' --required
AND dialplan_id = '{{ dialplan_id }}' --required
AND extension_id = '{{ extension_id }}' --required
AND rule_id = '{{ rule_id }}' --required
AND service_name = '{{ service_name }}' --required
;
```
</TabItem>
</Tabs>
