--- 
title: documents
hide_title: false
hide_table_of_contents: false
keywords:
  - documents
  - financial_document
  - ovh
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the documents resource in the ovh financial_document service using SQL"
custom_edit_url: null
image: /img/stackql-ovh-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>documents</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="documents" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="ovh.financial_document.documents" /></td></tr>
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
    <td>Unique identifier of the document, as printed on it</td>
</tr>
<tr>
    <td><CopyableCode code="currency" /></td>
    <td><code>string</code></td>
    <td>Unit every amount of the document is stated in (AUD, CAD, CZK, EUR, GBP, INR, MAD, PLN, PTS, SGD, TND, USD, XOF)</td>
</tr>
<tr>
    <td><CopyableCode code="document_type" /></td>
    <td><code>string</code></td>
    <td>Kind of document (CREDIT_CREDIT_NOTE, CREDIT_INVOICE, CREDIT_NOTE, DOWN_PAYMENT, INVOICE, PROOF_OF_PAYMENT, PROOF_OF_PAYMENT_CANCELLATION) (wire: documentType)</td>
</tr>
<tr>
    <td><CopyableCode code="issued_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the document was issued (wire: issuedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="total_price" /></td>
    <td><code>object</code></td>
    <td>Total of the document, before taxes on a document that assesses tax (wire: totalPrice)</td>
</tr>
</tbody>
</table>
</TabItem>
<TabItem value="list">

A financial document issued to a customer, whatever its kind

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
    <td>Unique identifier of the document, as printed on it</td>
</tr>
<tr>
    <td><CopyableCode code="currency" /></td>
    <td><code>string</code></td>
    <td>Unit every amount of the document is stated in (AUD, CAD, CZK, EUR, GBP, INR, MAD, PLN, PTS, SGD, TND, USD, XOF)</td>
</tr>
<tr>
    <td><CopyableCode code="document_type" /></td>
    <td><code>string</code></td>
    <td>Kind of document (CREDIT_CREDIT_NOTE, CREDIT_INVOICE, CREDIT_NOTE, DOWN_PAYMENT, INVOICE, PROOF_OF_PAYMENT, PROOF_OF_PAYMENT_CANCELLATION) (wire: documentType)</td>
</tr>
<tr>
    <td><CopyableCode code="issued_at" /></td>
    <td><code>string (date-time)</code></td>
    <td>Date the document was issued (wire: issuedAt)</td>
</tr>
<tr>
    <td><CopyableCode code="total_price" /></td>
    <td><code>object</code></td>
    <td>Total of the document, before taxes on a document that assesses tax (wire: totalPrice)</td>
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
    <td><a href="#parameter-document_id"><code>document_id</code></a></td>
    <td></td>
    <td>Answer an accounted document your account is the buyer of. Any other document answers a 404. (Beta version)</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-x_pagination_cursor"><code>x_pagination_cursor</code></a>, <a href="#parameter-x_pagination_size"><code>x_pagination_size</code></a>, <a href="#parameter-document_type"><code>document_type</code></a>, <a href="#parameter-issued_after"><code>issued_after</code></a>, <a href="#parameter-issued_before"><code>issued_before</code></a></td>
    <td>List the accounted documents your account is the buyer of, of every kind. (Beta version)</td>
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
<tr id="parameter-document_id">
    <td><CopyableCode code="document_id" /></td>
    <td><code>string</code></td>
    <td>Document ID (wire: documentId)</td>
</tr>
<tr id="parameter-document_type">
    <td><CopyableCode code="document_type" /></td>
    <td><code>string</code></td>
    <td>Keep only the documents of this kind. `INVOICE` also keeps the corrective invoices. (wire: documentType)</td>
</tr>
<tr id="parameter-issued_after">
    <td><CopyableCode code="issued_after" /></td>
    <td><code>string (date-time)</code></td>
    <td>Keep only the documents issued at this instant or after it (wire: issuedAfter)</td>
</tr>
<tr id="parameter-issued_before">
    <td><CopyableCode code="issued_before" /></td>
    <td><code>string (date-time)</code></td>
    <td>Keep only the documents issued at this instant or before it (wire: issuedBefore)</td>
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

Answer an accounted document your account is the buyer of. Any other document answers a 404. (Beta version)

```sql
SELECT
id,
currency,
document_type,
issued_at,
total_price
FROM ovh.financial_document.documents
WHERE document_id = '{{ document_id }}' -- required
;
```
</TabItem>
<TabItem value="list">

List the accounted documents your account is the buyer of, of every kind. (Beta version)

```sql
SELECT
id,
currency,
document_type,
issued_at,
total_price
FROM ovh.financial_document.documents
WHERE x_pagination_cursor = '{{ x_pagination_cursor }}'
AND x_pagination_size = '{{ x_pagination_size }}'
AND document_type = '{{ document_type }}'
AND issued_after = '{{ issued_after }}'
AND issued_before = '{{ issued_before }}'
;
```
</TabItem>
</Tabs>
