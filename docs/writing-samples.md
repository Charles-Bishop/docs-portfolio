---
hide:
  - navigation
---

# Writing Samples

These samples cover the documentation types I work with most: published product docs, UX writing (microcopy), procedural guides, troubleshooting, API references, and standard operating procedures (SOPs).

Each sample includes a short project context    overview explaining the audience, the problem solved, and how accuracy is maintained.

---

## Published Work

### JetBrains: YouTrack Product Documentation & UX Writing

!!! info "Project Context"
    * **Audience:** Cross-functional teams across both software and non-software organizations, project managers, and system and workspace administrators
    * **Role:** Technical Writer owning end-to-end documentation and UI copy in a docs-as-code workflow
    * **Focus:** Conceptual overviews, step-by-step configuration guides, release notes, and UX writing (drafting and reviewing new software UI strings, including error messages and success responses)
    * **Link:** [View live YouTrack documentation](https://www.jetbrains.com/help/youtrack/server/)

### Prior Startup Documentation & UX Writing (Archived)

Before JetBrains, I built and owned documentation programs from the ground up at two enterprise software startups. Although the original documentation portals are no longer publicly hosted, these roles shaped how I partner with engineering and design teams to turn complex technical systems into clear user resources.

* **Datameer (Big Data Analytics Platform):** Joined shortly after launch and served as the sole technical writer for the first three years. Built the documentation site from scratch on self-hosted Atlassian Confluence, applying custom styling and structure to match the product. As the company scaled, I directed documentation workflows alongside a second technical writer for two years before returning to solo ownership, partnering closely with the design team to keep UI copy and help content aligned.
* **Automation Hero (IDP & RPA Enterprise Platform):** Joined near inception and stayed through the company's wind-down. Initially built the documentation portal on Atlassian Confluence Cloud with custom plugins, then led my first docs-as-code transition as the practice gained momentum: I researched, learned, and rebuilt the entire portal on MkDocs backed by a Jenkins CI/CD pipeline. Alongside product docs, I owned UX writing for in-app interface strings, ensuring clarity and consistency across automated workflow screens.
* **Cross-Functional Collaboration:** Across both startups and my current work at JetBrains, I have partnered directly with distributed international engineering teams. A core part of my role involves interviewing developers across time zones, translating complex technical logic into structured documentation, and verifying that in-product copy matches actual software behavior.

---

## Sample 1: How-To Guide: Configure Automated Issue Triage

!!! info "Project Context"
    * **Audience:** Workspace administrators and engineering leads
    * **Problem solved:** Teams spent hours each week manually labeling and routing incoming bug reports, creating triage bottlenecks.
    * **What I owned:** Information architecture, procedural drafting, prerequisite scoping, and verification testing.
    * **Accuracy validation:** Walked through the full configuration flow in a staging environment before publication.
    * **What I'd improve next:** Add an interactive flowchart showing rule evaluation order when multiple conditions match.

### Prerequisites

* Administrator permissions in the target **TaskFlow** project.
* At least one active team queue or default assignee group configured.

### Steps

1. Navigate to **Project Settings** → **Automation** → **Triage Rules**.
2. Click **Create Rule** and enter a descriptive name (for example, `Route Critical Bugs to Platform`).
3. Under **Trigger**, select **When an issue is created**.
4. Under **Conditions**, define the matching criteria:
   * `Type` **equals** `Bug`
   * `Priority` **equals** `Critical`
5. Under **Actions**, select:
   * **Assign to group:** `Platform On-Call`
   * **Add tag:** `needs-triage`
6. Click **Save and Enable**.

### Verify the Rule

1. Create a test issue with **Type** set to `Bug` and **Priority** set to `Critical`.
2. Refresh the issue view after 5 seconds.
   * **Expected result:** The assignee updates to `Platform On-Call` and the `needs-triage` tag appears automatically.

!!! warning "Rule Order Matters"
    TaskFlow evaluates triage rules from top to bottom. If two rules modify the same field, the **last matching rule** overrides earlier ones.

---

## Sample 2: Troubleshooting: Webhook Delivery Failures (`401 Unauthorized`)

!!! info "Project Context"
    * **Audience:** Integration engineers and system administrators
    * **Problem solved:** Reduced recurring support tickets caused by silent webhook failures after token rotations.
    * **What I owned:** Symptom taxonomy, diagnostic sequence, and remediation steps.
    * **Accuracy validation:** Reproduced the error using expired and mismatched signing secrets in a test endpoint.
    * **What I'd improve next:** Link directly to structured payload logs inside the admin console.

### Symptom

Automated webhook notifications stop arriving at your receiving endpoint. The **Webhook Delivery Log** displays `HTTP 401 Unauthorized` or `Invalid signature`.

### Common Causes & Fixes

| Cause | How to Check | Resolution |
| :--- | :--- | :--- |
| **Rotated signing secret** | Compare the secret timestamp in **Settings → Webhooks** against your receiving app's environment variables. | Update the `WEBHOOK_SECRET` value in your receiving service and restart the worker. |
| **Raw body altered by middleware** | Confirm your framework verifies the signature against the **raw** request body before JSON parsing. | Compute the HMAC-SHA256 digest on the raw byte stream before deserialization. |
| **Expired API token** | Check the token expiration date under **Access Tokens**. | Generate a new token with the `webhooks:write` scope and update your client header. |

### Confirm Resolution

Click **Send Test Payload** next to the webhook entry in TaskFlow. A successful delivery returns `HTTP 200 OK` within 3 seconds.

---

## Sample 3: API Reference: List Project Issues

!!! info "Project Context"
    * **Audience:** Backend developers building custom dashboards or CI/CD integrations
    * **Problem solved:** Provided a self-contained endpoint reference covering authentication, filtering, example payloads, and error codes.
    * **What I owned:** Endpoint specification layout, cURL examples, and error-handling guidance.
    * **Accuracy validation:** Cross-checked required parameters and response status codes against the OpenAPI schema.
    * **What I'd improve next:** Add tabbed SDK examples in Python and JavaScript alongside cURL.

Returns a paginated list of issues for a specified project.

**Endpoint:** `GET /api/v1/projects/{projectId}/issues`  
**Authentication:** Bearer token (`Authorization: Bearer <YOUR_TOKEN>`)

### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `status` | string | No | Filter by state: `open`, `in_progress`, or `closed`. |
| `limit` | integer | No | Maximum items per page (`1-100`, default `25`). |
| `cursor` | string | No | Pagination token returned from the previous response. |

### Example Request

```bash
curl -X GET "[https://api.taskflow.example/v1/projects/proj_42/issues?status=open&limit=2](https://api.taskflow.example/v1/projects/proj_42/issues?status=open&limit=2)" \
  -H "Authorization: Bearer tf_live_example_token" \
  -H "Accept: application/json"