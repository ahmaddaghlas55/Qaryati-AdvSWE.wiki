A contributor submits a village fact with the required provenance. A verifier or administrator reviews proposed facts subject to independent-review rules. Public reads expose verified facts and permitted superseded history. Proposed, rejected and disputed facts remain outside ordinary public results. [Workflow rules and public visibility](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/domain-workflows.md)

```mermaid
flowchart LR
    Proposal["Contributor proposes a fact"] --> Review["Independent review"]
    Review --> Verify["Verify"]
    Review --> Reject["Reject"]
    Review --> Dispute["Mark disputed"]
    Verify --> Publish["Publish verified fact"]
    Verify --> Prior["Supersede previous fact when applicable"]
    Verify --> Audit["Record review audit entries atomically"]
    Reject --> Audit
    Dispute --> Audit
```
.
When replacing a published fact, the transaction locks the relevant records, supersedes the current fact and promotes the replacement in the order required by uniqueness constraints. Both changes are audited atomically. Soft deletion and restoration operate separately from the review-status lifecycle. Provenance and permitted historical relations remain available through the relevant public views. [Review policy ADR](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/adr/0009-roles-and-verification-workflow.md) · [Audit design ADR](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/adr/0004-append-only-audit-log.md)

The live seed supplies names and population data. Some historical or geographic collections return valid empty lists on the demo. [Beita population](https://qaryati-academic-demo.onrender.com/api/v1/villages/beita/population).
