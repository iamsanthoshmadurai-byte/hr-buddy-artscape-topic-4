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
