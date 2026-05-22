## 📋 Monthly Ops Report Submission

**Partner Name:** **Reporting Period:** [e.g., May 2026]
**Submitted By:** @username

---

### 🛡️ SOC2 Compliance Checklist (Partner to Complete)
*Before asking for a review, please ensure the following compliance controls are met:*

- [ ] **Data Minimization:** I have verified this report contains NO raw PII (Personally Identifiable Information), customer data, IP addresses, or unmasked credentials/secrets.
- [ ] **Traceability:** Every incident or emergency change listed in the report includes a valid, cross-referenced ticket ID (e.g., Jira, ServiceNow).
- [ ] **Completeness:** All scheduled midnight maintenance windows for this month are accounted for, whether they succeeded, failed, or were canceled.
- [ ] **Internal Sign-off:** This report has been vetted by our internal team lead prior to GitHub submission.

---

### 🔍 Internal Reviewer Checklist (Network Ops Team to Complete)
*The merging engineer must verify these points before clicking "Merge":*

- [ ] **Independent Verification:** Spot-checked at least 2 reported metrics against our internal monitoring/SIEM (e.g., Datadog, Splunk) for accuracy.
- [ ] **SLA Alignment:** Verified that any noted SLA breaches match our internal incident response timelines.
- [ ] **No Overwriting:** Confirmed this PR only adds/modifies files within the designated `reports/YYYY/` directory and touches no operational code.

---

### 💬 Notes / Escalations for Internal Team
