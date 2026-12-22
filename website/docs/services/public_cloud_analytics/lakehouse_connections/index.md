--- 
title: lakehouse_connections
hide_title: false
hide_table_of_contents: false
keywords:
  - lakehouse_connections
  - public_cloud_analytics
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the lakehouse_connections resource in the ovh public_cloud_analytics service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>lakehouse_connections</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="lakehouse_connections" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.public_cloud_analytics.lakehouse_connections" /></td></tr>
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
    <td><CopyableCode code="catalogs" /></td>
    <td><code>array</code></td>
    <td>The READY catalogs of the lakehouse that the SQL endpoint serves, sorted by name. Catalogs being created or deleted are left out. Empty until the first catalog is READY and the SQL endpoint is published.</td>
</tr>
<tr>
    <td><CopyableCode code="console" /></td>
    <td><code>object</code></td>
    <td>The data console of the lakehouse. Null when the region publishes none, and until the region reports the endpoints of the lakehouse.</td>
</tr>
<tr>
    <td><CopyableCode code="iceberg" /></td>
    <td><code>object</code></td>
    <td>How an Apache Iceberg client reaches the catalogs of the lakehouse. Null until the region reports the endpoints of the lakehouse.</td>
</tr>
<tr>
    <td><CopyableCode code="realm" /></td>
    <td><code>string</code></td>
    <td>Realm of the lakehouse in the Apache Iceberg REST catalog of the region, the value your client sends in the header named by realmHeader. Null until the region reserves the realm.</td>
</tr>
<tr>
    <td><CopyableCode code="realm_header" /></td>
    <td><code>string</code></td>
    <td>Name of the HTTP header carrying the realm: `Polaris-Realm` (wire: realmHeader)</td>
</tr>
<tr>
    <td><CopyableCode code="s_3" /></td>
    <td><code>object</code></td>
    <td>How a client reaches the storage of the lakehouse, signing with the S3 key of a credential. Null until the region reports the bucket. (wire: s3)</td>
</tr>
<tr>
    <td><CopyableCode code="sql" /></td>
    <td><code>object</code></td>
    <td>How a SQL client reaches the SQL endpoint of the lakehouse. Null until the region reports the SQL endpoint.</td>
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
    <td><a href="#parameter-lakehouse_id"><code>lakehouse_id</code></a>, <a href="#parameter-project_id"><code>project_id</code></a></td>
    <td></td>
    <td>Returns everything a client needs to reach the lakehouse, except the credentials: the realm and the header carrying it, the Apache Iceberg REST catalog and its OAuth2 token service, the SQL endpoint and its JDBC and Trino URIs, the S3 endpoint and bucket, the data console when the region publishes one, and one entry per catalog with its warehouse name, the name the SQL endpoint serves it under and its JDBC and Trino URIs. The credentials come from a credential of a user: its client identifier and secret are the OAuth2 pair of every client and the user name and password of the SQL endpoint, and its S3 key, when it has one, signs the storage reads and writes.&lt;br /&gt;&lt;br /&gt;The facts are those of the lakehouse: a lakehouse with a source-address allowlist is served on hosts of its own, which this call returns. Each section is null until the region reports it, and catalogs lists the READY catalogs the SQL endpoint serves, leaving out the catalogs being created or deleted: a client renders what is there and waits for the rest.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)</td>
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
<tr id="parameter-lakehouse_id">
    <td><CopyableCode code="lakehouse_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Lakehouse ID (wire: lakehouseId)</td>
</tr>
<tr id="parameter-project_id">
    <td><CopyableCode code="project_id" /></td>
    <td><code>string</code></td>
    <td>The Public Cloud project ID. Resolved from OVH_CLOUD_PROJECT_SERVICE when set.</td>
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

Returns everything a client needs to reach the lakehouse, except the credentials: the realm and the header carrying it, the Apache Iceberg REST catalog and its OAuth2 token service, the SQL endpoint and its JDBC and Trino URIs, the S3 endpoint and bucket, the data console when the region publishes one, and one entry per catalog with its warehouse name, the name the SQL endpoint serves it under and its JDBC and Trino URIs. The credentials come from a credential of a user: its client identifier and secret are the OAuth2 pair of every client and the user name and password of the SQL endpoint, and its S3 key, when it has one, signs the storage reads and writes.&lt;br /&gt;&lt;br /&gt;The facts are those of the lakehouse: a lakehouse with a source-address allowlist is served on hosts of its own, which this call returns. Each section is null until the region reports it, and catalogs lists the READY catalogs the SQL endpoint serves, leaving out the catalogs being created or deleted: a client renders what is there and waits for the rest.&lt;br /&gt;&lt;br /&gt;&lt;sup&gt;*&lt;/sup&gt; S3 is a trademark filed by Amazon Technologies,Inc. OVHcloud's service is not sponsored by, endorsed by, or otherwise affiliated with Amazon Technologies,Inc. (Alpha version)

```sql
SELECT
catalogs,
console,
iceberg,
realm,
realm_header,
s_3,
sql
FROM ovh.public_cloud_analytics.lakehouse_connections
WHERE lakehouse_id = '{{ lakehouse_id }}' -- required
AND project_id = '{{ project_id }}' -- required unless OVH_CLOUD_PROJECT_SERVICE is set
;
```
</TabItem>
</Tabs>
