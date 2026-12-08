# AI HR Payroll Automation (Using N8N Framework)

Two n8n workflows that prepare a company's monthly payroll from Google Sheets. Code calculates the pay. Claude reviews
each employee for anomalies and explains them. Every record is saved as **PENDING** until HR approves it, and any
failure is logged and emailed.

All employee data used with these workflows is dummy data.

## What's in this folder

| File | What it is |
|---|---|
| `AI HR Payroll Automation.json` | **Main workflow** (21 nodes). Reads the data, validates it, calculates payroll, runs the AI review, routes each record, and writes the report. |
| `HR Payroll Error Monitoring.json` | **Error workflow** (4 nodes). When the main workflow fails in production, it logs the failure to `Error_Log` and emails an alert. |
| `LIVE_DEMO_GUIDE.md` | Presenter's script: pre-flight checklist, canvas tour, live scenarios, Q&A and a 2-minute Loom script. |
| `README.md` | This file: what the automation does and how it works. |

---

## 1. What problem this solves

Every month, payroll depends on three datasets that different people maintain:

| Dataset | Kept by | Contains |
|---|---|---|
| **Employees** | HR | salary, commission rate, department, active/inactive status |
| **Attendance** | Line managers / time tracking | working days, present days, absent days, overtime hours |
| **Sales** | Sales team / CRM | each employee's monthly sales total |

Without automation, someone copies these together by hand, matches rows by employee ID, applies the salary formulas,
scans for anything odd and sends the result for approval. That is slow, and it fails silently: a mistyped ID, a
duplicated row or a missing attendance record gives a wrong salary with no warning. Unusual cases are only caught if
someone happens to notice, and nobody is alerted when the process breaks.

### What is automated

| Manual step | Done by | How |
|---|---|---|
| Collect the three datasets | **Read Employees / Attendance / Sales** | Read from Google Sheets on a monthly schedule or on demand |
| Match by ID; find duplicates, missing and invalid data | **Normalize and Calculate Payroll** | Code checks every row. Problems are recorded, never ignored. |
| Apply the salary formula | **Normalize and Calculate Payroll** | Fixed rules in code: same input, same result, to the cent |
| Look for anything unusual | Rule flags + **Claude Anomaly Agent** | Rules catch known risks. Claude explains anomalies in plain English and recommends a check. |
| Decide which records need a human look | **Needs HR Review?** | Missing data, rule flags, AI concerns or an AI failure all send the record to HR review |
| Prepare the payroll report | **Upsert Payroll Report** + **Build Payroll Summary** | One row per employee per month, all **PENDING**. Reruns update rows instead of duplicating them. |
| Keep a list of data problems | **Log Invalid and Excluded Records** | `Exceptions` sheet with the reason for every skipped record |
| Notice when something breaks | **HR Payroll Error Monitoring** | Failure logged to `Error_Log` and emailed |

### What stays human, by design

- **Approving pay.** HR sets `approval_status` to `APPROVED`. The workflow never approves anything, and approved rows
  are locked against recalculation.
- **Fixing source data** listed in the `Exceptions` sheet.
- **Money is never decided by AI.** Claude only flags and explains. It cannot change an amount or clear a flag.

---

## 2. How the two workflows fit together

```mermaid
flowchart LR
    subgraph MAIN["AI HR Payroll Automation"]
        T["Run Payroll Manually /<br/>Monthly Payroll Schedule"] --> C[Config<br/>payroll month]
        C --> R["Read Employees → Attendance →<br/>Sales → Existing Report"]
        R --> N["Normalize and<br/>Calculate Payroll<br/>(code, no AI)"]
        N --> P{"Is Record<br/>Processable?"}
        P -- "no: invalid / excluded" --> X[("Log Invalid and<br/>Excluded Records<br/>→ Exceptions")]
        P -- yes --> B[Build AI Prompt] --> A["Claude Anomaly Agent<br/>+ Opus 5.5 model<br/>+ output format"]
        A --> V[Validate AI Response] --> H{"Needs HR<br/>Review?"}
        H -- yes --> MR[Mark for HR Review]
        H -- no --> MN[Mark as Normal]
        MR & MN --> M[Merge Routed Records] --> U[("Upsert Payroll Report<br/>→ Payroll_Report")] --> S[Build Payroll Summary]
    end
    subgraph ERR["HR Payroll Error Monitoring"]
        E1[On Payroll Workflow Failure] --> E2[Format Error Record] --> E3[("Append to Error_Log")] --> E4[Email Failure Alert]
    end
    MAIN -. "a production run fails" .-> E1
```

---

## 3. The main workflow, step by step

### Step 1: Start and pick the month

| Node | What it does |
|---|---|
| **Run Payroll Manually** | Starts a run from the editor. |
| **Monthly Payroll Schedule** | Starts a run automatically on the 1st of every month at 09:00. The workflow timezone is `Asia/Karachi`. |
| **Config** | Sets `payroll_month` to the **previous month**: `{{ $now.minus({ months: 1 }).toFormat('yyyy-MM') }}`. A run on 1 December processes November. |

### Step 2: Read the data

**Read Employees**, **Read Attendance**, **Read Sales** and **Read Existing Report** read four tabs of the
`HR Payroll Demo` spreadsheet, one after another. Each one:

- runs **once** (Execute Once),
- **tries up to 3 times**, 2 seconds apart, if Google Sheets fails,
- **continues even if the tab is empty** (Always Output Data), so the code step can report the problem clearly.

`Read Existing Report` reads the current `Payroll_Report`, so rows HR already approved are never recalculated.

### Step 3: Normalize and Calculate Payroll (the core)

A single Code node does all the data checking and all the money calculation. **There is no AI in this step.**

1. **Normalize.** Employee IDs are trimmed, upper-cased and stripped of spaces. Numbers may contain thousand
   separators. Months are accepted as `2026-11`, `2026-11-01`, `2026/11`, `11/1/2026`, `Nov 2026`, or the date
   number Google Sheets sometimes stores. Blank rows are skipped.
2. **Lock approved rows.** Any `processing_key` that is `APPROVED` in `Payroll_Report` is skipped.
3. **Handle duplicates.** Identical duplicate rows are processed once and logged. Duplicate rows that disagree block
   that employee until HR keeps exactly one.
4. **Validate.** Every employee needs a name, a positive salary, a commission rate between 0 and 1, a department and
   a status. Attendance numbers must be non-negative, and present days plus absent days must equal working days.
   Sales must be non-negative.
5. **Calculate**, using the demo rules below.
6. **Flag** known risks with deterministic rule flags.
7. **Output** every employee with one of four statuses:

| Status | Meaning | Goes to |
|---|---|---|
| `VALID` | All data present and correct; net pay calculated | AI review |
| `NEEDS_REVIEW` | Attendance or sales record missing; net pay is deliberately **not** calculated | AI review, then HR review |
| `INVALID` | Bad or conflicting data | `Exceptions` sheet |
| `EXCLUDED` | Inactive, an ignored duplicate row, or already approved | `Exceptions` sheet |

The step stops the whole run with an error (which triggers the error workflow in production) if `payroll_month` is
not a valid month or the `Employees` tab has no rows.

#### Payroll rules (demonstration rules, not tax or legal rules)

| Constant | Value |
|---|---|
| Standard working days | 22 |
| Hours per day | 8 |
| Overtime multiplier | 1.5 |

```
daily rate            = monthly_salary / 22
attendance deduction  = absent_days × daily rate
overtime pay          = overtime_hours × (daily rate / 8) × 1.5
commission            = total_sales × commission_rate
net pay               = monthly_salary − attendance deduction + overtime pay + commission
```

Each component is rounded to 2 decimals, and net pay is rounded again after adding them.

**Worked example (EMP001, November 2026):** salary 120,000, 1 absent day, 6 overtime hours, sales 850,000 at 5%.

```
deduction   = 1 × 120,000 / 22                = 5,454.55
overtime    = 6 × (120,000 / 22 / 8) × 1.5    = 6,136.36
commission  = 850,000 × 0.05                  = 42,500.00
net pay     = 120,000 − 5,454.55 + 6,136.36 + 42,500 = 163,181.81
```

#### Rule flags (always send the record to HR review)

| Flag | Fires when |
|---|---|
| `HIGH_ABSENTEEISM` | 3 or more absent days |
| `HIGH_OVERTIME` | more than 30 overtime hours |
| `HIGH_COMMISSION_RATIO` | commission is more than 50% of base salary |
| `NON_STANDARD_WORKING_DAYS` | working days in the attendance row are not 22 |
| `NON_POSITIVE_NET_PAY` | net pay is 0 or negative |
| `DUPLICATE_ATTENDANCE_ROWS_IGNORED` / `DUPLICATE_SALES_ROWS_IGNORED` | identical duplicate source rows were collapsed |

#### Exception categories (written to the `Exceptions` sheet)

| Category | Status | Cause |
|---|---|---|
| `INACTIVE_EXCLUDED` | EXCLUDED | Employee status is not `Active` |
| `ALREADY_APPROVED` | EXCLUDED | This employee and month is already `APPROVED` in `Payroll_Report` |
| `DUPLICATE_ROW_IGNORED` | EXCLUDED | Identical duplicate `Employees` row. The employee is still processed once. |
| `DUPLICATE_EMPLOYEE_CONFLICT` | INVALID | Several `Employees` rows share an ID with different values |
| `INVALID_EMPLOYEE_DATA` | INVALID | Missing name, department or status; bad salary or commission rate |
| `INVALID_PAYROLL_INPUT` | INVALID | Negative numbers, present + absent ≠ working days, or conflicting duplicate attendance/sales rows |
| `INVALID_SOURCE_ROW` | INVALID | An `Attendance` or `Sales` row has no employee ID or an unreadable month |
| `MISSING_EMPLOYEE_ID` | INVALID | An `Employees` row has no ID |

### Step 4: Is Record Processable?

`VALID` and `NEEDS_REVIEW` records continue to the AI review. `INVALID` and `EXCLUDED` records go to **Log Invalid
and Excluded Records**, which upserts them into `Exceptions` using `exception_key`, so a rerun doesn't duplicate
them. Nothing is dropped silently.

### Step 5: The AI review

| Node | What it does |
|---|---|
| **Build AI Prompt** | Builds one prompt per employee. It sends only what is needed: ID, department, month, salary, commission rate, attendance, sales, the calculated amounts, the data-quality status and the department averages for comparison. **No names or emails.** The system prompt tells Claude not to recalculate, change or approve any amount, only to flag and explain. |
| **Claude Anomaly Agent** | n8n AI Agent that sends one employee at a time (batch size 1, 0.5 s between calls). It **tries up to 3 times**, 5 seconds apart, and if it still fails it **continues** instead of stopping payroll. |
| **Claude Opus 5.5 Model** | The model sub-node (`claude-opus-5-5`), using the Anthropic credential. |
| **Anomaly Report Format** | Structured output parser. Claude must answer with exactly these fields: `employee_id`, `risk_level` (`low` / `medium` / `high`), `anomaly_detected`, `reason`, `recommended_action`, `requires_human_approval`. |
| **Validate AI Response** | Checks the answer instead of trusting it: right employee ID, valid risk level, booleans where expected, a reason present. It sets `ai_status` to `OK`, `AI_INVALID_RESPONSE` or `AI_FAILED`, then decides `needs_hr_review`. |

Claude looks for unusual absenteeism, missing attendance or sales, high overtime, sales far from department peers,
and inconsistencies such as commission out of proportion to salary.

### Step 6: Route, save and summarize

**Needs HR Review?** sends a record to HR review if **any** of these is true:

- the record is not `VALID` (data missing),
- a rule flag fired,
- the AI call failed or returned an invalid answer,
- Claude reported an anomaly, asked for human approval, or gave a risk level other than `low`.

Claude can **add** a reason for review but can never remove one.

| Node | What it does |
|---|---|
| **Mark for HR Review** | Sets `review_status = HR_REVIEW_REQUIRED` and `approval_status = PENDING` |
| **Mark as Normal** | Sets `review_status = NORMAL` and `approval_status = PENDING` |
| **Merge Routed Records** | Joins both branches back together |
| **Upsert Payroll Report** | Writes one row per employee to `Payroll_Report`, matched on `processing_key` (`employee_id\|payroll_month`). A rerun updates the same rows instead of adding new ones. Records without a calculated amount show `NOT CALCULATED - HR REVIEW` in `net_pay`. |
| **Build Payroll Summary** | Produces one summary item: processed, normal, review, invalid and excluded counts, total payroll, a link to the report, and an HTML message (`message_html`) listing who needs review. |

---

## 4. The error-monitoring workflow

| Node | What it does |
|---|---|
| **On Payroll Workflow Failure** | Error Trigger. n8n starts this workflow when a linked workflow's production run fails. |
| **Format Error Record** | Collects the time, execution ID, workflow ID and name, the failed node, the error message (up to 500 characters), a link to the failed run, and the run mode. It also handles errors raised by a trigger itself, which have no execution ID. |
| **Append to Error_Log** | Appends that record to the `Error_Log` tab. Tries up to 3 times, 3 seconds apart. |
| **Email Failure Alert** | Gmail message with the subject `[n8n alert] <workflow name> failed`. It tries up to 2 times and continues on failure, so a mail problem never hides the log entry. |

Things to know:

- n8n runs error workflows **only for production executions** (schedule, webhook, active triggers), **not** for runs
  you start with *Execute workflow* in the editor.
- The main workflow must name this workflow under **Settings → Error workflow**. The exported file does **not** have
  this set (see section 8).
- What counts as a failure: a Google Sheets step failing after its retries, or the code step stopping on a bad month
  or an empty `Employees` tab. **A Claude failure is not a workflow failure.** Those records go to HR review and the
  run finishes.

---

## 5. Google Sheet layout

Both workflows use one spreadsheet, **HR Payroll Demo**, with six tabs. Row 1 of every tab must hold these exact
column headers.

### Input tabs (you maintain these)

| Tab | Columns |
|---|---|
| `Employees` | `employee_id`, `employee_name`, `monthly_salary`, `commission_rate` (0 to 1, e.g. `0.05`), `department`, `status` (`Active` / `Inactive`). An `email` column may exist; the workflow never reads it. |
| `Attendance` | `employee_id`, `payroll_month`, `working_days`, `present_days`, `absent_days`, `overtime_hours` |
| `Sales` | `employee_id`, `payroll_month`, `total_sales` |

**Every active employee needs a row in both `Attendance` and `Sales` for the month**, including staff without
commission (use `total_sales = 0`). A missing row means that employee's net pay is not calculated and the record goes
to HR review.

### Output tabs (the workflows write these)

| Tab | Columns |
|---|---|
| `Payroll_Report` | `processing_key`, `employee_id`, `employee_name`, `payroll_month`, `base_salary`, `present_days`, `absent_days`, `overtime_hours`, `attendance_deduction`, `overtime_pay`, `total_sales`, `commission`, `net_pay`, `ai_risk_level`, `ai_anomaly_reason`, `approval_status`, `review_status`, `ai_recommended_action`, `validation_notes`, `generated_at` |
| `Exceptions` | `exception_key`, `processing_key`, `employee_id`, `payroll_month`, `record_status`, `category`, `details`, `detected_at` |
| `Error_Log` | `logged_at`, `execution_id`, `workflow_id`, `workflow_name`, `failed_node`, `error_message`, `execution_url`, `mode` |

In `Payroll_Report`, `validation_notes` lists every reason a record went to review, and `ai_risk_level` shows
`ai_unavailable` or `ai_invalid` when the AI step failed.

---

## 6. Human approval

1. After a run, HR opens `Payroll_Report`. Every row is `PENDING`.
2. HR checks the rows marked `HR_REVIEW_REQUIRED` first, using `validation_notes`, `ai_anomaly_reason` and
   `ai_recommended_action`, and fixes source data listed in `Exceptions` where needed.
3. HR changes `approval_status` to `APPROVED` for each row it accepts.
4. From then on, that employee and month is **locked**. Later runs skip it and log `ALREADY_APPROVED` in `Exceptions`.

Only `APPROVED` locks a row. Any other value, such as `REJECTED`, is recalculated and set back to `PENDING` on the
next run.

---

## 7. Demo data and expected results

The numbers below come from running the workflow's own calculation code against this dataset.

<details>
<summary><b>Demo dataset</b> (Employees, Attendance, Sales)</summary>

**Employees**

| employee_id | employee_name | email | monthly_salary | commission_rate | department | status |
|---|---|---|---|---|---|---|
| EMP001 | John Smith | john@example.com | 120000 | 0.05 | Sales | Active |
| EMP002 | Sarah Khan | sarah@example.com | 150000 | 0.05 | Sales | Active |
| EMP003 | David Miller | david@example.com | 100000 | 0.03 | Operations | Active |
| EMP004 | Ali Hassan | ali@example.com | 130000 | 0.05 | Sales | Active |
| EMP005 | Fatima Noor | fatima@example.com | 95000 | 0 | Operations | Inactive |
| EMP006 | Ayesha Raza | ayesha@example.com | 110000 | 0 | Finance | Active |

**Attendance**

| employee_id | payroll_month | working_days | present_days | absent_days | overtime_hours |
|---|---|---|---|---|---|
| EMP001 | 2026-10 | 22 | 22 | 0 | 5 |
| EMP002 | 2026-10 | 22 | 21 | 1 | 3 |
| EMP003 | 2026-10 | 22 | 21 | 1 | 0 |
| EMP004 | 2026-10 | 22 | 22 | 0 | 8 |
| EMP006 | 2026-10 | 22 | 22 | 0 | 0 |
| EMP001 | 2026-11 | 22 | 21 | 1 | 6 |
| EMP002 | 2026-11 | 22 | 22 | 0 | 4 |
| EMP003 | 2026-11 | 22 | 18 | 4 | 2 |
| EMP004 | 2026-11 | 22 | 22 | 0 | 38 |
| EMP006 | 2026-11 | 22 | 21 | 1 | 0 |

**Sales**

| employee_id | payroll_month | total_sales |
|---|---|---|
| EMP001 | 2026-10 | 800000 |
| EMP002 | 2026-10 | 1180000 |
| EMP003 | 2026-10 | 110000 |
| EMP004 | 2026-10 | 950000 |
| EMP001 | 2026-11 | 850000 |
| EMP002 | 2026-11 | 1250000 |
| EMP003 | 2026-11 | 120000 |
| EMP004 | 2026-11 | 4800000 |

</details>

### Result for November 2026

| Employee | Deduction | Overtime | Commission | Net pay | Route |
|---|---|---|---|---|---|
| EMP001 John Smith | 5,454.55 | 6,136.36 | 42,500.00 | **163,181.81** | Normal* |
| EMP002 Sarah Khan | 0.00 | 5,113.64 | 62,500.00 | **217,613.64** | Normal* |
| EMP003 David Miller | 18,181.82 | 1,704.55 | 3,600.00 | **87,122.73** | HR review: `HIGH_ABSENTEEISM (4 days)` |
| EMP004 Ali Hassan | 0.00 | 42,102.27 | 240,000.00 | **412,102.27** | HR review: `HIGH_OVERTIME (38 h)`, `HIGH_COMMISSION_RATIO (185% of base)` |
| EMP005 Fatima Noor | | | | | `Exceptions`: `INACTIVE_EXCLUDED` |
| EMP006 Ayesha Raza | 5,000.00 | 0.00 | | `NOT CALCULATED - HR REVIEW` | HR review: `MISSING_SALES` |

\* Claude makes the final call on EMP001 and EMP002. If it flags one of them, that record moves to HR review.

- Total calculated payroll: **880,020.45**.
- With a Sales row `EMP006, 2026-11, 0` added, EMP006 gets **105,000.00** and the total is **985,020.45**.
- Running the workflow again leaves 5 rows in `Payroll_Report`: they are updated, not duplicated.

Test scenarios (missing attendance, duplicate employee, approval lock, AI failure, real production failure) are
scripted in `LIVE_DEMO_GUIDE.md`, sections 4 to 6.

---

## 8. Setup

### Requirements

- A recent n8n version. The workflows use AI Agent v3.1 and Anthropic Chat Model v1.6 nodes, which older installs
  (such as n8n 1.117) cannot load.
- A Google account with the spreadsheet described in section 5.
- An Anthropic API key.
- A Gmail account for alerts.

### Steps

1. **Prepare the spreadsheet.** Create the six tabs with the headers from section 5, and fill the input tabs (or use
   the demo data in section 7).
2. **Import both workflows.** In n8n, *Workflows → Import from file*, once for each JSON file.
3. **Connect credentials.** The exported files contain only credential references, never keys or tokens. After import,
   select your own credential in each node:

   | Credential | Nodes |
   |---|---|
   | Google Sheets OAuth2 | the 6 Google Sheets nodes in the main workflow and *Append to Error_Log* |
   | Anthropic API | *Claude Opus 5.5 Model* |
   | Gmail OAuth2 | *Email Failure Alert* |

4. **Point the Sheets nodes at your spreadsheet** if you are not using the original `HR Payroll Demo` file: in each
   Google Sheets node, choose your document under *Document*.
5. **Fix these settings in the exported files** before going live:

   | Setting | Exported value | Change to | Why |
   |---|---|---|---|
   | Main workflow → *Settings → Error workflow* | not set | **HR Payroll Error Monitoring** | Otherwise failures never reach `Error_Log` |
   | *Email Failure Alert → Email Type* | Text | **HTML** | The message body is HTML, so a text email shows raw `<b>` and `<br>` tags |
   | *Email Failure Alert → To* | the original recipient | your alert address | Send alerts to your team |
   | *Claude Opus 5.5 Model → Maximum Number of Tokens* | 1024 | **4000** | Opus 5.5 always thinks before answering, and thinking counts against this limit. 1024 can cut off the answer. |

6. **Do a dry run.** Click *Execute workflow*, then open **Validate AI Response** and check that `ai_status` is `OK`
   on every item. If not, see section 9.
7. **Activate** the main workflow (on n8n 2.x, *Publish*) so the monthly schedule runs.

Both files were exported with `active: true`. Once activated, the main workflow runs by itself on the **1st of every
month at 09:00 (Asia/Karachi)**.

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ai_status = AI_FAILED`, error mentions `temperature`, `top_k`, `top_p` or `tool_choice` | Some n8n versions' Anthropic node sends sampling parameters that Claude Opus 5.5 rejects | Update n8n, or choose **Claude Sonnet 4.6** in the model node |
| `AI_INVALID_RESPONSE`, or errors like `Failed to parse` / `max_tokens` | Claude's answer was cut off | Raise *Maximum Number of Tokens* to 4000 |
| `AI_FAILED` with `401` / `authentication` | Bad or missing API key | Re-select or recreate the Anthropic credential |
| `AI_FAILED` with `429`, `529` or `overloaded` | Temporary API limit | The agent already tries 3 times. Wait a minute and run again. |
| An employee shows `NOT CALCULATED - HR REVIEW` | No `Attendance` or `Sales` row for the month | Add the missing row (use `total_sales = 0` for non-sales staff) and run again |
| Run fails at *Normalize and Calculate Payroll*: `Config.payroll_month is missing or not in YYYY-MM format` | *Config* was changed to an invalid value | Restore the `$now.minus({ months: 1 })` expression or set a valid `YYYY-MM` month |
| Run fails: `No employee records found in the Employees sheet` | Wrong tab name or missing header row | Check the tab is named `Employees` and row 1 has the headers |
| No `Error_Log` row after a failure | Error workflow not linked, or the failed run was started manually | Link it in *Settings → Error workflow*. Manual runs never trigger error workflows. |
| Alert email shows `<b>` and `<br>` | *Email Type* is Text | Set it to HTML |
| A rerun created no new rows | Expected behaviour | Rows are matched on `processing_key` and updated in place |
| An approved employee wasn't updated | Expected behaviour | `APPROVED` rows are locked. Set the status back to `PENDING` to recalculate. |

---

## 10. Design principles and limits

### Principles

- **Deterministic money.** Every amount comes from one code node. The same input always gives the same result.
- **AI for explanation only.** Claude reads the calculated record and explains anomalies. Its answer is validated, and
  it can only add reasons for review.
- **Humans decide.** Every record is saved as `PENDING`, and only HR can approve.
- **Nothing silent.** Every skipped record is written to `Exceptions` with a reason.
- **Rerun-safe.** `employee_id|payroll_month` is the key. Reruns update rows, and approved rows are never touched.
- **Resilient.** Sheets steps retry, a Claude outage sends records to HR review instead of stopping payroll, and real
  failures are logged and emailed.
- **Data minimization.** Claude never receives names or emails.
- **No secrets in exports.** API keys and OAuth tokens stay in n8n's encrypted credential store.

### Limits (demo scope)

- No taxes, statutory deductions, payslips or bank payments.
- The pay rules are simple demonstration rules (fixed 22-day month, 1.5× overtime, flat commission rate).
- Approval happens by editing the sheet. There is no separate approval workflow, and only `APPROVED` is recognized.
- *Build Payroll Summary* builds the run summary but doesn't send it anywhere. To email it, connect a Gmail or Slack
  node after it and use `message_html`.
- Google Sheets is the data layer. For production, swap the read and write nodes for an HR system or database; the
  payroll logic stays the same.
