---
source: blog
url: https://schema.org","@type":"BlogPosting","headline":"Optimizing
topic: optimizing-your-customer-facing-analytics-experience-with-luzmo-and-clickhouse-clickhouse
ch_version_introduced: auto
last_updated: '2026-11-30'
chunk_index: 2
total_chunks_in_doc: 4
---

into dashboard filtering, keeping your user data strictly on your premises. Below, you’ll learn how to build an embedded analytics setup using [Luzmo](https://www.luzmo.com) for visualizations, and ClickHouse as your data infrastructure. ## Building embedded analytics with Luzmo \#

What your users want is an engaging [customer analytics experience](https://www.luzmo.com/blog/customer-analytics-experience):

- Personalized reports and dashboards that show relevant insights in a flash
- Dashboards with interactive exploring: let users filter, drill down or receive alerts when they reach a certain a threshold
- Dashboards that look nice and load fast

With the [embedded analytics platform](https://www.luzmo.com/product/embedded-analytics) of Luzmo, you can inject all of the above functionality into your platform with one snippet of code. You won’t need to develop a single chart: non\-technical colleagues can completely manage the creation of dashboards using Luzmo’s drag\-and\-drop UI.

![Luzmo_1.png](/_next/image?url=%2Fuploads%2FLuzmo_1_8b48882836.png&w=2048&q=75)

As a developer, you’ll be more interested in Luzmo’s powerful API. By using the [embedding libraries](https://developer.luzmo.com/#embedding), you can plug Luzmo’s analytics straight into your platform, while re\-using any authentication or business logic you’ve already built inside your software. This will considerably speed up your development cycle, while retaining full control over your analytics feature set.
To get up and running, all you need to do is create a dashboard in Luzmo, make a server\-side request to our API to generate an authorization token (or SSO token), and embed the code snippet below into your application. [This article](https://css-tricks.com/embedded-analytics-made-simple-with-cumul-io-integrations) will take you through a step\-by\-step guide!

```
1<luzmo-dashboard
2  appServer="< Luzmo App server, defaults to https://app.luzmo.com >"
3  apiHost="< Luzmo API server, defaults to https://api.luzmo.com >"
4  authKey="< SSO authorization key >"
5  authToken="< SSO authorization token >"
6  dashboardId="< dashboard id you want to embed >"
7  dashboardSlug="< instead of dashboardId: a dashboard slug as specified in the Integration. >"
8></luzmo-dashboard>
```
Copy command
Below is a basic diagram of how the embedding process works:

![Luzmo2.png](/_next/image?url=%2Fuploads%2FLuzmo2_26704ae8af.png&w=2048&q=75)

As a developer, you can [use the SSO token](https://academy.luzmo.com/course/bf528f25-2e7b-4544-8255-e08da35a0eb6) to set as many additional rules as you want for every user or user group. For example, customize the styling of your dashboards, show different statistics depending on the user role, adapt the language or timezone, etc. All with just a few lines of additional code.

## Using ClickHouse as a data infrastructure for embedded analytics \#
