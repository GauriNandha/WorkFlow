# BPMN Exercise 1 — Project Report

## 1. Introduction
This project models the three scenarios provided in Exercise 1 using basic BPMN building blocks: Start Events, Tasks, Exclusive Gateways, Sequence Flows, alternative paths, and End Events.

## 2. Scenario 1 — Employee Leave Approval
The process starts when an employee submits a leave request. The HR system checks the leave balance. If sufficient balance is available, the request goes to the manager. An approval updates the leave balance and sends an approval notification. A rejection sends a rejection notification. If the balance is insufficient, an insufficient-balance notification is sent. Each outcome ends the process.

**Flow:** Start → Check leave balance → XOR balance?
- No → Insufficient-balance notification → End
- Yes → Send to manager → XOR manager approves?
  - Approved → Update leave balance → Approval notification → End
  - Rejected → Rejection notification → End

## 3. Scenario 2 — Online Purchase Order Processing
The process starts when a customer places an order. Product availability is checked. An unavailable product produces an out-of-stock notification and ends the process. An available product proceeds to payment. Successful payment leads to confirmation, preparation, shipping and shipping confirmation. Failed payment sends a failure notification and ends the process.

**Flow:** Start → Check availability → XOR available?
- No → Out-of-stock notification → End
- Yes → Process payment → XOR payment successful?
  - Failed → Payment-failure notification → End
  - Successful → Confirm order → Prepare product → Ship order → Shipping confirmation → End

## 4. Scenario 3 — IT Service Request
The process begins when an employee reports an IT problem. The employee submits the request, the help desk registers it and checks severity. Low severity is assigned to a support technician; high severity is assigned to a senior technician. The technician investigates the problem. If it can be resolved internally, it is fixed. Otherwise it is escalated to an external service provider. The request status is then updated and a resolution notification is sent.

**Flow:** Start → Submit request → Register → Check severity → XOR severity?
- Low → Support technician
- High → Senior technician
→ Investigate → XOR can resolve internally?
- Yes → Fix problem
- No → Escalate externally
→ Update status → Resolution notification → End

## 5. Conclusion
The three models show complete process flows with decision points and alternative paths. The editable BPMN files are provided so they can be opened and reviewed in a BPMN modeler such as Camunda Modeler.
