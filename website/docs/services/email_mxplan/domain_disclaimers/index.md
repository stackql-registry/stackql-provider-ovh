--- 
title: domain_disclaimers
hide_title: false
hide_table_of_contents: false
keywords:
  - domain_disclaimers
  - email_mxplan
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the domain_disclaimers resource in the ovh email_mxplan service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>domain_disclaimers</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="domain_disclaimers" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.email_mxplan.domain_disclaimers" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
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
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>Disclaimer name</td>
</tr>
<tr>
    <td><CopyableCode code="task_pending_id" /></td>
    <td><code>integer</code></td>
    <td>task pending id (wire: taskPendingId)</td>
</tr>
<tr>
    <td><CopyableCode code="content" /></td>
    <td><code>string</code></td>
    <td>Signature, added at the bottom of your organization emails</td>
</tr>
<tr>
    <td><CopyableCode code="creation_date" /></td>
    <td><code>string (date-time)</code></td>
    <td>Creation date (wire: creationDate)</td>
</tr>
<tr>
    <td><CopyableCode code="outside_only" /></td>
    <td><code>boolean</code></td>
    <td>Activate the disclaimer only for external emails (wire: outsideOnly)</td>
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
    <td><a href="#parameter-domain_name"><code>domain_name</code></a>, <a href="#parameter-service"><code>service</code></a></td>
    <td></td>
    <td>Get the disclaimer. Returns the content of the disclaimer added at the bottom of the emails of the domain, and whether it is added only to external emails.</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-domain_name"><code>domain_name</code></a>, <a href="#parameter-service"><code>service</code></a>, <a href="#parameter-content"><code>content</code></a></td>
    <td></td>
    <td>Create a disclaimer. Creates the disclaimer added at the bottom of the emails of the domain, and returns the task. Set `outsideOnly` to true to add it only to external emails. Insert Active Directory attributes in `content` as `%%AttributeName%%`.</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-domain_name"><code>domain_name</code></a>, <a href="#parameter-service"><code>service</code></a></td>
    <td></td>
    <td>Update the disclaimer. Updates the `content` of the disclaimer of the domain, and `outsideOnly` to add it only to external emails. Insert Active Directory attributes in `content` as `%%AttributeName%%`.</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-domain_name"><code>domain_name</code></a>, <a href="#parameter-service"><code>service</code></a></td>
    <td></td>
    <td>Delete the disclaimer. Removes the disclaimer of the domain, so that it is no longer added to the emails sent from it, and returns the task.</td>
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
<tr id="parameter-domain_name">
    <td><CopyableCode code="domain_name" /></td>
    <td><code>string</code></td>
    <td>Domain name (wire: domainName)</td>
</tr>
<tr id="parameter-service">
    <td><CopyableCode code="service" /></td>
    <td><code>string</code></td>
    <td>The internal name of your mxplan organization</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

Get the disclaimer. Returns the content of the disclaimer added at the bottom of the emails of the domain, and whether it is added only to external emails.

```sql
SELECT
name,
task_pending_id,
content,
creation_date,
outside_only
FROM ovh.email_mxplan.domain_disclaimers
WHERE domain_name = '{{ domain_name }}' -- required
AND service = '{{ service }}' -- required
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

Create a disclaimer. Creates the disclaimer added at the bottom of the emails of the domain, and returns the task. Set `outsideOnly` to true to add it only to external emails. Insert Active Directory attributes in `content` as `%%AttributeName%%`.

```sql
INSERT INTO ovh.email_mxplan.domain_disclaimers (
content,
outside_only,
domain_name,
service
)
SELECT 
'{{ content }}' /* required */,
{{ outside_only }},
'{{ domain_name }}',
'{{ service }}'
RETURNING
id,
finish_date,
function,
status,
todo_date
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: domain_disclaimers
  props:
    - name: domain_name
      value: "{{ domain_name }}"
      description: Required parameter for the domain_disclaimers resource.
    - name: service
      value: "{{ service }}"
      description: Required parameter for the domain_disclaimers resource.
    - name: content
      value: "{{ content }}"
      description: |
        Signature, added at the bottom of your organization emails
    - name: outside_only
      value: {{ outside_only }}
      description: |
        Activate the disclaimer only for external emails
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

Update the disclaimer. Updates the `content` of the disclaimer of the domain, and `outsideOnly` to add it only to external emails. Insert Active Directory attributes in `content` as `%%AttributeName%%`.

```sql
REPLACE ovh.email_mxplan.domain_disclaimers
SET 
content = '{{ content }}',
outside_only = {{ outside_only }}
WHERE 
domain_name = '{{ domain_name }}' --required
AND service = '{{ service }}' --required;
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

Delete the disclaimer. Removes the disclaimer of the domain, so that it is no longer added to the emails sent from it, and returns the task.

```sql
DELETE FROM ovh.email_mxplan.domain_disclaimers
WHERE domain_name = '{{ domain_name }}' --required
AND service = '{{ service }}' --required
;
```
</TabItem>
</Tabs>
