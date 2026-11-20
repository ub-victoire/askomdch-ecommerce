# AEC-79 — Verify password masking and required-field validation

**Jira ID:** AEC-79<br>
**Test case title:** Verify password masking and required-field validation<br>
**Jira issue type:** Test<br>
**Jira issue status:** To Do (not an execution result)<br>
**Priority:** High<br>
**Related Epic:** AEC-4 — Checkout<br>
**Related User Story:** AEC-17 — Return Customer Login During Checkout<br>
**Linked Bug(s):** None linked in the export.

## Preconditions

No Xray Test-to-Precondition relationship is present in the CSV. Do not assign a Precondition based on proximity or similar wording. Review the [Precondition catalog](../preconditions-catalog.md) and confirm any needed association in Jira/Xray.

## Test objective (from Jira Description)

**Missing in the Jira export.** Clarification required.

## Test steps

No separate structured Test Steps field is available in this export. Any procedure text in the Jira Description appears above; no steps have been added. Clarification is required before execution where the description is insufficient.

## Test data references

No Jira Test Data link or explicit dataset reference is present in the export. Use only approved synthetic fixtures; see [test-data guidance](../../test-data/README.md).

## Expected results

No separate structured Expected Results field is available in this export. Any expectation stated in the Jira Description appears above; no additional result or message has been inferred.

## Test Set membership

No Test-to-Test-Set membership relationship is present in the export. Membership is unconfirmed; see the [Test Set catalog](../test-sets.md).

## Automation status

Password masking and empty-username validation are locally checked in [checkout-controls.feature](../../automation/features/checkout-controls.feature) and [checkout-login-validation.feature](../../automation/features/checkout-login-validation.feature). The remaining login validation is a blocked draft; application behavior is unverified.
