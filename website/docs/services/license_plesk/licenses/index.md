--- 
title: licenses
hide_title: false
hide_table_of_contents: false
keywords:
  - licenses
  - license_plesk
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the licenses resource in the ovh license_plesk service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>licenses</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="licenses" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.license_plesk.licenses" /></td></tr>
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
    <td><CopyableCode code="license_id" /></td>
    <td><code>string</code></td>
    <td>The license id on license provider side (wire: licenseId)</td>
</tr>
<tr>
    <td><CopyableCode code="creation" /></td>
    <td><code>string (date-time)</code></td>
    <td>This license creation date</td>
</tr>
<tr>
    <td><CopyableCode code="delete_at_expiration" /></td>
    <td><code>boolean</code></td>
    <td>Shall we delete this on expiration ? (wire: deleteAtExpiration)</td>
</tr>
<tr>
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td>The internal name of your license</td>
</tr>
<tr>
    <td><CopyableCode code="domain_number" /></td>
    <td><code>string</code></td>
    <td>The amount of domain this license can manage (0, 1, 10, 100, 30, 300, unlimited) (wire: domainNumber)</td>
</tr>
<tr>
    <td><CopyableCode code="iam" /></td>
    <td><code>object</code></td>
    <td>IAM resource metadata</td>
</tr>
<tr>
    <td><CopyableCode code="information_key" /></td>
    <td><code>string</code></td>
    <td>This license Information key (wire: informationKey)</td>
</tr>
<tr>
    <td><CopyableCode code="ip" /></td>
    <td><code>string (ipv4)</code></td>
    <td>The ip on which this license is attached (example: 192.0.2.0)</td>
</tr>
<tr>
    <td><CopyableCode code="key" /></td>
    <td><code>string</code></td>
    <td>This license key</td>
</tr>
<tr>
    <td><CopyableCode code="product_key" /></td>
    <td><code>string</code></td>
    <td>This license product key (wire: productKey)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>This license state (ok, released, terminated, toDeliver)</td>
</tr>
<tr>
    <td><CopyableCode code="version" /></td>
    <td><code>string</code></td>
    <td>This license version (PLESK_10_AND_LATER, PLESK_10_AND_LATER_FOR_KVM, PLESK_10_AND_LATER_FOR_VMWARE, PLESK_10_AND_LATER_FOR_VZ, PLESK_10_AND_LATER_FOR_WIN, PLESK_10_AND_LATER_FOR_WIN_FOR_VMWARE, PLESK_10_AND_LATER_FOR_WIN_FOR_VZ, PLESK_10_AND_LATER_FOR_WIN_FOR_XEN, PLESK_10_AND_LATER_FOR_XEN, PLESK_12_VPS_WEB_ADMIN, PLESK_12_VPS_WEB_APP, PLESK_12_VPS_WEB_HOST, PLESK_12_VPS_WEB_HOST_CLNX, PLESK_12_VPS_WEB_PRO, PLESK_12_VPS_WEB_PRO_CLNX, PLESK_12_WEB_ADMIN, PLESK_12_WEB_APP, PLESK_12_WEB_HOST, PLESK_12_WEB_HOST_CLNX, PLESK_12_WEB_PRO, PLESK_12_WEB_PRO_CLNX, PLESK_75_RELOADED, PLESK_80, PLESK_80_FOR_VZ, PLESK_81_FOR_WIN, PLESK_9, PLESK_95, PLESK_95_FOR_VZ, PLESK_95_FOR_WIN, PLESK_9_FOR_VZ, PLESK_9_FOR_WIN, PLESK_ONYX_VPS_WEB_ADMIN, PLESK_ONYX_VPS_WEB_APP, PLESK_ONYX_VPS_WEB_HOST, PLESK_ONYX_VPS_WEB_HOST_CLNX, PLESK_ONYX_VPS_WEB_PRO, PLESK_ONYX_VPS_WEB_PRO_CLNX, PLESK_ONYX_WEB_ADMIN, PLESK_ONYX_WEB_APP, PLESK_ONYX_WEB_HOST, PLESK_ONYX_WEB_HOST_CLNX, PLESK_ONYX_WEB_PRO, PLESK_ONYX_WEB_PRO_CLNX, PLESK_VPS_WEB_ADMIN, PLESK_VPS_WEB_HOST, PLESK_VPS_WEB_PRO, PLESK_WEB_ADMIN, PLESK_WEB_HOST, PLESK_WEB_PRO, plesk-12-webadmin, plesk-12-webadmin-for-vps, plesk-12-webhost, plesk-12-webhost-for-vps, plesk-12-webpro, plesk-12-webpro-for-vps, plesk-webadmin, plesk-webadmin-for-vps, plesk-webhost, plesk-webhost-for-vps, plesk-webpro, plesk-webpro-for-vps)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

Your Plesk license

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
    <td><CopyableCode code="license_id" /></td>
    <td><code>string</code></td>
    <td>The license id on license provider side (wire: licenseId)</td>
</tr>
<tr>
    <td><CopyableCode code="creation" /></td>
    <td><code>string (date-time)</code></td>
    <td>This license creation date</td>
</tr>
<tr>
    <td><CopyableCode code="delete_at_expiration" /></td>
    <td><code>boolean</code></td>
    <td>Shall we delete this on expiration ? (wire: deleteAtExpiration)</td>
</tr>
<tr>
    <td><CopyableCode code="domain" /></td>
    <td><code>string</code></td>
    <td>The internal name of your license</td>
</tr>
<tr>
    <td><CopyableCode code="domain_number" /></td>
    <td><code>string</code></td>
    <td>The amount of domain this license can manage (0, 1, 10, 100, 30, 300, unlimited) (wire: domainNumber)</td>
</tr>
<tr>
    <td><CopyableCode code="iam" /></td>
    <td><code>object</code></td>
    <td>IAM resource metadata</td>
</tr>
<tr>
    <td><CopyableCode code="information_key" /></td>
    <td><code>string</code></td>
    <td>This license Information key (wire: informationKey)</td>
</tr>
<tr>
    <td><CopyableCode code="ip" /></td>
    <td><code>string (ipv4)</code></td>
    <td>The ip on which this license is attached (example: 192.0.2.0)</td>
</tr>
<tr>
    <td><CopyableCode code="key" /></td>
    <td><code>string</code></td>
    <td>This license key</td>
</tr>
<tr>
    <td><CopyableCode code="product_key" /></td>
    <td><code>string</code></td>
    <td>This license product key (wire: productKey)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>This license state (ok, released, terminated, toDeliver)</td>
</tr>
<tr>
    <td><CopyableCode code="version" /></td>
    <td><code>string</code></td>
    <td>This license version (PLESK_10_AND_LATER, PLESK_10_AND_LATER_FOR_KVM, PLESK_10_AND_LATER_FOR_VMWARE, PLESK_10_AND_LATER_FOR_VZ, PLESK_10_AND_LATER_FOR_WIN, PLESK_10_AND_LATER_FOR_WIN_FOR_VMWARE, PLESK_10_AND_LATER_FOR_WIN_FOR_VZ, PLESK_10_AND_LATER_FOR_WIN_FOR_XEN, PLESK_10_AND_LATER_FOR_XEN, PLESK_12_VPS_WEB_ADMIN, PLESK_12_VPS_WEB_APP, PLESK_12_VPS_WEB_HOST, PLESK_12_VPS_WEB_HOST_CLNX, PLESK_12_VPS_WEB_PRO, PLESK_12_VPS_WEB_PRO_CLNX, PLESK_12_WEB_ADMIN, PLESK_12_WEB_APP, PLESK_12_WEB_HOST, PLESK_12_WEB_HOST_CLNX, PLESK_12_WEB_PRO, PLESK_12_WEB_PRO_CLNX, PLESK_75_RELOADED, PLESK_80, PLESK_80_FOR_VZ, PLESK_81_FOR_WIN, PLESK_9, PLESK_95, PLESK_95_FOR_VZ, PLESK_95_FOR_WIN, PLESK_9_FOR_VZ, PLESK_9_FOR_WIN, PLESK_ONYX_VPS_WEB_ADMIN, PLESK_ONYX_VPS_WEB_APP, PLESK_ONYX_VPS_WEB_HOST, PLESK_ONYX_VPS_WEB_HOST_CLNX, PLESK_ONYX_VPS_WEB_PRO, PLESK_ONYX_VPS_WEB_PRO_CLNX, PLESK_ONYX_WEB_ADMIN, PLESK_ONYX_WEB_APP, PLESK_ONYX_WEB_HOST, PLESK_ONYX_WEB_HOST_CLNX, PLESK_ONYX_WEB_PRO, PLESK_ONYX_WEB_PRO_CLNX, PLESK_VPS_WEB_ADMIN, PLESK_VPS_WEB_HOST, PLESK_VPS_WEB_PRO, PLESK_WEB_ADMIN, PLESK_WEB_HOST, PLESK_WEB_PRO, plesk-12-webadmin, plesk-12-webadmin-for-vps, plesk-12-webhost, plesk-12-webhost-for-vps, plesk-12-webpro, plesk-12-webpro-for-vps, plesk-webadmin, plesk-webadmin-for-vps, plesk-webhost, plesk-webhost-for-vps, plesk-webpro, plesk-webpro-for-vps)</td>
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
    <td><a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Get a Plesk license. Returns the license ID, version, status, IP address, domain number and the license, product and information keys.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-iam_tags"><code>iam_tags</code></a>, <a href="#parameter-x_pagination_mode"><code>x_pagination_mode</code></a></td>
    <td>List your Plesk licenses. Returns the names of the Plesk licenses of the account; each name is the service name used by the other calls.</td>
</tr>
<tr>
    <td><a href="#replace"><CopyableCode code="replace" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-service_name"><code>service_name</code></a></td>
    <td></td>
    <td>Update a Plesk license. Changes the settings that can be modified: the automatic deletion at expiration.</td>
</tr>
<tr>
    <td><a href="#change_ip"><CopyableCode code="change_ip" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-serviceName"><code>serviceName</code></a>, <a href="#parameter-destinationIp"><code>destinationIp</code></a></td>
    <td></td>
    <td>Move a Plesk license to another IP. Starts the move of the license to the given IP and returns the task that performs it.</td>
</tr>
<tr>
    <td><a href="#confirm_termination"><CopyableCode code="confirm_termination" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-serviceName"><code>serviceName</code></a>, <a href="#parameter-token"><code>token</code></a></td>
    <td></td>
    <td>Confirm service termination. Terminates the service with the token sent by email to the admin contact. A reason, a future use and a comment can be given.</td>
</tr>
<tr>
    <td><a href="#terminate"><CopyableCode code="terminate" /></a></td>
    <td><CopyableCode code="exec" /></td>
    <td><a href="#parameter-serviceName"><code>serviceName</code></a></td>
    <td></td>
    <td>Request service termination. Starts the termination of the service. The admin contact receives a token by email, to confirm with the `confirmTermination` call.</td>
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
<tr id="parameter-serviceName">
    <td><CopyableCode code="serviceName" /></td>
    <td><code>string</code></td>
    <td>The name of your Plesk license</td>
</tr>
<tr id="parameter-service_name">
    <td><CopyableCode code="service_name" /></td>
    <td><code>string</code></td>
    <td>The name of your Plesk license (wire: serviceName)</td>
</tr>
<tr id="parameter-iam_tags">
    <td><CopyableCode code="iam_tags" /></td>
    <td><code>object</code></td>
    <td>Filter resources on IAM tags (wire: iamTags)</td>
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

Get a Plesk license. Returns the license ID, version, status, IP address, domain number and the license, product and information keys.

```sql
SELECT
license_id,
creation,
delete_at_expiration,
domain,
domain_number,
iam,
information_key,
ip,
key,
product_key,
status,
version
FROM ovh.license_plesk.licenses
WHERE service_name = '{{ service_name }}' -- required
;
```
</TabItem>
<TabItem value="list">

List your Plesk licenses. Returns the names of the Plesk licenses of the account; each name is the service name used by the other calls.

```sql
SELECT
license_id,
creation,
delete_at_expiration,
domain,
domain_number,
iam,
information_key,
ip,
key,
product_key,
status,
version
FROM ovh.license_plesk.licenses
WHERE iam_tags = '{{ iam_tags }}'
AND x_pagination_mode = '{{ x_pagination_mode }}'
;
```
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

Update a Plesk license. Changes the settings that can be modified: the automatic deletion at expiration.

```sql
REPLACE ovh.license_plesk.licenses
SET 
delete_at_expiration = {{ delete_at_expiration }}
WHERE 
service_name = '{{ service_name }}' --required;
```
</TabItem>
</Tabs>


## Lifecycle Methods

EXEC variables use wire (API) names.

<Tabs
    defaultValue="change_ip"
    values={[
        { label: 'change_ip', value: 'change_ip' },
        { label: 'confirm_termination', value: 'confirm_termination' },
        { label: 'terminate', value: 'terminate' }
    ]}
>
<TabItem value="change_ip">

Move a Plesk license to another IP. Starts the move of the license to the given IP and returns the task that performs it.

```sql
EXEC ovh.license_plesk.licenses.change_ip 
@serviceName='{{ serviceName }}' --required 
@@json=
'{
"destinationIp": "{{ destinationIp }}"
}'
;
```
</TabItem>
<TabItem value="confirm_termination">

Confirm service termination. Terminates the service with the token sent by email to the admin contact. A reason, a future use and a comment can be given.

```sql
EXEC ovh.license_plesk.licenses.confirm_termination 
@serviceName='{{ serviceName }}' --required 
@@json=
'{
"commentary": "{{ commentary }}", 
"futureUse": "{{ futureUse }}", 
"reason": "{{ reason }}", 
"token": "{{ token }}"
}'
;
```
</TabItem>
<TabItem value="terminate">

Request service termination. Starts the termination of the service. The admin contact receives a token by email, to confirm with the `confirmTermination` call.

```sql
EXEC ovh.license_plesk.licenses.terminate 
@serviceName='{{ serviceName }}' --required
;
```
</TabItem>
</Tabs>
