# Lab 05 · Implementing governance and security hardening in Azure

### Watch me build this lab!
🎬 [Watch the video walkthrough on Loom](https://www.loom.com/share/ac4a04f965b14457be304f3444bb25e7)

**Pablo Molina Chemali** · Cloud security portfolio  
Based on *Implementing Governance and Security Hardening* by Jhante Charles.

If Azure blocks a deployment, how do I know whether to review the user's access or change the deployment itself? I designed my walkthrough around two requests in the same resource group. A junior developer tries to create a storage account. An authorized operator then tries to deploy a virtual machine outside the approved size list. Both requests should fail, for different reasons.

**If an approved resource starts costing more than expected, who gets the warning and what should they check first?** I use a monthly budget to connect a technical decision to the person responsible for investigating it.

## Architecture

```mermaid
flowchart TD
    dev["Microsoft Entra ID · Junior Developer"]
    op["Operator with VM deployment permissions"]
    subgraph lab["Resource group · rg-lab05-gov-pablo"]
        reader["Azure RBAC · Reader"]
        policy["Azure Policy · Restrict-VM-Sizes"]
        view["View resource settings"]
        write["Storage account creation denied"]
        allowed["Approved size passes size rule"]
        blocked["Unapproved size denied"]
        budget["Cost Management · $50 monthly budget"]
        reader -->|"Read"| view
        reader -->|"Write permission missing"| write
        policy -->|"Standard_B1s or Standard_B1ms"| allowed
        policy -->|"Standard_D2s_v3"| blocked
    end
    dev -->|"Storage account request"| reader
    op -->|"VM validation request"| policy
    budget -->|"$40 actual or $50 forecast"| email["Email recipient"]
```

The diagram shows two test paths and an independent cost alert. The Entra account belongs to the directory. Its Reader assignment, the VM policy and the budget all use the lab resource group as their scope. The VM tests stop at validation.

## Reproduce the lab

Use a sandbox subscription and two browser sessions. The setup account needs permission to create an Entra user, create a resource group, assign Azure roles and policies, validate VM deployments, and manage budgets. Directory administration and Azure resource permissions are granted separately. Replace `pablo` with your own suffix and use your tenant's verified domain.

### 1. Give the junior developer read access

1. In **Azure portal → Resource groups → Create**, choose your lab subscription, enter `rg-lab05-gov-pablo`, and select **East US**.
2. In **Microsoft Entra ID → Users → New user**, create **Junior Developer** with the sign-in name `junior-dev-pablo@<tenant>.onmicrosoft.com`. Keep the temporary credentials private.
3. Open the resource group and select **Access control (IAM) → Add → Add role assignment**. Choose **Reader**, select the test user, review the scope, and assign.
4. Use **Check access** to inspect direct, group and inherited assignments. Reader grants visibility into resource settings. Another assignment can still grant write access.

### 2. Test the permission boundary

In a private browser window, sign in as the junior developer and complete any required password change or MFA enrollment. Open the lab group and verify that its overview is readable. Try to create a storage account there using a valid, available name. Stop at **Review + create** or at the first access restriction.

**Expected evidence.** Azure may disable creation, display an access warning, or return `AuthorizationFailed`. For a specific denial, look for the storage account write operation and the lab scope. A naming error says nothing about the user's permissions. If the portal lets you continue, check effective permissions before drawing a conclusion.

### 3. Restrict VM sizes and test both outcomes

Return to the setup session. In **Policy → Assignments → Assign policy**, use these values.

| Setting | Value |
|---|---|
| Scope | Lab subscription → `rg-lab05-gov-pablo` |
| Built-in definition | Allowed virtual machine size SKUs |
| Assignment | `Restrict-VM-Sizes` |
| Allowed sizes | `Standard_B1s`, `Standard_B1ms` |
| Enforcement | Enabled, with the built-in Deny effect |

Save the assignment and allow time for it to propagate. Use an account with VM deployment permissions so an RBAC denial cannot mask the policy test.

In **Virtual machines → Create**, select the lab group, choose Ubuntu Server, enter `vm-policy-test`, and complete the required fields. At **Review + create**, inspect the validation details. Repeat with only the size changed. Stop before the final **Create** button in both cases.

| Size | Expected result | Evidence to look for |
|---|---|---|
| `Standard_D2s_v3` | Denied by the size policy | The error names `Restrict-VM-Sizes` or its assignment ID, often alongside `RequestDisallowedByPolicy`. |
| `Standard_B1s` | Passes this size rule | The assignment raises no size denial. Other validation checks can still fail. |

**If B-series is unavailable in East US**, check the subscription's regional quota and size availability. Try the other approved size or a region offering both test sizes. If necessary, document a substitute approved size in the assignment and repeat both tests in the same group. A quota error alone cannot establish that the policy worked.

### 4. Put a person in charge of the cost alert

Open the lab group and select **Cost Management → Budgets → Add**. If you open Cost Management separately, confirm the scope shows the lab group. Create `Monthly-Lab-Budget` for **$50 USD**, choose **Billing month**, and set expiration one year out. Add a monitored email address and save both conditions.

| Alert | Threshold | What prompts a review |
|---|---:|---|
| Actual | 80% · $40 | Recorded spending reaches the warning threshold. |
| Forecasted | 100% · $50 | Projected spending is on course to reach or exceed the monthly budget. |

Reopen the budget and verify the scope, amount, thresholds and recipient. The saved configuration establishes where Azure should send alerts. Confirming delivery requires a received notification. Cost data can lag, and resources keep running after an alert.

## How I would investigate unexpected spending

Suppose the forecast reaches $50 even though every VM uses an approved size. I would open **Cost analysis**, filter to the lab group and group charges by resource. I would compare the largest increase with the **Activity log** for the same period and check the deployment time and caller with the resource owner. Several approved VMs left running could explain the increase. An unfamiliar deployment would warrant escalation for review.

## How this relates to NIST CSF 2.0

| Function | Connection to this exercise |
|---|---|
| Govern | Define approved VM sizes and identify who reviews cost alerts. |
| Identify | Review the test identity, its effective permissions and the resources in scope. |
| Protect | Limit the developer's permissions and deny unapproved VM sizes. |
| Detect | Treat an unexpected cost trend as a signal to investigate alongside other evidence. |
| Respond | The proposed investigation above describes how I would triage the signal. |
| Recover | A recovery exercise would require restoring a service and verifying it works. This lab ends with routine cleanup. |

## Cleanup

Close the private session. Verify the lab group contains only disposable resources, remove the lab budget and policy assignment, and delete the group. In Entra ID, delete the dedicated test user separately. Confirm the group and test account have disappeared from their respective active lists.

## References

- [Microsoft Learn · Azure role-based access control](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Microsoft Learn · Built-in Azure Policy definitions](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)
- [Microsoft Learn · Create and manage Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [NIST · Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
