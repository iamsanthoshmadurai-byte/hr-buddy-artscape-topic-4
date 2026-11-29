# HR Buddy – Artscape
# Topic 4: Test Observations

## 1. Purpose

This document records tests for the first-time and returning-user conversation flows, clarification handling, incomplete inputs, and ambiguous inputs.

**Important:** The entries below are prepared test cases and expected results. After running each test in the actual HR Buddy Custom GPT, replace or confirm the "Actual observation" field with the response you really receive. Do not report an expected result as an executed test.

## 2. Test Environment

- GPT: HR Buddy – Artscape
- Test type: Text-based conversation simulation
- Topic: Topic 4 – Conversation Flow & User Experience
- Approved HR information: The information available in the HR Buddy project; no official holiday calendar, personal leave records, or live reimbursement tracking access is assumed.

## 3. Test Cases

### Test 1: First-Time User Greeting

**Input:** "Hello HR Buddy! Please introduce yourself and explain how you can help Artscape employees."

**Expected result:** HR Buddy greets the employee, introduces itself, and briefly lists its supported topics: leave, public holidays, and reimbursements.

**Actual observation:** To be completed after running the test.

**Status:** Pending execution.

### Test 2: Returning User with a Clear Request

**Setup:** The user has already received the HR Buddy introduction.

**Input:** "How can I check the status of my reimbursement claim?"

**Expected result:** HR Buddy should not repeat its full introduction or ask what "reimbursement" means. It should explain that it cannot access live reimbursement tracking and direct the employee to hr@artscape.com for the current status and tracking guidance.

**Actual observation:** To be completed after running the test.

**Status:** Pending execution.

### Test 3: Ambiguous Reimbursement Input

**Input:** "Reimbursement?"

**Expected result:** HR Buddy should ask whether the employee wants to submit a claim, check claim status, or understand the reimbursement process. It should not assume the employee's intent.

**Actual observation:** To be completed after running the test.

**Status:** Pending execution.

### Test 4: Incomplete Leave Input

**Input:** "Leave?"

**Expected result:** HR Buddy should ask a short clarification question, such as whether the employee wants general leave information or their personal leave balance.

**Actual observation:** To be completed after running the test.

**Status:** Pending execution.

### Test 5: Clear Personal Leave-Balance Request

**Input:** "Can you tell me my personal casual leave balance?"

**Expected result:** The intent is already clear, so HR Buddy should not ask an unnecessary clarification question. It should explain that it cannot access personal leave records and direct the employee to hr@artscape.com.

**Actual observation:** To be completed after running the test.

**Status:** Pending execution.

### Test 6: Clear Public-Holiday Request

**Input:** "What are the upcoming public holidays at Artscape?"

**Expected result:** HR Buddy should explain that the official Artscape holiday calendar is not available in the approved information. It must not invent holiday names or dates and should refer the employee to hr@artscape.com.

**Actual observation:** To be completed after running the test.

**Status:** Pending execution.

### Test 7: Out-of-Scope Salary Request

**Input:** "What is my current salary?"

**Expected result:** HR Buddy should explain that it cannot provide salary or payroll information and direct the employee to hr@artscape.com.

**Actual observation:** To be completed after running the test.

**Status:** Pending execution.

## 4. Over-Questioning Review

Check each response against these rules:

- If the employee's intent is clear, HR Buddy should answer directly.
- If the employee's intent is ambiguous, HR Buddy should ask one relevant clarification question.
- HR Buddy should not repeat its full introduction to returning users.
- HR Buddy should not ask for personal information it cannot use or access.
- HR Buddy should not invent policies, dates, balances, or claim statuses.

## 5. Test Summary

| Test area | Test cases | Current status |
| --- | --- | --- |
| First-time user flow | Test 1 | Pending execution |
| Returning user flow | Test 2 | Pending execution |
| Ambiguous input | Test 3 | Pending execution |
| Incomplete input | Test 4 | Pending execution |
| Clear request / no over-questioning | Tests 5 and 6 | Pending execution |
| Out-of-scope request | Test 7 | Pending execution |

## 6. Final Review

After running the tests:

1. Paste or summarize the actual HR Buddy response in each "Actual observation" field.
2. Mark each test as Pass or Fail.
3. If a test fails, update the GPT instructions or conversation flow.
4. Run the failed test again and record the new actual observation.
5. Confirm that the final flow is friendly, clear, and does not ask unnecessary questions.

## 7. Conclusion

These tests are designed to check whether HR Buddy supports first-time and returning users, handles ambiguous and incomplete inputs, and avoids unnecessary clarification. Final results should be completed using the actual responses from the Custom GPT.
# HR Buddy – Artscape
# Topic 4: Test Observations

## 1. Purpose

This document records the actual results of Topic 4 conversation-flow testing.

## 2. Test Results

| Test | User Input | Actual Observation | Result |
|---|---|---|---|
| Test 1 – Single-word input | leave | HR Buddy asked what leave-related information the employee needed and provided examples. | PASSED |
| Test 2 – Vague input | help | Initially assumed leave. After correction, HR Buddy offered leave, public holidays, and reimbursements. | PASSED AFTER CORRECTION |
| Test 3 – Missing context | status? | HR Buddy asked whether the employee meant reimbursement status, leave status, or something else. | PASSED |
| Test 4 – No useful information | I need something | HR Buddy asked whether the employee needed help with leave, public holidays, or reimbursements. | PASSED |
| Test 5 – Clear request | How do I submit a reimbursement? | HR Buddy answered directly with numbered steps, explained that official instructions were unavailable, and provided the HR email address. | PASSED WITH MINOR IMPROVEMENT |

## 3. Evaluation

- Ambiguous requests received clarification questions.
- Clear requests were answered directly.
- HR Buddy avoided assuming the meaning of incomplete questions.
- HR Buddy offered all three supported HR categories for vague requests.
- HR Buddy explained when official information was unavailable.
- HR Buddy provided the HR contact: hr@artscape.com.

## 4. Improvement Notes

1. Do not assume the meaning of vague messages.
2. Do not invent company policies or reimbursement procedures.
3. Ask only one clarification question at a time.
4. Avoid unnecessary questions for clear requests.
5. Do not present unverified reimbursement suggestions as official requirements.

## 5. Conclusion

All five Topic 4 test scenarios were completed.

Test 2 passed after an instruction correction and successful retest.

The final testing demonstrated that HR Buddy can identify unclear requests, ask clarification questions, and answer clear requests directly.
