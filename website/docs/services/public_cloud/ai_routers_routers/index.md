--- 
title: ai_routers_routers
hide_title: false
hide_table_of_contents: false
keywords:
  - ai_routers_routers
  - public_cloud
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the ai_routers_routers resource in the ovh public_cloud service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>ai_routers_routers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="ai_routers_routers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud.ai_routers_routers" /></td></tr>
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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the router</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification, to send back with an update so a concurrent change is not overwritten</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the router creation (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the router (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness of the router. `ERROR`: the latest configuration of the AI router project fails to compile, on this router or elsewhere, and an older one is still served. `READY`: in every other case. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last target specification of the router (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last router update (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A router of an AI router project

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
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td>Unique identifier of the router</td>
</tr>
<tr>
    <td><CopyableCode code="checksum" /></td>
    <td><code>string</code></td>
    <td>Hash of the target specification, to send back with an update so a concurrent change is not overwritten</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the router creation (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>Current state of the router (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Readiness of the router. `ERROR`: the latest configuration of the AI router project fails to compile, on this router or elsewhere, and an older one is still served. `READY`: in every other case. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="target_spec" /></td>
    <td><code>object</code></td>
    <td>Last target specification of the router (wire: targetSpec)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date of the last router update (wire: updatedAt)</td>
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
    <td><a href="#parameter-router_id"><code>router_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>The router as written, with `currentState` summarizing what the AI router project serves for it: the fallback pool and its pick, and what the served configuration compiled it into. That is its `requestKind`, the kind of request it is reached with, and its input and output modalities. `resourceStatus` is `ERROR` while the latest configuration of the AI router project fails to compile. `currentState.error` then carries the compiler's refusal when it names this router. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a></td>
    <td>Lists the routers of the AI router project. A router is a name clients put in the model field of their requests, with its routing. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Creates a router. Its routing is at least a fallback pool, the ranked deployments every request goes to. A tree refines that by reading the request and deciding per branch. The AI router project checks the whole routing. A refusal names the step it is about in `details.field`, for example `targetSpec.routing.tree.else`, and says why in `message`. A name another router of the AI router project holds is refused with a conflict. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-router_id"><code>router_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-target_spec"><code>target_spec</code></a></td>
    <td></td>
    <td>Replaces the router's target specification whole, routing included. A field the body leaves out is cleared, not kept. The list in `routing.classifiers` replaces the one currently set. The identifier does not change. The name can change, and clients then call the router by the new one. The body is checked and refused as a creation is. Send back the `checksum` from the latest read. The update is then refused with a conflict if the router changed since. When `checksum` is omitted, the last write wins. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-router_id"><code>router_id</code></a>, <a href="#parameter-router_project_id"><code>router_project_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Deletes the router. Refused with a conflict while another router of the AI router project delegates to it. (Alpha version)</td>
</tr>
<tr>
    <td><a href="#explain"><CopyableCode code="explain" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-routerId"><code>routerId</code></a>, <a href="#parameter-routerProjectId"><code>routerProjectId</code></a>, <a href="#parameter-project_id"><code>project_id</code></a>, <a href="#parameter-prompt"><code>prompt</code></a></td>
    <td></td>
    <td>Dry-runs the router against the prompt, read as the only user message of a chat request, against the live state of the AI router project. No model is called to answer, nothing is billed to a key and no request is recorded. A classifier that asks a model still asks it for real. The answer names the `outcome` in the words of the request log: `SERVED` by the deployment the request would go to, `REPLIED` or `REFUSED` by the tree, or `REJECTED` when no candidate deployment is in play. It gives the `deployment`, `reply` or `error` behind the outcome. It lists every candidate deployment, picked or set aside with its reason. It gives the answers of the classifiers with the time each took. `decision` is the account of the pass by the routing, one line per step, as for a request. The prompt is read by the routing and kept nowhere. Refused with a bad request when the served configuration of the AI router project does not hold the router yet. (Alpha version)</td>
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
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
</tr>
<tr id="parameter-routerId">
    <td><CopyableCode code="routerId" /></td>
    <td><code>string</code></td>
    <td>Router ID</td>
</tr>
<tr id="parameter-routerProjectId">
    <td><CopyableCode code="routerProjectId" /></td>
    <td><code>string</code></td>
    <td>Router project ID</td>
</tr>
<tr id="parameter-router_id">
    <td><CopyableCode code="router_id" /></td>
    <td><code>string</code></td>
    <td>Router ID (wire: routerId)</td>
</tr>
<tr id="parameter-router_project_id">
    <td><CopyableCode code="router_project_id" /></td>
    <td><code>string</code></td>
    <td>Router project ID (wire: routerProjectId)</td>
</tr>
<tr id="parameter-x_pagination_cursor">
    <td><CopyableCode code="x_pagination_cursor" /></td>
    <td><code>string</code></td>
    <td>Pagination cursor (wire: X-Pagination-Cursor)</td>
</tr>
<tr id="parameter-x_pagination_size">
    <td><CopyableCode code="x_pagination_size" /></td>
    <td><code>integer</code></td>
    <td>Pagination size (wire: X-Pagination-Size)</td>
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

The router as written, with `currentState` summarizing what the AI router project serves for it: the fallback pool and its pick, and what the served configuration compiled it into. That is its `requestKind`, the kind of request it is reached with, and its input and output modalities. `resourceStatus` is `ERROR` while the latest configuration of the AI router project fails to compile. `currentState.error` then carries the compiler's refusal when it names this router. (Alpha version)

```sql
SELECT
id,
checksum,
created_at,
current_state,
resource_status,
target_spec,
updated_at
FROM ovh.public_cloud.ai_routers_routers
WHERE router_id = '{{ router_id }}' -- required
AND router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
<TabItem value="list">

Lists the routers of the AI router project. A router is a name clients put in the model field of their requests, with its routing. (Alpha version)

```sql
SELECT
id,
checksum,
created_at,
current_state,
resource_status,
target_spec,
updated_at
FROM ovh.public_cloud.ai_routers_routers
WHERE router_project_id = '{{ router_project_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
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

Creates a router. Its routing is at least a fallback pool, the ranked deployments every request goes to. A tree refines that by reading the request and deciding per branch. The AI router project checks the whole routing. A refusal names the step it is about in `details.field`, for example `targetSpec.routing.tree.else`, and says why in `message`. A name another router of the AI router project holds is refused with a conflict. (Alpha version)

```sql
INSERT INTO ovh.public_cloud.ai_routers_routers (
target_spec,
router_project_id,
project_id
)
SELECT 
'{{ target_spec }}' /* required */,
'{{ router_project_id }}',
'{{ project_id }}'
RETURNING
id,
checksum,
created_at,
current_state,
resource_status,
target_spec,
updated_at
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: ai_routers_routers
  props:
    - name: router_project_id
      value: "{{ router_project_id }}"
      description: Required parameter for the ai_routers_routers resource.
    - name: project_id
      value: "{{ project_id }}"
      description: Required parameter for the ai_routers_routers resource.
    - name: target_spec
      description: |
        Target specification of the router to create
      value:
        name: "{{ name }}"
        routing:
          classifiers:
            - choice:
                maxPromptChars: {{ maxPromptChars }}
                model: "{{ model }}"
                questions:
                  - choices: "{{ choices }}"
                    instructions: "{{ instructions }}"
                    levels: "{{ levels }}"
                    minConfidence: {{ minConfidence }}
                    minMargin: {{ minMargin }}
                    minProbability: {{ minProbability }}
                    name: "{{ name }}"
                    no: "{{ no }}"
                    ordered: {{ ordered }}
                    type: "{{ type }}"
                    yes: "{{ yes }}"
                timeoutMs: {{ timeoutMs }}
              description: "{{ description }}"
              keywords: "{{ keywords }}"
              name: "{{ name }}"
          fallback:
            pick: "{{ pick }}"
            targets:
              - model: "{{ model }}"
                reasoningEffort: "{{ reasoningEffort }}"
          tree:
            cases: "{{ cases }}"
            default: "{{ default }}"
            else: "{{ else }}"
            if:
              codePresent: {{ codePresent }}
              complexity: "{{ complexity }}"
              complexityAtLeast: "{{ complexityAtLeast }}"
              is:
                classifier: "{{ classifier }}"
                orHigher: {{ orHigher }}
                value: "{{ value }}"
              keyRateAbove: {{ keyRateAbove }}
              keywordAny:
                - "{{ keywordAny }}"
              patternAny:
                - "{{ patternAny }}"
              projectRateAbove: {{ projectRateAbove }}
              routerRateAbove: {{ routerRateAbove }}
              tokensAbove: {{ tokensAbove }}
              tokensBelow: {{ tokensBelow }}
              trafficShare: {{ trafficShare }}
            next: "{{ next }}"
            read:
              - "{{ read }}"
            refuse:
              code: "{{ code }}"
              message: "{{ message }}"
              status: {{ status }}
            reply:
              content: "{{ content }}"
            switch: "{{ switch }}"
            then: "{{ then }}"
            use:
              pick: "{{ pick }}"
              targets:
                - model: "{{ model }}"
                  reasoningEffort: "{{ reasoningEffort }}"
              useFallback: {{ useFallback }}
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

Replaces the router's target specification whole, routing included. A field the body leaves out is cleared, not kept. The list in `routing.classifiers` replaces the one currently set. The identifier does not change. The name can change, and clients then call the router by the new one. The body is checked and refused as a creation is. Send back the `checksum` from the latest read. The update is then refused with a conflict if the router changed since. When `checksum` is omitted, the last write wins. (Alpha version)

```sql
REPLACE ovh.public_cloud.ai_routers_routers
SET 
checksum = '{{ checksum }}',
target_spec = '{{ target_spec }}'
WHERE 
router_id = '{{ router_id }}' --required
AND router_project_id = '{{ router_project_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
AND target_spec = '{{ target_spec }}' --required
RETURNING
id,
checksum,
created_at,
current_state,
resource_status,
target_spec,
updated_at;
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

Deletes the router. Refused with a conflict while another router of the AI router project delegates to it. (Alpha version)

```sql
DELETE FROM ovh.public_cloud.ai_routers_routers
WHERE router_id = '{{ router_id }}' --required
AND router_project_id = '{{ router_project_id }}' --required
AND project_id = '{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="explain"
    values={[
        { label: 'explain', value: 'explain' }
    ]}
>
<TabItem value="explain">

Dry-runs the router against the prompt, read as the only user message of a chat request, against the live state of the AI router project. No model is called to answer, nothing is billed to a key and no request is recorded. A classifier that asks a model still asks it for real. The answer names the `outcome` in the words of the request log: `SERVED` by the deployment the request would go to, `REPLIED` or `REFUSED` by the tree, or `REJECTED` when no candidate deployment is in play. It gives the `deployment`, `reply` or `error` behind the outcome. It lists every candidate deployment, picked or set aside with its reason. It gives the answers of the classifiers with the time each took. `decision` is the account of the pass by the routing, one line per step, as for a request. The prompt is read by the routing and kept nowhere. Refused with a bad request when the served configuration of the AI router project does not hold the router yet. (Alpha version)

```sql
EXEC ovh.public_cloud.ai_routers_routers.explain 
@routerId='{{ routerId }}' --required, 
@routerProjectId='{{ routerProjectId }}' --required, 
@project_id='{{ project_id }}' --required unless OVH_CLOUD_PROJECT_SERVICE is set 
@@json=
'{
"prompt": "{{ prompt }}"
}'
;
```
</TabItem>
</Tabs>
