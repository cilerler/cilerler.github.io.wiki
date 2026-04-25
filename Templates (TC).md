# Test Cases Template

> **Template Purpose:** Document test cases for features, user stories, or system components to ensure comprehensive testing coverage and quality assurance.

---

## Timing & Lifecycle

Test Cases run in two phases against the build.

### Phase 1 — Draft (pre-implementation, build contract)

- **Trigger:** Acceptance criteria are finalized; technical design and any RFC / Design Doc are available.
- **Output:** This Test Cases document, populated with scenarios mapped 1:1 to every acceptance criterion plus anticipated edge cases and error paths.
- **Audience:** Developer — uses the TCs as the build contract. Every TC must be satisfiable by the implementation.
- **If a Test Plan exists for the release / project**, this TC document must align with the TP's scope, exit criteria, and approach. Add a link to the parent TP in **Document Metadata** below.

### Phase 2 — Implement (post-implementation, verification)

- **Trigger:** Developer implementation has passed code review.
- **Output:** Executable unit / integration tests covering every TC from Phase 1, plus any new TCs surfaced during implementation.
- **Updates during FAIL cycles:** This document and the executable tests are updated together when reviewer iterations occur.

### Why this order

Drafting Test Cases pre-implementation:
- Surfaces missing or ambiguous acceptance criteria *while they are still cheap to fix*.
- Gives the Developer an unambiguous "definition of done."
- Prevents the Tester from backfilling cases to match what was built (confirmation bias).

> See [Templates (TP)](../wiki/Templates-(TP)) for the higher-level Test Plan that may govern this set of Test Cases.

---

## Document Metadata

| Field | Value |
|-------|-------|
| **Feature/Story ID** | [Link to JIRA/ADO/GitHub Issue] |
| **Component/Module** | [e.g., Authentication, Payment Processing] |
| **Test Suite** | [e.g., Functional, Integration, E2E] |
| **Author** | [Your Name] |
| **Created** | [YYYY-MM-DD] |
| **Last Updated** | [YYYY-MM-DD] |
| **Status** | [Draft / Ready / In Review / Approved] |

---

## Feature/Story Overview

### Description
[Brief description of the feature or user story being tested]

### Acceptance Criteria
- [ ] [Acceptance criterion 1]
- [ ] [Acceptance criterion 2]
- [ ] [Acceptance criterion 3]

### Dependencies
- [List any system dependencies, services, or data requirements]
- [External APIs, databases, authentication services, etc.]

---

## Test Environment

| Element | Details |
|---------|---------|
| **Environment** | [Dev / QA / Staging / Prod] |
| **OS/Browser** | [Windows 11 / macOS / Chrome / Firefox] |
| **Test Data** | [Link to test data location or description] |
| **Credentials** | [Link to credential vault or description] |
| **Configuration** | [Any special config needed] |

---

## Test Cases

### TC-001: [Test Case Title]

| Field | Details |
|-------|---------|
| **ID** | TC-001 |
| **Priority** | [Critical / High / Medium / Low] |
| **Type** | [Functional / Integration / UI / Performance / Security / Regression] |
| **Preconditions** | [What must be true before test execution] |
| **Test Data** | [Specific data needed for this test] |

#### Steps
1. [Step 1 with specific action]
2. [Step 2 with specific action]
3. [Step 3 with specific action]

#### Expected Result
[Clear description of expected outcome]

#### Actual Result
[To be filled during test execution]

#### Status
[Not Run / Pass / Fail / Blocked / Skip]

#### Notes
[Any additional observations or comments]

---

### TC-002: [Test Case Title]

| Field | Details |
|-------|---------|
| **ID** | TC-002 |
| **Priority** | [Critical / High / Medium / Low] |
| **Type** | [Functional / Integration / UI / Performance / Security / Regression] |
| **Preconditions** | [What must be true before test execution] |
| **Test Data** | [Specific data needed for this test] |

#### Steps
1. [Step 1]
2. [Step 2]
3. [Step 3]

#### Expected Result
[Expected outcome]

#### Actual Result
[To be filled during test execution]

#### Status
[Not Run / Pass / Fail / Blocked / Skip]

#### Notes
[Additional observations]

---

## Negative Test Cases

### TC-N001: [Negative Test Case Title]

| Field | Details |
|-------|---------|
| **ID** | TC-N001 |
| **Priority** | [High / Medium / Low] |
| **Type** | [Negative / Error Handling / Validation] |
| **Preconditions** | [Setup required] |
| **Test Data** | [Invalid/edge case data] |

#### Steps
1. [Step to trigger error condition]
2. [Step to verify error handling]

#### Expected Result
[Expected error message or behavior]

#### Actual Result
[To be filled during test execution]

#### Status
[Not Run / Pass / Fail / Blocked / Skip]

---

## Edge Cases & Boundary Testing

### TC-E001: [Edge Case Title]

| Field | Details |
|-------|---------|
| **ID** | TC-E001 |
| **Priority** | [Medium / Low] |
| **Type** | [Boundary / Edge Case] |
| **Scenario** | [Description of edge condition] |

#### Steps
1. [Test with minimum values]
2. [Test with maximum values]
3. [Test with empty/null values]

#### Expected Result
[How system should handle edge cases]

#### Status
[Not Run / Pass / Fail / Blocked / Skip]

---

## Performance Test Cases

### TC-P001: [Performance Test Title]

| Field | Details |
|-------|---------|
| **ID** | TC-P001 |
| **Type** | Performance / Load / Stress |
| **Load** | [e.g., 100 concurrent users] |
| **Duration** | [e.g., 5 minutes] |
| **Success Criteria** | [e.g., Response time < 2s, 99.9% success rate] |

#### Scenario
[Description of load pattern and user behavior]

#### Expected Result
[Performance benchmarks and acceptance criteria]

#### Status
[Not Run / Pass / Fail]

---

## Security Test Cases

### TC-S001: [Security Test Title]

| Field | Details |
|-------|---------|
| **ID** | TC-S001 |
| **Type** | Security / Penetration / Authentication |
| **Risk Level** | [Critical / High / Medium / Low] |
| **Vulnerability** | [Type of security check] |

#### Steps
1. [Attempt unauthorized access]
2. [Test input validation]
3. [Verify security controls]

#### Expected Result
[Security measure should prevent unauthorized action]

#### Status
[Not Run / Pass / Fail]

---

## Test Coverage Matrix

| Feature Area | Test Cases | Critical | High | Medium | Low | Pass | Fail | Coverage % |
|--------------|------------|----------|------|--------|-----|------|------|------------|
| [Area 1] | TC-001, TC-002 | 1 | 1 | 0 | 0 | 2 | 0 | 100% |
| [Area 2] | TC-003, TC-004 | 2 | 0 | 0 | 0 | 1 | 1 | 50% |
| **Total** | **4** | **3** | **1** | **0** | **0** | **3** | **1** | **75%** |

---

## Traceability Matrix

| Test Case ID | Requirement/Story ID | Status | Comments |
|--------------|---------------------|--------|----------|
| TC-001 | REQ-001 | Pass | [Comments] |
| TC-002 | REQ-001 | Pass | [Comments] |
| TC-003 | REQ-002 | Fail | [Bug ID or issue link] |

---

## Test Execution Summary

### Overall Status
- **Total Test Cases:** [Number]
- **Executed:** [Number]
- **Passed:** [Number]
- **Failed:** [Number]
- **Blocked:** [Number]
- **Not Run:** [Number]
- **Pass Rate:** [Percentage]

### Test Cycle Information
| Cycle | Start Date | End Date | Tester | Environment | Results |
|-------|------------|----------|--------|-------------|---------|
| 1 | [Date] | [Date] | [Name] | [Env] | [Pass/Fail counts] |

### Critical Issues Found
1. **[Issue ID]** - [Brief description] - [Severity: Critical/High]
2. **[Issue ID]** - [Brief description] - [Severity: Critical/High]

### Blocker Issues
- [List any blockers preventing test execution]

---

## Automated Test Cases

### Automation Coverage
- **Automated:** [Number of test cases]
- **Manual:** [Number of test cases]
- **Automation %:** [Percentage]

### Automated Test Suite
```
Test Framework: [e.g., xUnit, NUnit, Jest, Cypress]
Test Location: [Repository path or link]
CI/CD Integration: [Pipeline name/link]
```

### Sample Automated Test
```csharp
[Fact]
public void TC001_UserCanLoginWithValidCredentials()
{
    // Arrange
    var username = "testuser@example.com";
    var password = "SecurePass123!";
    
    // Act
    var result = _authService.Login(username, password);
    
    // Assert
    Assert.True(result.IsSuccessful);
    Assert.NotNull(result.Token);
}
```

---

## Regression Test Suite

### Regression Scope
- [ ] Critical user flows
- [ ] Core business functionality
- [ ] Integration points
- [ ] Previously failed areas

### Regression Test Cases
| TC ID | Description | Last Run | Status |
|-------|-------------|----------|--------|
| TC-R001 | [Description] | [Date] | Pass |
| TC-R002 | [Description] | [Date] | Pass |

---

## Risk Assessment

| Risk Area | Likelihood | Impact | Mitigation | Owner |
|-----------|------------|--------|------------|-------|
| [Risk 1] | High/Med/Low | High/Med/Low | [Strategy] | [Name] |
| [Risk 2] | High/Med/Low | High/Med/Low | [Strategy] | [Name] |

---

## Sign-Off

### QA Sign-Off
- **QA Lead:** [Name]
- **Date:** [YYYY-MM-DD]
- **Signature:** [Approval indicator]
- **Comments:** [Any notes or conditions]

### Product Owner Sign-Off
- **Product Owner:** [Name]
- **Date:** [YYYY-MM-DD]
- **Signature:** [Approval indicator]
- **Comments:** [Any notes]

---

## Appendix

### Test Data Samples
```json
{
  "validUser": {
    "email": "test@example.com",
    "password": "ValidPass123!"
  },
  "invalidUser": {
    "email": "invalid@example.com",
    "password": "wrong"
  }
}
```

### Related Documents
- [Link to Requirements Document]
- [Link to Design Document]
- [Link to API Documentation]
- [Link to User Stories]

### Glossary
- **UAT:** User Acceptance Testing
- **E2E:** End-to-End
- **SUT:** System Under Test
- **DUT:** Device Under Test

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1 | [Date] | [Name] | Initial draft |
| 1.0 | [Date] | [Name] | First approved version |

---

**Template Version:** 1.0  
**Last Updated:** December 2025  
**Maintained By:** QA Team
