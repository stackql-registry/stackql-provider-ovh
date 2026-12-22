--- 
title: catalog_lists
hide_title: false
hide_table_of_contents: false
keywords:
  - catalog_lists
  - order
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the catalog_lists resource in the ovh order service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>catalog_lists</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="catalog_lists" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.order.catalog_lists" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

Formatted public catalog, served at /order/catalog/formatted/&#123;catalog&#125; (vps at vpsPlans, cloud at cloudPlans)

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
    <td><CopyableCode code="catalog" /></td>
    <td><code>string</code></td>
    <td>Name of the catalog, for example webHosting. It is the catalog parameter of the plan code and token routes. The catalog is served at /order/catalog/formatted/&#123;catalog&#125;, except vps and cloud, which are served at vpsPlans and cloudPlans.</td>
</tr>
<tr>
    <td><CopyableCode code="label" /></td>
    <td><code>string</code></td>
    <td>Human-readable name of the catalog (for example Web hosting)</td>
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
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td></td>
    <td>Returns the formatted public catalogs with their human-readable names. Their names are the values of the catalog parameter of /order/catalog/plancodes/list and /order/catalog/tokens/*. Each catalog is served at /order/catalog/formatted/&#123;catalog&#125;, except vps and cloud, which are served at /order/catalog/formatted/vpsPlans and /order/catalog/formatted/cloudPlans. /order/catalog/formatted/vps and /order/catalog/formatted/cloud are the deprecated catalogs of the cart.</td>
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
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

Returns the formatted public catalogs with their human-readable names. Their names are the values of the catalog parameter of /order/catalog/plancodes/list and /order/catalog/tokens/*. Each catalog is served at /order/catalog/formatted/&#123;catalog&#125;, except vps and cloud, which are served at /order/catalog/formatted/vpsPlans and /order/catalog/formatted/cloudPlans. /order/catalog/formatted/vps and /order/catalog/formatted/cloud are the deprecated catalogs of the cart.

```sql
SELECT
catalog,
label
FROM ovh.order.catalog_lists
;
```
</TabItem>
</Tabs>
