author: Clever Anjos
id: creating-a-trusted-data-foundation-for-ai-with-qlik-and-snowflake
language: en
summary: Build a trusted data foundation for AI on Snowflake. Replicate data with Qlik Talend Cloud CDC, transform it in Snowflake, package and score it as a data product, and query it from Snowflake CoWork through the Qlik MCP server, which also builds a Qlik dashboard.
categories: snowflake-site:taxonomy/solution-center/certification/quickstart, snowflake-site:taxonomy/solution-center/certification/partner-solution, snowflake-site:taxonomy/product/data-engineering, snowflake-site:taxonomy/product/ai, snowflake-site:taxonomy/product/analytics
environments: web
status: Published
feedback link: https://github.com/Snowflake-Labs/sfguides/issues
fork repo link: https://github.com/Qlik-PE/snowflake-examples

# Creating a Trusted Data Foundation for AI with Qlik and Snowflake
<!-- ------------------------ -->
## Overview

*About 3 minutes. Total lab time: 45 minutes.*

AI agents are only as good as the data behind them. In this virtual hands-on lab you build that foundation on Snowflake with Qlik, and then put an agent on top of it.

You will replicate a sales database into Snowflake with change data capture (CDC) and transform it with SQL that runs in your warehouse. Then you check its quality with a Qlik Trust Score and package it as a documented data product. Finally, you ask questions about that data product in plain English from Snowflake CoWork, which reaches Qlik through the Qlik MCP server, and have the agent build a Qlik dashboard for you.

![What you'll build: a trusted data foundation for AI](assets/architecture.png)

The numbers in the diagram match the lab sections:

1. **Connect.** Qlik Talend Cloud connects to the MySQL sales source and to your Snowflake database with a key-pair service user.
2. **Land with CDC and monitor.** The Landing task copies the full load and then streams changes. The Storage task applies them to current and history views in Snowflake. You follow both in the task monitor.
3. **Transform.** A SQL transformation builds `ORDER_LINES` in Snowflake.
4. **Package and score a data product.** You group `ORDER_LINES` into the `VHOL Sales <your initials>` data product with documentation and a key contact, and Qlik computes its Trust Score.
5. **Ask in CoWork.** A Cortex Agent in Snowflake CoWork calls the Qlik MCP server over OAuth to read the data product, its Trust Score, freshness, and lineage.
6. **Build a dashboard from CoWork.** You ask the agent to create a Qlik analytics app on `ORDER_LINES`, and it builds the master measures, sheet, and charts through the Qlik MCP server.

Every Qlik task generates SQL that runs in your Snowflake warehouse, so the data stays in Snowflake. The dashed box marks what the instructor pre-creates for you.

### Prerequisites
- Basic familiarity with SQL and Snowsight.
- The Snowflake account and Qlik Cloud tenant your instructor gives you. The Snowflake role, service user, warehouse, and Qlik MCP objects are already set up for you.

### What You'll Need During the Lab
Your instructor provides these at the start of the workshop:
- Snowflake account identifier, your Snowsight login, and your role and warehouse names.
- Your Snowflake database name.
- The source database connection details (a cloud MySQL sales database with sample orders data).
- Your Qlik Cloud tenant URL and login, for example `https://your-tenant.us.qlikcloud.com`.

<!-- OPEN ITEM: final source host, port, database and read-only credentials; confirm MySQL vs PostgreSQL -->

### What You'll Learn
- How to connect Qlik Talend Cloud to Snowflake with key-pair authentication.
- How to onboard data into Snowflake with Qlik Talend Cloud using CDC.
- How to follow the full load and CDC changes in the task monitor.
- How to add a pushdown SQL transformation to a Qlik pipeline.
- How to check data quality with a Qlik Trust Score.
- How to package transformed datasets as a documented Qlik data product.
- How to query a trusted Qlik data product in natural language from Snowflake CoWork through the Qlik MCP server.
- How to have an AI agent in Snowflake CoWork build a Qlik dashboard through the Qlik MCP server.

### What You'll Build
- A running Qlik Talend Cloud pipeline that keeps Snowflake tables in sync with a source database.
- A scored `ORDER_LINES` dataset in Snowflake.
- A `VHOL Sales <your initials>` data product built on the transformation layer, with documentation, a key contact, and a Trust Score.
- A conversation in Snowflake CoWork that reads the data product, its Trust Score, freshness, and lineage through the Qlik MCP server.
- A `VHOL Sales Dashboard <your initials>` Qlik analytics app with master measures, KPIs, charts, and filters, built by the agent from one prompt.

<!-- ------------------------ -->
## Check Your Snowflake Environment

*About 2 minutes.*

Your instructor has already created your role, service user, and warehouse. In this section you confirm you can reach them.

1. Log in to Snowsight with the credentials your instructor gave you.
<!-- SCREENSHOT: Snowsight login (assets/snowsight-login.png) -->

2. Click your user name in the bottom left, select **Switch Role**, and select the role your instructor gave you.
<!-- SCREENSHOT: Switch role (assets/switch-role.png) -->

3. In the navigation menu, select **Projects** > **Workspaces**, then select **+ Add New** > **SQL File**.

4. Run the following. Replace the placeholders with the values your instructor gave you.

```sql
USE ROLE <your_role>;
USE WAREHOUSE <your_warehouse>;
USE DATABASE <your_database>;
SHOW GRANTS TO ROLE <your_role>;
```

> **TIP:** Qlik Talend Cloud creates its own schemas for landing, storage, and transforms inside your database. Your role already has the privileges it needs to do that.

<!-- ------------------------ -->
## Set Up Qlik Cloud and Connect to Snowflake

*About 5 minutes.*

Your instructor has already created both connections for you in your lab space: a MySQL source connection to the sales database, and a Snowflake target connection that signs in with your key-pair service user. In this section you only check that they are there. If you want to create the connections yourself, for example on your own trial tenant, follow [Appendix: Create the Connections](#appendix-create-the-connections).

1. Log in to your Qlik Cloud tenant. If you are on the Analytics home page, open the launcher menu (the grid icon) and select **Data Integration** > **Home**.

   ![Qlik Talend Data Integration home](assets/qlik-di-home.png)

2. Select **Connections** in the left menu. Use the **Spaces** filter to show the data space your instructor assigned to you.
<!-- OPEN ITEM: confirm space naming convention used by the lab platform -->

3. Check that the list shows a `MySQL` connection and a `Snowflake_Target` connection, then continue to the next section.

   ![Connections list with the MySQL and Snowflake_Target connections](assets/connections-list.png)

<!-- ------------------------ -->
## Land Data into Snowflake with Qlik Talend Cloud (CDC)

*About 10 minutes.*

In this step you create a pipeline project. Onboarding a source creates two tasks. The Landing task copies the full load and then keeps streaming changes from the source logs. The Storage task applies those changes to read-optimized tables and views in Snowflake, using SQL that Qlik pushes down to your warehouse.

1. Go to **Data Integration** > **Pipeline projects** and click **Create new** > **Pipeline project**.

2. Fill in the project settings:
   - Name: `VHOL_Sales_<your initials>`
   - Space: your lab space
   - Use case: **Data pipeline**
   - Data platform: **Snowflake**, connection `Snowflake_Target`
   - Click **Create**.

   ![New project dialog with Snowflake as the data platform](assets/create-project.png)

3. In the project, click **Create** > **Onboard data**. The onboarding wizard opens.

4. On the **General** page, keep the default task name (or enter your own) and click **Next**.

5. On the **Select source connection** page, select `MySQL` and click **Next**.

   ![Select source connection page with the MySQL connection](assets/onboard-select-connection.png)

   > **TIP:** If the `MySQL` connection is not listed, open the **Spaces** filter and unselect any space that is checked. The list then shows the connections from all spaces you can access.

6. On the **Select datasets** page, select the `QTC_SRC` schema and keep **Tables (CDC supported)** checked. Click **Search**, select all 6 tables (`CUSTOMER`, `LINEITEM`, `NATION`, `ORDERS`, `PART` and `SUPPLIER`), click **Add selected datasets**, then click **Next**.

   ![Select datasets page with the six tables selected](assets/onboard-data-wizard.png)

7. On the **Settings** page, select **Change data capture (CDC)** as the update method, then click **Next**.

   ![Settings page with Change data capture selected](assets/onboard-settings-cdc.png)

8. Keep the defaults, review the pipeline on the **Summary** page, and click **Create**. Qlik creates the Landing task and the Storage task.

9. On the project canvas, double-click the Landing task to open it (or use the `⋮` menu to **Open**), then click **Prepare** at the top of the task window.

   ![Landing task menu with the Prepare option](assets/preparing.png)

   Preparing a task gets it ready to run. Qlik:
   - checks that the task design is valid
   - creates or alters the physical tables and views in Snowflake to match the design
   - generates the SQL code the task runs
   - creates or updates the catalog entries for the task's output datasets

   See [Storing datasets](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Storage/generating-datasets.htm) in the Qlik Help for the full list.

   Follow the progress under **Preparation progress** at the bottom of the screen. When the status shows **Ready to run**, click **Run**.

   ![Landing task ready to run](assets/run-landing.png)

10. Go back to the project canvas, double-click the Storage task to open it, then click **Prepare** at the top of the task window. When the status shows **Ready to run**, click **Run**.

   The Storage task reads the data that the Landing task wrote to the landing area and turns it into ready-to-use datasets in Snowflake:
   - It uses the same mode as the Landing task. Here that is full load followed by CDC, so it first loads the full copy and then applies each new batch of changes.
   - It keeps the physical tables (current data, and the change records still to be applied) in an internal schema named after the task with `_internal` added. It exposes views on them in the task schema, which is the schema you query.
   - With history turned on, it keeps type 2 change history, so you can see what a row looked like at an earlier point in time through the history views.
 
   See [Storing datasets](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Storage/generating-datasets.htm) and [Dataset architecture in a cloud data warehouse](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Storage/dataset-tables.htm).

### Monitor the Full Load and the Changes

Every data task has a monitor that shows its status and progress while it runs. Use it to watch the full load finish and the CDC changes arrive.

1. Open the Landing task. From the drop-down menu in the top left of the data task window, select **Monitor**.

2. Open the **Full load** tab. It shows **Total datasets** and **Datasets in error**, and a bar chart that counts datasets by status: Queued, Loading, Completed, and Error. Click a segment to filter the datasets table. Wait until all 6 datasets show **Completed**, and check the **Records** column for each one.
![Full load tab with all six datasets completed](assets/full-load-monitor.png)

3. When the full load is done, the task switches to CDC. Open the **Change processing** tab. The widgets at the top show:
   - **Total latency:** time from a change in the source until it is available in the landing area.
   - **Total throughput:** how fast change records are loaded, in KB per second.
   - **Total incoming changes:** changes waiting to be processed.
   - **Total applied changes:** changes already applied, split into inserts, updates, and deletes.

> **TIP:** A background job on the source database keeps inserting, updating, and deleting rows in the source tables while you work. Keep the **Change processing** tab open. Within a few minutes, the **Inserts**, **Updates**, and **Deletes** counts go up for the affected tables, such as `ORDERS`, `LINEITEM`, and `PART`, and each table shows a new **Last processed** time.

![Change processing tab showing applied inserts, updates and deletes](assets/change-processing-monitor.png)

4. Open the **Info** tab. It shows the time up to which source changes are available in the landing area.

5. Go back to the project, open the Storage task, and select **Monitor** again. Open the **Batch** tab to see each batch of changes applied to Snowflake, with its own incoming and applied changes. **Data task is updated to** shows the time up to which the storage datasets are current.

6. Optional: select the `ORDERS` dataset and click **Monitor details**. You see the commands Qlik ran in Snowflake for each step, and you can click one to read the full SQL statement.

> **TIP:** To watch all your tasks in one place, go to **Data Integration** > **Monitor views** and open the **All tasks** view. Click the **Running** or **Attention required!** KPIs to filter the list.

### Check the Data in Snowflake (Optional)

Back in Snowsight, browse your database. You should see the landing and storage schemas Qlik created, with tables and views such as the current and changes views for each table.

```sql
SHOW SCHEMAS IN DATABASE <your_database>;
```

<!-- ------------------------ -->
## Transform the Data

*About 5 minutes.*

Now you add a transformation that joins the source tables into one dataset. Qlik generates the SQL and runs it in Snowflake, so the data never leaves your warehouse.

A Transform task gives you three ways to define a transformation. You can combine them in the same task:

- **Dataset transformations (no code).** Row-level changes made directly on a dataset, such as filtering rows to a subset or adding columns defined by expressions. You can also create global rules that transform many datasets at once.
- **Transformation flows (visual).** A flow designer where you chain sources, processors (for example Join, Aggregate, Filter, Cleanse) and targets on a canvas. Qlik compiles each flow into a single SQL statement per target.
- **SQL transformations (code).** A SQL `SELECT` query that defines the output dataset. It suits complex joins and calculated columns, and the SQL assistant can generate the query from a text prompt.

Each output can be **Materialized** (tables and views) or **Non-materialized** (views that transform on the fly). 

In this lab you use a SQL transformation to join the six TPC-H tables into a single `ORDER_LINES` dataset. For more, see [Transforming data](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Transformation/Transformations.htm).

1. On the project canvas, click **⋮** on the Storage task and select **Transform data**. Name the task `Transform_Sales` and click **Create**.

2. Open the Transform task. On the **Source datasets** list, click **Select all (6)** so that all six datasets (`CUSTOMER`, `LINEITEM`, `NATION`, `ORDERS`, `PART` and `SUPPLIER`) are checked. Do this before you add the SQL transformation, because the query can only read the datasets you select here.

   ![Source datasets list with Select all and the Add SQL transformation option](assets/transform-select-sources.png)

   Then click **Add SQL transformation**, name it `ORDER_LINES`, click **Add**, and paste this query. The `${...}` placeholders refer to pipeline datasets, so the code does not hard-code Snowflake table names.

```sql
SELECT
    o.O_ORDERKEY,
    o.O_ORDERDATE,
    o.O_ORDERSTATUS,
    o.O_TOTALPRICE,
    l.L_LINENUMBER,
    l.L_QUANTITY,
    l.L_EXTENDEDPRICE,
    l.L_DISCOUNT,
    l.L_EXTENDEDPRICE * (1 - l.L_DISCOUNT) AS NET_SALES,
    c.C_CUSTKEY,
    c.C_NAME      AS CUSTOMER_NAME,
    c.C_MKTSEGMENT,
    c.C_ACCTBAL   AS CUSTOMER_ACCTBAL,
    cn.N_NAME     AS CUSTOMER_NATION,
    p.P_PARTKEY,
    p.P_NAME      AS PART_NAME,
    p.P_TYPE,
    p.P_RETAILPRICE,
    s.S_SUPPKEY,
    s.S_NAME      AS SUPPLIER_NAME,
    s.S_ACCTBAL   AS SUPPLIER_ACCTBAL,
    sn.N_NAME     AS SUPPLIER_NATION
FROM ${LINEITEM} l
JOIN      ${ORDERS}   o  ON o.O_ORDERKEY   = l.L_ORDERKEY
JOIN      ${CUSTOMER} c  ON c.C_CUSTKEY    = o.O_CUSTKEY
LEFT JOIN ${NATION}   cn ON cn.N_NATIONKEY = c.C_NATIONKEY
JOIN      ${PART}     p  ON p.P_PARTKEY    = l.L_PARTKEY
JOIN      ${SUPPLIER} s  ON s.S_SUPPKEY    = l.L_SUPPKEY
LEFT JOIN ${NATION}   sn ON sn.N_NATIONKEY = s.S_NATIONKEY
```
<!-- OPEN ITEM: confirm the landed dataset names and column case for the TPC-H tables, so the ${...} placeholders and the column names resolve -->

> **IMPORTANT:** Snowflake converts unquoted names to upper case. The columns here are upper case, so you can write them without quotes in your own SQL against these tables.

3. Click **Run query** to check the SQL. A valid query shows **Valid SQL transformation** at the top of the editor. In the results, check that the `NET_SALES` column is there, because the dashboard at the end of the lab depends on it. If you see an error, check that all six source datasets are selected.

   ![SQL editor with the Run query button](assets/transform-run-query.png)

4. Open the **Metadata** tab, set `O_ORDERKEY` and `L_LINENUMBER` as the key, then click **Suggest and validate keys** to confirm they are unique and not null. Snowflake does not enforce primary keys, so this check is the only guard against duplicate rows. Click **Save and close**.

   ![Metadata tab with the two key columns selected](assets/transform-keys.png)

5. Open the task **Settings** and choose **Materialized (Tables and Views)**. Make sure **Publish to catalog** is checked, then click **OK**.

   ![Transform settings with materialization and catalog publishing](assets/transform-settings.png)

   - **Materialized (Tables and Views)** means the Transform task creates physical tables and fills them each time the task runs. The other choice, **Non-materialized (Views only)**, creates views only, so the task has no data to load. This setting belongs to the Qlik task and is not the same thing as a Snowflake materialized view, which Snowflake refreshes in the background. Here Qlik writes the tables and reloads them. See [Transforming data](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Transformation/Transformations.htm).
   - **Publish to catalog** publishes the output dataset to the Qlik catalog the next time you prepare the task. Keep it checked: the data product and the Trust Score both work on catalog datasets, so an unpublished `ORDER_LINES` would not show up there. See [Data pipeline project settings](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Introduction/Data-project-settings.htm).

6. Click **Prepare**, then **Run**. When the run completes, click **Project** to return to the canvas.

   ![Transform task ready to prepare](assets/transform-run.png)

<!-- ------------------------ -->
## Package the Data as a Data Product

*About 6 minutes.*

A data product groups trusted datasets from the same domain and packages them with documentation, so other people and AI agents can find and use them. In this section you build one on top of the transformation layer.

1. From the launcher menu, select **Data products**, then click **Create new**. The **New data product** dialog opens.

2. Fill in the dialog:
   - Name: `VHOL Sales <your initials>`
   - Space: your lab space
   - Description: `Order lines with net sales, kept in sync from the sales database by CDC.`
   - Tags: `vhol`, `sales`
   - Select the **Open data product** check box.
   - Click **Continue**.

   ![New data product dialog with name, space, description and tags filled in](assets/new-data-product.png)

3. The data product is empty for now. Click **Edit**. Use **Next** and **Previous** to move through the configuration pages:
   - **General:** keep the values you entered.
   - **Datasets:** click **Add datasets**, select `ORDER_LINES` from your `Transform_Sales` task, and click **Confirm**.
   - **Documentation:** in **Read me**, add a line on how to use the data, for example `One row per order line. Use NET_SALES for revenue after discount.`
   - **Glossaries** and **API endpoints:** skip these pages.
     - **Glossaries** attach business glossaries to the data product, so consumers see standard business definitions for its terms. See [Adding business glossaries to a data product](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/DataProducts/Adding-business-glossaries.htm).
     - **API endpoints** expose selected datasets through OData-compliant APIs, so other tools can query and filter the data. They become active when the data product is activated on the marketplace. See [Consuming data products through APIs](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/DataProducts/Consuming-data-products-through-apis.htm).
   - **Key contacts:** click **Add** and add yourself.

   ![Edit data product dialog, Datasets page with ORDER_LINES added](assets/data-product-datasets.png)

4. Click **Save**.

5. Open the **Overview** tab of the data product. It shows the overall Qlik Trust Score and a list of its datasets, each with its own Trust Score and freshness. If you see "Quality has not been computed for any of the datasets in this data product", click **Refresh quality** and wait for the computation to finish.

   ![Data product overview with the Qlik Trust Score and the ORDER_LINES dataset](assets/data-product-overview.png)

### Understand the Qlik Trust Score

The Trust Score answers one question: how much can you trust this dataset? Qlik combines several quality metrics into one number, shown as a percentage or a score out of 5. A data product's score is the average of the scores of all its datasets.

The score is built from seven dimensions:

| Dimension | What it measures |
|---|---|
| Validity | The share of valid values in the sample, based on data types, semantic types and validation rules. Empty values don't count as valid. |
| Completeness | How many values in the sample are empty or null. |
| Discoverability | How well the dataset is documented (descriptions and tags on the dataset and its fields), and whether it belongs to an activated data product. |
| Usage | How much the dataset is used by apps, data preparations and data flows, and how often those are viewed. |
| Timeliness | How fresh the data is compared with a freshness threshold you set. |
| Accuracy | The results of validation rules in the Accuracy category, weighted by severity. |
| Diversity | How evenly values are distributed across fields and rows. |

Validity and Completeness are always on. A tenant admin can turn the other dimensions on or off and change their weights under **Qlik Talend Data Integration** > **Data quality** > **Qlik Trust score™**. A dimension with no score usually needs setup: Usage needs usage metrics turned on, Accuracy needs validation rules, and Timeliness needs a freshness threshold.

The score is computed from a sample of the data. With pushdown in Snowflake, Qlik takes a random sample and runs the work in your warehouse. See [Qlik Trust Score](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Marketplace/Qlik-Trust-score.htm) and [Assessing data quality](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Marketplace/Data-quality-and-data-discovery.htm).

### Explore the Trust Score

Back on the data product, look at where the score comes from.

6. In the dataset list, click **...** next to `ORDER_LINES` and select **Qlik Trust Score™ history**. Each event shows when the score changed, what caused it and which dimensions moved.

7. Open the **Data quality** tab. It breaks the data product score down by dimension and shows which datasets raised or lowered it.

8. (Optional) Improve the score: go back to the `ORDER_LINES` dataset and add a description and tags to a few fields, such as `NET_SALES` and `CUSTOMER_NATION`. Click **Refresh** on the dataset **Overview**. Discoverability goes up, and the change shows in the history. If you skip this step, Discoverability stays low, as in the CoWork screenshot in the next section.
<!-- OPEN ITEM: confirm the UI path for editing field descriptions and tags on a catalog dataset. -->

This is the score the agent reads with `qlik_get_dataset_trust_score` in the next section.

> **TIP:** To share a data product across your organization, you activate it to the Data marketplace, which publishes a read-only copy in a managed space. That needs a publish role on the managed space, so we skip it in this lab. You can also add a semantic model with relationships, measures, and dimensions from the **Semantic model** tab.

<!-- ------------------------ -->
## Ask Questions from Snowflake CoWork with the Qlik MCP Server

*About 8 minutes.*

The Qlik MCP server exposes Qlik Cloud tools, such as searching data products and datasets and reading their documentation, Trust Score, and lineage, through the Model Context Protocol. Snowflake CoWork connects to it as an external MCP connector, authenticated with OAuth, and the agent acts with your own Qlik permissions.

### Step 1: What Your Instructor Has Set Up

Your instructor has already prepared both sides of the connection, so there is nothing to run in this step:

- **In Qlik Cloud:** your role has the **Qlik MCP** permission set to **Allowed** (under **Features and actions** > **Agentic AI**), and an OAuth client for Snowflake exists with the scopes `user_default`, `mcp:execute`, and `offline_access`. The instructor has also made the first connection from Snowflake, which a tenant administrator has to do once for each new MCP client.
- **In Snowflake:** an API integration holds that OAuth client, an external MCP server points at `https://<tenant>/api/ai/mcp`, and a Cortex Agent named `QLIK_SALES_AGENT` uses the Qlik tools. Your role has `USAGE` on the MCP server, so you can see the server and the agent in Snowflake CoWork.

<!-- OPEN ITEM: confirm final agent name and that it is added to the CoWork object for every attendee role, with USAGE ON MCP SERVER granted to each -->

> **TIP:** Running this lab on your own trial tenant? A tenant administrator has to allow Qlik MCP and create the OAuth client first. See [Adding Qlik MCP to Snowflake CoWork](https://community.qlik.com/t5/Official-Support-Articles/Adding-Qlik-MCP-to-Snowflake-CoWork/ta-p/2550188) for the steps.

### Step 2: Connect in Snowflake CoWork

1. Open Snowflake CoWork at `https://ai.snowflake.com/<orgname>/<accountname>` and sign in. Set your role and warehouse to the ones your instructor gave you. If a **Get started with Snowflake CoWork** window opens, click **Get started**.
2. In the left menu, click **Capabilities** and open the **MCP Connectors** tab.
3. Click **Connect** next to the **Qlik MCP server** for your tenant.

   ![Capabilities page, MCP Connectors tab, with the Qlik MCP server and the Connect button](assets/cowork-connectors.png)

4. Sign in to Qlik Cloud if asked. The **Authorize app** page lists what the client asks for: full access to your account and content, use of the Qlik MCP server, and access while you are offline. These are the scopes `user_default`, `mcp:execute`, and `offline_access`. Click **Approve**.

   ![Qlik Cloud Authorize app page with the data sharing notice and the Approve button](assets/qlik-mcp-authorize.png)

   > **IMPORTANT:** When you click **Approve**, Qlik Cloud shares the content you can access with the AI system that called it. Use only the lab data.

5. Back on **MCP Connectors**, the button next to the Qlik MCP server now shows **Disconnect**. That means you are connected.

   ![MCP Connectors tab after connecting, with the Disconnect button](assets/cowork-connected.png)

### Step 3: Ask Questions

Click **New chat**. Click **+** in the prompt box and select the agent your instructor created. The agent's name appears in the prompt box. Try the prompts below in order. Expand **Used N tools** under each answer to see which Qlik MCP tools the agent called.

![New chat with the Qlik agent selected in the prompt box](assets/cowork-select-agent.png)


| Prompt | Qlik MCP tools you should see |
|---|---|
| Find my VHOL Sales <your initials> data product. What datasets does it contain? | `qlik_search`, `qlik_get_data_product` |
| How should I use this data, and who is the contact? | `qlik_get_data_product_documentation` |
| What columns does ORDER_LINES have? | `qlik_get_dataset_schema` |
| Can I trust this data? | `qlik_get_dataset_trust_score` |
| How fresh is it? | `qlik_get_dataset_freshness` |
| Show me 10 sample rows with the highest NET_SALES. | `qlik_get_dataset_sample` |
| (Optional) Where does the ORDER_LINES data come from? | `qlik_get_lineage` |

![CoWork answer that breaks down the Trust Score of ORDER_LINES by dimension](assets/cowork-answer.png)

The agent can explain the score dimension by dimension. In this example Discoverability is 0 because the optional step 8 was skipped. If you added field descriptions and tags, your score is higher. Compare the Trust Score and the documentation the agent reports with what you saw in the data product. They match, because the agent reads the same governed metadata you just created.

> **TIP:** New Qlik MCP tools appear in a client only after you re-authenticate. If a tool is missing, disconnect and reconnect the Qlik MCP connector in CoWork.

<!-- ------------------------ -->
## Build a Dashboard from Snowflake CoWork

*About 5 minutes.*

So far the agent has read from Qlik. The Qlik MCP server also has tools that build analytics content, so in this last step you ask the agent to create a Qlik dashboard on `ORDER_LINES` for you. The agent creates the app, loads the data, defines governed master measures, and lays out the sheet, all with your Qlik permissions.

1. In the same CoWork chat with `QLIK_SALES_AGENT`, paste this prompt. Replace `<your initials>` first, in both places.

```text
Create a Qlik analytics app called "VHOL Sales Dashboard <your initials>" in my personal space.
Load the ORDER_LINES dataset from my VHOL Sales <your initials> data product.
Create master measures Net Sales = Sum(NET_SALES) and Orders = Count(DISTINCT O_ORDERKEY).
Then add a sheet called "Sales Overview" with:
- KPIs for Net Sales and Orders
- a bar chart of Net Sales by CUSTOMER_NATION
- a table of the top 10 PART_NAME by Net Sales
- a filter pane for CUSTOMER_NATION and O_ORDERDATE
When you are done, give me the link to the app.
```

2. Watch the tool trace. The agent should call the tools below, roughly in this order. It may take a minute, because the reload runs a query against your Snowflake warehouse.

| What the agent does | Qlik MCP tools you should see |
|---|---|
| Finds the dataset and gets a ready-made load statement | `qlik_search`, `qlik_get_dataset_script` |
| Creates the app in your space | `qlik_create_app` |
| Writes the load script and reloads the app | `qlik_update_script`, `qlik_start_app_reload` |
| Defines the governed KPIs | `qlik_create_measure` |
| Creates the sheet and adds the visualizations | `qlik_create_sheet`, `qlik_add_chart`, `qlik_add_filter` |

   Between tool calls the agent writes short notes on what it is doing, such as looking up the analytics connection that the load script needs. If something is unclear, it stops and asks you to choose. Answer and click **Submit**. The prompt asks for your personal space because a data space may not accept apps.

   ![CoWork tool trace while the agent builds the app](assets/cowork-builds-dashboard.png)
<!-- OPEN ITEM: confirm that qlik_get_dataset_script returns a working Snowflake load statement for a Transform task dataset, and which data connection the app uses (the pipeline's Snowflake connection or a separate analytics connection) -->

3. Open the link the agent returns. Check that the **Sales Overview** sheet has the two KPIs, the bar chart, the top 10 table, and the filter pane.

4. In the filter pane, select **GERMANY** in `CUSTOMER_NATION`. Every chart updates, and the KPIs show Net Sales and Orders for Germany only.

   ![Sales Overview sheet filtered on GERMANY, with the Net Sales and Orders KPIs, the bar chart and the top 10 parts table](assets/dashboard-built-by-agent.png)

5. Back in CoWork, ask: `What are Net Sales for GERMANY in my VHOL Sales Dashboard <your initials>?` The agent reads the answer from the master measure it just created, so it matches the KPI on the sheet.

> **TIP:** If the agent skips a chart or picks a different layout, ask it to fix it in plain English, for example `Sort the bar chart by Net Sales, highest first`. Each request is a new set of MCP tool calls against the same app.

> **IMPORTANT:** Creating an app needs permission to create content in your space. In the workshop tenant your role already allows this.

> **TIP:** If the agent says `ORDER_LINES` has no `NET_SALES` column, the Transform task was prepared before the column was added to the SQL. Don't let it fall back to `L_EXTENDEDPRICE`, which is the price before discount. Fix the SQL transformation (see step 3 of [Transform the Data](#transform-the-data)), then prepare and run the task again.

<!-- ------------------------ -->
## Conclusion and Resources

*About 1 minute.*

You built one governed path from an operational database to an AI conversation and back to a dashboard. Qlik Talend Cloud replicated and transformed the data in Snowflake and scored its quality, and you packaged the result as a documented data product. Snowflake CoWork then used that data product through the Qlik MCP server and built a Qlik dashboard on it, with your permissions applied in both Snowflake and Qlik.

### What You Learned
- How to connect Qlik Talend Cloud to Snowflake with key-pair authentication.
- How to onboard data with CDC, follow the changes in the monitor, and transform the data with pushdown SQL.
- How to check data quality with a Qlik Trust Score.
- How to package transformed datasets as a Qlik data product.
- How to use the Qlik MCP server from Snowflake CoWork to answer questions and to build a Qlik dashboard.

### Related Resources
- [Qlik MCP server documentation](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikMCP/Qlik-MCP-server.htm)
- [Qlik MCP tools](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikMCP/Qlik-MCP-server-tools.htm)
- [Adding Qlik MCP to Snowflake CoWork (Qlik Support)](https://community.qlik.com/t5/Official-Support-Articles/Adding-Qlik-MCP-to-Snowflake-CoWork/ta-p/2550188)
- [Snowflake MCP Connectors](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp-connectors)
- [Snowflake CoWork overview](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork)
- [Monitoring an individual data task (Qlik Cloud Help)](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Introduction/Monitoring-data-tasks.htm)
- [Creating data products (Qlik Cloud Help)](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/DataProducts/Creating-data-products.htm)
- [Activating data products to the data marketplace](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Marketplace/Consuming-in-data-marketplace.htm)
- [Onboarding data to a data warehouse (Qlik Talend Cloud)](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Onboarding/Onboarding-data.htm)
- [Transforming data (Qlik Cloud Help)](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Transformation/Transformations.htm)
- [Snowflake target connection for Qlik Talend Cloud](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/TargetConnections/snowflake-target.htm)
- [Qlik-PE snowflake-examples on GitHub](https://github.com/Qlik-PE/snowflake-examples)

<!-- ------------------------ -->
## Appendix: Create the Connections

Use this appendix only if your instructor did not create the connections for you, or if you run the lab on your own tenant. These steps are based on the Qlik Cloud Help pages for [spaces and connections](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Introduction/Settingup-spaces-connections.htm), the [MySQL source connector](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/SourcesConnections/MySQL/MySQL-source.htm), and the [Snowflake target connector](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/TargetConnections/snowflake-target.htm). Check them for the full list of options.

### Choose or Create a Data Space

Data spaces hold your pipeline projects and connections. Every tenant has a shared space named `Default_Data_Space`. To keep your lab work separate, create your own space from the **Create data space** tile on **Data Integration** > **Home** and name it `VHOL_<your initials>`. You need to be a tenant admin, a data admin, or have the space creator role. See [Managing spaces](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/DataSpaces/manage-data-space.htm) for details.

### Create the MySQL Source Connection

Before you start, the source database must be ready for CDC: binary logging turned on with `binlog_format=row` and `binlog_row_image=full`, and a database user with the permissions Qlik needs. See the [MySQL source prerequisites](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/SourcesConnections/MySQL/prereq-mysql-source.htm). The lab's sales database is already set up this way.

1. Go to **Connections** and click **Create new** > **Connection**.
2. Under **Add connection to space**, select your lab space.

   ![Create connection dialog with the space picker](assets/create-connection.png)

3. Search for `MySQL` and select the **MySQL** connector whose type is **Source**.
4. Fill in the form:
   - **Data gateway:** **None**, unless the database is reachable only through a Data Movement gateway.
   - **Cloud provider:** **None** for a self-managed database, or **Amazon Aurora**, **Amazon RDS**, **Google Cloud** or **Microsoft Azure** for a managed one.
   - **Server** and **Port:** from your instructor. The default port is `3306`.
   - **User name** and **Password:** the read-only database user from your instructor.
   - **Name:** `MySQL`
5. Click **Test connection**, then **Create**.

   ![MySQL source connection form](assets/mysql-connection.png)
<!-- OPEN ITEM: confirm connector and whether a Qlik-managed gateway is used (no attendee VM) -->

### Create the Snowflake Target Connection

Before you start, the Snowflake user must be set up for key-pair authentication, and its role needs `USAGE` and `CREATE SCHEMA` on your database so Qlik can create the landing, storage, and transform schemas. If you create the schemas in advance instead, the role needs `USAGE` on the database, plus `USAGE`, `CREATE FILE FORMAT`, `CREATE STAGE`, and `CREATE TABLE` on each schema.

1. Go to **Connections** and click **Create new** > **Connection**, then select your lab space.
2. Search for `Snowflake` and select the **Snowflake** target connector.
3. Fill in the form:
   - **Data gateway:** **None**. Choose a Data Movement gateway only if Snowflake is reachable only through Private Link.
   - **Server:** `<account_identifier>.snowflakecomputing.com`
   - **Port:** `443`
   - **Authentication Mechanism:** **Key Pair**
   - **User:** the service user from your instructor
   - **Private Key File:** click **Browse** and select the `.p8` file from your instructor
   - **Private Key File Password:** leave empty unless the key is encrypted
   - **Default Warehouse:** the warehouse from your instructor
   - **Database name:** click **Load databases** and select your database, or select **Enter database name manually** and type it
   - **Additional connection properties:** add `role` with the role from your instructor under both **ODBC properties** and **JDBC properties**. The form has no separate role field.
   - **Name:** `Snowflake_Target`
4. Click **Test connection**, then **Create**.

   ![Snowflake target connection form with key-pair authentication](assets/snowflake-connection.png)
<!-- OPEN ITEM: confirm the role property name and value format under ODBC and JDBC properties -->
