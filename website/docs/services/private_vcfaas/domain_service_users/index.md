--- 
title: domain_service_users
hide_title: false
hide_table_of_contents: false
keywords:
  - domain_service_users
  - private_vcfaas
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the domain_service_users resource in the ovh private_vcfaas service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>domain_service_users</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="domain_service_users" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.private_vcfaas.domain_service_users" /></td></tr>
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
    <td>Unique identifier of the service user, its login, `svc-` followed by the name, for example svc-veeam-01</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time the service user was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>What is currently true of the service user on its component (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Asynchronous tasks running on this service user. Follow a task through its link until its status is `DONE` or `ERROR`. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Reflects the readiness of the service user. `SUSPENDED` when the account is disabled. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time this resource was last modified (wire: updatedAt)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Private VCF service user, a local account on the vCenter or the NSX of a workload domain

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
    <td>Unique identifier of the service user, its login, `svc-` followed by the name, for example svc-veeam-01</td>
</tr>
<tr>
    <td><CopyableCode code="created_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time the service user was created (wire: createdAt)</td>
</tr>
<tr>
    <td><CopyableCode code="current_state" /></td>
    <td><code>object</code></td>
    <td>What is currently true of the service user on its component (wire: currentState)</td>
</tr>
<tr>
    <td><CopyableCode code="current_tasks" /></td>
    <td><code>array</code></td>
    <td>Asynchronous tasks running on this service user. Follow a task through its link until its status is `DONE` or `ERROR`. (wire: currentTasks)</td>
</tr>
<tr>
    <td><CopyableCode code="resource_status" /></td>
    <td><code>string</code></td>
    <td>Reflects the readiness of the service user. `SUSPENDED` when the account is disabled. (CREATING, CREATION_PLANNED, DELETING, ERROR, OUT_OF_SYNC, READY, SUSPENDED, UNKNOWN, UPDATING) (wire: resourceStatus)</td>
</tr>
<tr>
    <td><CopyableCode code="updated_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date and time this resource was last modified (wire: updatedAt)</td>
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
    <td><a href="#parameter-domain_id"><code>domain_id</code></a>, <a href="#parameter-service_user_id"><code>service_user_id</code></a></td>
    <td></td>
    <td>A service user is a local account on the vCenter or the NSX of the workload domain, for software such as a backup product. It works as an API client only and cannot open the vSphere Client or the NSX Manager. The response carries the last 20 events of the user. (Beta version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-domain_id"><code>domain_id</code></a></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a>, <a href="#parameter-component"><code>component</code></a>, <a href="#parameter-status"><code>status</code></a></td>
    <td>Service users are the local accounts created for the software of the customer on the vCenter or the NSX of the workload domain. The list does not carry the events of each user. (Beta version)</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-domain_id"><code>domain_id</code></a>, <a href="#parameter-component"><code>component</code></a>, <a href="#parameter-name"><code>name</code></a>, <a href="#parameter-role"><code>role</code></a></td>
    <td></td>
    <td>Creates a local account on the vCenter or the NSX of the workload domain with a generated password. The creation runs asynchronously: follow the task listed in `currentTasks`. The user is `PROVISIONING` until the task is `DONE`. Once the task is `DONE`, get the password link with `GET /privateVCFaaS/domain/&#123;domainId&#125;/serviceUser/&#123;serviceUserId&#125;/passwordLink`. Refused with 409 while another service user operation runs on the workload domain. At most 5 service users per workload domain. (Beta version)</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-domain_id"><code>domain_id</code></a>, <a href="#parameter-service_user_id"><code>service_user_id</code></a></td>
    <td></td>
    <td>Removes the local account from its component. Allowed from any status. The deletion runs asynchronously: follow the task listed in `currentTasks`. Refused with 409 while another service user operation runs on the workload domain. The events of the user are kept with the workload domain. (Beta version)</td>
</tr>
<tr>
    <td><a href="#disable"><CopyableCode code="disable" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-domainId"><code>domainId</code></a>, <a href="#parameter-serviceUserId"><code>serviceUserId</code></a></td>
    <td></td>
    <td>Stops the account from logging in. Allowed when the user is `ACTIVE`. The password is kept. The change runs asynchronously: follow the task listed in `currentTasks`. Refused with 409 when the user is in another status, or while another service user operation runs on the workload domain. (Beta version)</td>
</tr>
<tr>
    <td><a href="#enable"><CopyableCode code="enable" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-domainId"><code>domainId</code></a>, <a href="#parameter-serviceUserId"><code>serviceUserId</code></a></td>
    <td></td>
    <td>Lets the account log in again. Allowed when the user is `DISABLED`. On `NSX`, the platform sets a new password: once the task is `DONE`, get its link with `GET /privateVCFaaS/domain/&#123;domainId&#125;/serviceUser/&#123;serviceUserId&#125;/passwordLink`. On `VCENTER`, the password is kept. The change runs asynchronously: follow the task listed in `currentTasks`. Refused with 409 when the user is in another status, or while another service user operation runs on the workload domain. (Beta version)</td>
</tr>
<tr>
    <td><a href="#reset_password"><CopyableCode code="reset_password" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-domainId"><code>domainId</code></a>, <a href="#parameter-serviceUserId"><code>serviceUserId</code></a></td>
    <td></td>
    <td>Generates a new password for the account. The previous password stops working at once. Allowed when the user is `ACTIVE`, `FAILED` or `PROVISIONING`. A reset of a `FAILED` user provisions it again. The reset runs asynchronously: follow the task listed in `currentTasks`. Once the task is `DONE`, get the password link with `GET /privateVCFaaS/domain/&#123;domainId&#125;/serviceUser/&#123;serviceUserId&#125;/passwordLink`. Refused with 409 when the user is in another status, or while another service user operation runs on the workload domain. (Beta version)</td>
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
<tr id="parameter-domainId">
    <td><CopyableCode code="domainId" /></td>
    <td><code>string</code></td>
    <td>Domain ID</td>
</tr>
<tr id="parameter-domain_id">
    <td><CopyableCode code="domain_id" /></td>
    <td><code>string</code></td>
    <td>Domain ID (wire: domainId)</td>
</tr>
<tr id="parameter-serviceUserId">
    <td><CopyableCode code="serviceUserId" /></td>
    <td><code>string</code></td>
    <td>Service user ID</td>
</tr>
<tr id="parameter-service_user_id">
    <td><CopyableCode code="service_user_id" /></td>
    <td><code>string</code></td>
    <td>Service user ID (wire: serviceUserId)</td>
</tr>
<tr id="parameter-component">
    <td><CopyableCode code="component" /></td>
    <td><code>string</code></td>
    <td>Component of the service users to return. When omitted, every component is returned.</td>
</tr>
<tr id="parameter-status">
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>Status of the service users to return. When omitted, every status is returned.</td>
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

A service user is a local account on the vCenter or the NSX of the workload domain, for software such as a backup product. It works as an API client only and cannot open the vSphere Client or the NSX Manager. The response carries the last 20 events of the user. (Beta version)

```sql
SELECT
id,
created_at,
current_state,
current_tasks,
resource_status,
updated_at
FROM ovh.private_vcfaas.domain_service_users
WHERE domain_id = '{{ domain_id }}' -- required
AND service_user_id = '{{ service_user_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

Service users are the local accounts created for the software of the customer on the vCenter or the NSX of the workload domain. The list does not carry the events of each user. (Beta version)

```sql
SELECT
id,
created_at,
current_state,
current_tasks,
resource_status,
updated_at
FROM ovh.private_vcfaas.domain_service_users
WHERE domain_id = '{{ domain_id }}' -- required
AND x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
AND component = '{{ component }}'
AND status = '{{ status }}'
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

Creates a local account on the vCenter or the NSX of the workload domain with a generated password. The creation runs asynchronously: follow the task listed in `currentTasks`. The user is `PROVISIONING` until the task is `DONE`. Once the task is `DONE`, get the password link with `GET /privateVCFaaS/domain/&#123;domainId&#125;/serviceUser/&#123;serviceUserId&#125;/passwordLink`. Refused with 409 while another service user operation runs on the workload domain. At most 5 service users per workload domain. (Beta version)

```sql
INSERT INTO ovh.private_vcfaas.domain_service_users (
component,
name,
role,
domain_id
)
SELECT 
'{{ component }}' /* required */,
'{{ name }}' /* required */,
'{{ role }}' /* required */,
'{{ domain_id }}'
RETURNING
id,
created_at,
current_state,
current_tasks,
resource_status,
updated_at
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: domain_service_users
  props:
    - name: domain_id
      value: "{{ domain_id }}"
      description: Required parameter for the domain_service_users resource.
    - name: component
      value: "{{ component }}"
      description: |
        Component of the workload domain the account is created on
      valid_values: ['NSX', 'VCENTER']
    - name: name
      value: "{{ name }}"
      description: |
        Name of the service user, without the \`svc-\` prefix the platform adds. Lowercase letters, digits, \`.\`, \`_\` and \`-\`, starting with a letter or a digit. Unique in the workload domain. From 1 to 28 characters.
    - name: role
      value: "{{ role }}"
      description: |
        Tenant role the account holds on its component
      valid_values: ['VCF_ADMINS', 'VCF_READERS']
`}</CodeBlock>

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

Removes the local account from its component. Allowed from any status. The deletion runs asynchronously: follow the task listed in `currentTasks`. Refused with 409 while another service user operation runs on the workload domain. The events of the user are kept with the workload domain. (Beta version)

```sql
DELETE FROM ovh.private_vcfaas.domain_service_users
WHERE domain_id = '{{ domain_id }}' --required
AND service_user_id = '{{ service_user_id }}' --required
;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="disable"
    values={[
        { label: 'disable', value: 'disable' },
        { label: 'enable', value: 'enable' },
        { label: 'reset_password', value: 'reset_password' }
    ]}
>
<TabItem value="disable">

Stops the account from logging in. Allowed when the user is `ACTIVE`. The password is kept. The change runs asynchronously: follow the task listed in `currentTasks`. Refused with 409 when the user is in another status, or while another service user operation runs on the workload domain. (Beta version)

```sql
EXEC ovh.private_vcfaas.domain_service_users.disable 
@domainId='{{ domainId }}' --required, 
@serviceUserId='{{ serviceUserId }}' --required
;
```
</TabItem>
<TabItem value="enable">

Lets the account log in again. Allowed when the user is `DISABLED`. On `NSX`, the platform sets a new password: once the task is `DONE`, get its link with `GET /privateVCFaaS/domain/&#123;domainId&#125;/serviceUser/&#123;serviceUserId&#125;/passwordLink`. On `VCENTER`, the password is kept. The change runs asynchronously: follow the task listed in `currentTasks`. Refused with 409 when the user is in another status, or while another service user operation runs on the workload domain. (Beta version)

```sql
EXEC ovh.private_vcfaas.domain_service_users.enable 
@domainId='{{ domainId }}' --required, 
@serviceUserId='{{ serviceUserId }}' --required
;
```
</TabItem>
<TabItem value="reset_password">

Generates a new password for the account. The previous password stops working at once. Allowed when the user is `ACTIVE`, `FAILED` or `PROVISIONING`. A reset of a `FAILED` user provisions it again. The reset runs asynchronously: follow the task listed in `currentTasks`. Once the task is `DONE`, get the password link with `GET /privateVCFaaS/domain/&#123;domainId&#125;/serviceUser/&#123;serviceUserId&#125;/passwordLink`. Refused with 409 when the user is in another status, or while another service user operation runs on the workload domain. (Beta version)

```sql
EXEC ovh.private_vcfaas.domain_service_users.reset_password 
@domainId='{{ domainId }}' --required, 
@serviceUserId='{{ serviceUserId }}' --required
;
```
</TabItem>
</Tabs>
