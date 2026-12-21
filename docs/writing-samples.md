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

### Prior Startup Documentation & UX Writing *(Archived)*

Earlier in my career, I built and led documentation from scratch for two software startups, establishing information architecture, style conventions, and self-service knowledge bases from early product releases through scale. At both companies, I also handled UX writing by drafting and reviewing all new UI strings, including error states and success notifications. Both companies have since sunsetted their products and public documentation sites, so the shadow samples below recreate representative structures using a fictitious product (**TaskFlow**) with zero proprietary material.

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