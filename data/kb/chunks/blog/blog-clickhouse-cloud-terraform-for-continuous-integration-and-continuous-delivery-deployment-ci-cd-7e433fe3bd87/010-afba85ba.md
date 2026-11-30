---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Using
topic: using-clickhouse-cloud-and-terraform-for-ci-cd-clickhouse
ch_version_introduced: '0.0'
last_updated: '2026-11-30'
chunk_index: 10
total_chunks_in_doc: 13
---

to assist with later debugging and allow our service to be available from anywhere \- the ephemeral nature means the security risk is low. The following `main.tf` file is stored in the [root directory of the `clickhouse-go` client](https://github.com/ClickHouse/clickhouse-go/blob/main/main.tf).

```
1terraform {
2  required_providers {
3	clickhouse = {
4  	source = "ClickHouse/clickhouse"
5  	version = "0.0.2"
6	}
7  }
8}
9
10variable "organization_id" {
11  type = string
12}
13
14variable "token_key" {
15  type = string
16}
17
18variable "token_secret" {
19  type = string
20}
21
22variable "service_name" {
23  type = string
24}
25
26variable "service_password" {
27  type = string
28}
29
30provider clickhouse {
31  environment 	= "production"
32  organization_id = var.organization_id
33  token_key   	= var.token_key
34  token_secret	= var.token_secret
35}
36
37resource "clickhouse_service" "service" {
38  name       	= var.service_name
39  cloud_provider = "aws"
40  region     	= "us-east-2"
41  tier       	= "development"
42  idle_scaling   = true
43  password  = var.service_password
44
45  ip_access = [
46	{
47    	source  	= "0.0.0.0/0"
48    	description = "Anywhere"
49	}
50  ]
51}
52
53output "CLICKHOUSE_HOST" {
54  value = clickhouse_service.service.endpoints.0.host
55}
56
57output "SERVICE_ID" {
58  value = clickhouse_service.service.id
59}
```
Copy command
Terraform supports specifying variable values through environment variables prefixed with `TF_VAR_`. For example, to populate the organization id, we simply need to set `TF_VAR_organization_id`.

Similar to our previous workflow, the values of these environment variables can be populated with [Github encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets). In our case, we create these at an organizational level so they can be shared across clients and services created in the same ClickHouse Cloud account for simple administration.

![repo_secrets.png](/_next/image?url=%2Fuploads%2Frepo_secrets_7d10bed607.png&w=2048&q=75)

Note: we don’t have a value here for the service name. As well as not being sensitive, we want to make sure these are unique for the test run, so we can identify the origin and creation time of the service.

To make Terraform available on the runner, we use the [`hashicorp/setup-terraform`](https://github.com/hashicorp/setup-terraform) action. This installs Terraform on the Github actions CLI runner and exposes its CLI so we can make calls like we would from a terminal.

Our final workflow is shown below:
