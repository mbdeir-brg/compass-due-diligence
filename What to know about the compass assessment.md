When software is the main reason for the investment, a serious buyer typically conducts **product and technology due diligence**, supported by **cybersecurity diligence** and **intellectual-property/legal diligence**. This is substantially more than reviewing a product demonstration or checking whether the company has documented policies. The purpose is to determine whether the technology can support the investment’s expected growth, profitability, and long-term value. [Bain](https://www.bain.com/industry-expertise/private-equity/tech-due-diligence/?utm_source=chatgpt.com)

The central question is:

> **“Are we investing in a software asset that the company owns, can reliably operate and improve, and can grow profitably—or are there hidden problems that will require substantial spending after we invest?”**

For Helen, the application catalog, architecture diagrams, and engineering policies you have been preparing are useful starting points. The next layer is **evidence that the software and operating practices match those descriptions**.

## 1. Who conducts the review?

The investment professionals do not necessarily inspect the software themselves. They may bring in a technology operating partner, former CTO, specialist technical-diligence firm, or consulting team. Security specialists can examine vulnerabilities and controls, while intellectual-property counsel examines ownership, licensing, and infringement exposure. Some providers cover several of these areas; others perform narrowly scoped code or security audits. [Black Duck](https://www.blackduck.com/solutions/mergers-and-acquisitions.html?utm_source=chatgpt.com)

You should therefore prepare for both an executive discussion about the investment case and technical discussions about how the platform actually works. The review connects those two levels: technical findings should explain consequences for revenue, costs, growth, or risk—not merely identify engineering imperfections. [Bain](https://www.bain.com/insights/tech-due-diligence-global-private-equity-report-2022/)

## 2. What they examine

The following is a practical breakdown of the principal areas, with examples of the evidence that can support each one.

| Area | What the buyer wants to establish | Examples of supporting evidence |
|---|---|---|
| **Product maturity and differentiation** | Does the product deliver what management claims? Is it meaningfully different from alternatives, and can the roadmap sustain that advantage? | Product demonstrations, feature inventory, roadmap, customer use cases, and a clear distinction between production capabilities and planned features. [EY](https://www.ey.com/en_gl/services/strategy-transactions/mergers-acquisitions-due-diligence) |
| **Architecture and scalability** | Can the platform support the growth assumed in the investment? Where are the constraints, integration difficulties, and dependencies? | Architecture and data-flow diagrams, service dependencies, capacity measurements, performance results, and architectural decisions. [PwC](https://www.pwc.com/us/en/services/consulting/deals/strategy-value-creation/ai-technology-diligence.html?utm_source=chatgpt.com) |
| **Source-code quality and maintainability** | Can engineers safely understand, modify, test, and extend the software? What maintenance burden is hidden in the code? | Repository access, automated analysis, selected manual code reviews, dependency inventories, and findings tied to important business functionality. [Black Duck](https://www.blackduck.com/services/open-source-software-audit.html) |
| **Security and privacy** | What could expose customer data, interrupt service, or create contractual and regulatory liability? Are controls actually implemented? | Security assessments, vulnerability findings and remediation records, incident history, access controls, and applicable independent assurance reports. [EY](https://www.ey.com/en_gl/services/strategy-transactions/mergers-acquisitions-due-diligence) |
| **Intellectual property and third-party rights** | Does the company own its proprietary technology and have adequate rights to the components it licenses? | Employee and contractor agreements, IP assignments, patent records, commercial licenses, and an inventory of open-source components and obligations. [Cooley](https://www.cooley.com/services/practice/intellectual-property-due-diligence/in-depth?utm_source=chatgpt.com) |
| **Development and release practices** | Is software developed through a repeatable, controlled process that reduces vulnerabilities and addresses problems after release? | Development standards, review records, testing evidence, release records, and vulnerability-response procedures. [NIST Computer Security Resource Center](https://csrc.nist.gov/Projects/ssdf?utm_source=chatgpt.com) |
| **Reliability and operational resilience** | Can the company keep the service running and recover from failures as it grows? | Availability measurements, major-incident reviews, recovery plans, restoration results, and operational dependencies. [EY](https://www.ey.com/en_au/insights/strategy-transactions/software-m-a-tech-due-diligence-for-future-proof-deals) |
| **Engineering organization** | Does the organization have the skills, capacity, and leadership needed to execute? Is it overly dependent on particular people or suppliers? | Organization chart, responsibilities, staffing plans, outsourcing arrangements, and technology budgets. [PwC Belgium](https://www.pwc.be/en/services/deals/technology-due-diligence.html?utm_source=chatgpt.com) |
| **Technical debt and future investment** | What must be repaired, modernized, or replaced, and how will that affect cost and delivery? | A technical-debt register, modernization estimates, maintenance backlog, and the impact of that work on future development. [PwC](https://www.pwc.co.uk/industries/insights/demystifying-technical-debt-for-deals.html) |
| **AI capability and exposure, where relevant** | Are AI capabilities genuinely useful and operationally mature? What are their dependencies, costs, governance requirements, and data risks? | Actual use cases, evaluations, model and service dependencies, data flows, costs, and governance evidence—not just an AI roadmap. [PwC](https://www.pwc.com/us/en/services/consulting/deals/strategy-value-creation/ai-technology-diligence.html?utm_source=chatgpt.com) |

Two areas deserve particular emphasis.

**First, ownership is separate from possession of the source code.** Having the repositories, paying the developers, or having confidentiality agreements does not by itself resolve every ownership question. For contractor-created work, the wording of the IP assignment matters. Counsel should examine the chain of ownership, including work performed through development firms or subcontractors and the applicable jurisdictions. [Cooley](https://www.cooley.com/protect-pages/2020/03/what-do-you-absolutely-need-in-your-contractor-agreements)

**Second, growth claims must be translated into engineering requirements.** “We can add many more customers” is not the same as demonstrating that the platform, delivery organization, and cost structure can support that expansion. Good diligence tests the connection between the commercial forecast and the technology needed to achieve it. [EY](https://www.ey.com/en_au/insights/strategy-transactions/software-m-a-tech-due-diligence-for-future-proof-deals)

For example, I would test a hypothetical claim that Helen can expand from its current deployment base to many more health systems by asking: Does onboarding require configuration or custom development? How much engineering work is required per tenant? What happens to hosting, support, database maintenance, and release-management costs?

## 3. What the review looks like in practice

A useful way to anticipate the engagement is to think of it as **document review, technical workshops, hands-on verification, and follow-up on discrepancies**. Specialist diligence providers describe examining documents and repositories, testing management claims against evidence, and translating findings into implications for the transaction. [Thought Source Consulting](https://www.thoughtsourceconsulting.com/technical-and-product-due-diligence/)

### Document review and management discussions

The reviewers first need a coherent picture of the product, its architecture, the development organization, and the future roadmap. Discussions with management and technical staff help them understand both the system’s strengths and the assumptions behind future plans. This is not limited to technology: product, commercial, and financial diligence should inform one another. [Bain](https://www.bain.com/industry-expertise/private-equity/tech-due-diligence/?utm_source=chatgpt.com)

For preparation, I would be ready to walk through questions such as:

- **“Show us one important customer workflow from the mobile application through the backend and back to the user.”**
- **“Show us how a recent change went from requirement to production, including review, testing, approval, and deployment.”**
- **“What would prevent you from delivering the next year’s roadmap, and what additional investment would remove those constraints?”**

These are illustrative questions, not a claim that every buyer uses the same questionnaire.

### Source-code and security examination

**Yes, they may inspect the actual source code.** The scope can include automated scanning, expert review of selected code, software-composition analysis, architecture assessment, and examination of development processes. A separately scoped penetration test may examine the running application’s security, including business-logic and authorization weaknesses. These are different activities; one does not substitute for all the others. [Black Duck](https://www.blackduck.com/services/open-source-software-audit.html?utm_source=chatgpt.com)

You should not assume that reviewers will manually read every line. Ask the buyer to specify which repositories, components, environments, and tests are in scope, and how findings will be validated.

For Helen, I would propose particular attention to tenant selection and authorization, privileged administration, database access, caching, message processing, and the paths that handle sensitive information. That is a suggested risk-based scope, not a finding that those areas are defective.

### Controlled access—not unrestricted access

A third-party audit can allow the buyer to receive findings while protecting the seller’s proprietary code. This is one reason specialist firms are used in software transactions. [Black Duck](https://www.blackduck.com/solutions/mergers-acquisitions.html?utm_source=chatgpt.com)

My recommendation would be to agree on confidentiality, access restrictions, permitted scanning tools, retention of copied materials, and deletion obligations before granting access. Use sanitized demonstrations where possible. Do not treat a diligence request as a reason to hand over production credentials or unrestricted patient data.

## 4. They will look beyond policies to evidence

For the work you have been doing on Helen’s documentation, this is the most important distinction:

> **A policy describes what is required. Configuration and operational records help establish what actually happens.**

For example, GitHub supports required approvals and status checks, but also has settings governing exceptions and bypasses. Therefore, a statement that “all changes require review” should be checked against both repository settings and actual merge history. [GitHub Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule?gt=\&utm_source=chatgpt.com)

I would prepare an evidence matrix like this:

| Statement in the documentation | Evidence I would prepare to substantiate it |
|---|---|
| **“Code review is mandatory.”** | Current branch/ruleset configuration, applicable bypass permissions, and representative pull requests showing the required reviews before merge. |
| **“QA certifies releases.”** | The release’s test plan, executed test results, unresolved-defect assessment, QA approval, and identification of the exact build approved. |
| **“Developers cannot independently deploy to production.”** | Production permissions, deployment-pipeline permissions, service-account privileges, and representative approval and deployment records. |
| **“Backups support disaster recovery.”** | Backup configuration and job history, plus evidence of a restoration exercise and the recovery time actually achieved. |
| **“Tenants are isolated.”** | The design explanation, implementation walkthrough, and tests showing that one tenant cannot access another tenant’s information through relevant application paths. |
| **“Vulnerabilities are managed.”** | Findings linked to prioritization, assigned ownership, remediation, verification, or explicitly approved residual risk. |

This table is my suggested preparation framework—not a universal mandatory checklist.

For your Qase materials, for example, I would demonstrate a complete chain:

**Requirement → test case → execution against an identified build → result → defect or acceptance → release decision.**

Likewise, I would distinguish clearly among **proposed**, **approved**, **implemented**, and **supported by operating evidence**. A recently approved policy can be legitimate and valuable without establishing that the process operated throughout the prior year.

The practical objective is not to make every document sound mature. It is to make every material statement accurate and supportable.

## 5. What the buyer does with the findings

The findings should influence the investment decision and the plan after closing. Technology diligence can identify opportunities as well as risks: a stronger architecture, a better development process, or a more achievable integration approach can improve the investment case. [Bain](https://www.bain.com/industry-expertise/private-equity/tech-due-diligence/?utm_source=chatgpt.com)

A useful finding should answer:

**What is the issue? What evidence supports it? What business outcome does it threaten? What would remediation require? How certain is the estimate?**

For example, compare these two hypothetical findings:

> **Weak:** “The database architecture needs improvement.”

> **Useful:** “The current tenant-upgrade process requires manual intervention. Under the proposed customer-growth plan, this would increase release effort and operational risk. Investment in migration automation and verification should be included in the operating plan.”

The second finding is actionable because it connects an engineering condition to the buyer’s growth assumptions.

Technical debt does not automatically make a company unattractive. The important questions are its extent, business impact, and remediation cost. PwC explicitly describes how deferred engineering work can affect valuation, scalability, security, and future spending—and how understanding those costs can distinguish an acceptable investment from an unsuitable one. [PwC](https://www.pwc.co.uk/industries/insights/demystifying-technical-debt-for-deals.html)

Depending on the findings, the buyer may proceed as planned, revise its financial assumptions, require particular issues to be resolved, or negotiate contractual protection. IP and commercial diligence findings can affect both valuation and transaction structure; the specific protections belong with transaction counsel. [www.hlc.com](https://www.hlc.com/en/service/ip-in-corporate-transactions?utm_source=chatgpt.com)

**Acquiring a minority interest does not eliminate the underlying technology questions.** The investor still depends on the company’s ability to preserve and grow the software’s value. The appropriate access, commitments, and protections need to be tailored to that transaction rather than copied from a full-acquisition checklist.

## 6. What I would prioritize for Helen

Based on the platform you have described, I would organize preparation around the following demonstrations. These are priorities I recommend—not an assessment of Helen’s current control effectiveness.

### A. Demonstrate tenant isolation end to end

Do not stop at “each tenant has a separate database.”

Show how the application establishes the user’s identity and permitted tenant, how the backend validates access, and how that context is preserved through databases, caches, queues, files, real-time projections, and reporting.

I would also explain the trust model for SSO and QR-code workflows: what each mechanism establishes, what it does not establish, and where authorization is enforced.

The central demonstration should answer: **“What prevents someone from changing a tenant identifier and receiving another tenant’s data?”**

### B. Demonstrate a reproducible release

Choose a representative release and show the connection between the source revision, build, QA evidence, approval, deployment, and customer-facing version.

For Helen, I would include mobile distribution and per-tenant database changes, not just backend deployment. Explain how you know which version is installed or deployed, how compatibility is maintained, and what happens when a rollout is incomplete.

The customer-facing application catalog can remain scoped as you intended. I would keep a **separate operational inventory** of internal tools required to build, deploy, test, and support the platform.

### C. Demonstrate the healthcare data boundary

Map what sensitive data Helen receives, where it travels, where it is stored, and which third parties process it. Include logging, analytics, notifications, and AI services where applicable—not only the primary database.

Where HIPAA applies, using a major cloud provider does not replace the company’s own risk analysis and safeguards. HHS guidance addresses the need for appropriate business associate agreements and for covered entities and business associates to assess the risks to the electronic protected health information they handle. [HHS.gov](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html?utm_source=chatgpt.com)

I would have privacy/security counsel validate the applicable obligations and contractual permissions rather than treating a platform diagram as proof of compliance.

### D. Demonstrate continuity and ownership

Show that another qualified engineer can understand the system, build it, deploy it through authorized processes, and respond to an incident without relying entirely on one person’s memory.

Separately, have counsel validate the ownership records for founders, employees, contractors, and development suppliers. IP diligence expressly examines employee and consultant agreements and possible competing ownership claims. [Cooley](https://www.cooley.com/services/practice/intellectual-property-due-diligence/in-depth?utm_source=chatgpt.com)

For this preparation, I would also verify that critical repositories, cloud accounts, domains, signing assets, and distribution accounts are under appropriate company control.

### E. Demonstrate the economics of adding a customer

Prepare a worked example of onboarding another health system: configuration effort, integration work, hosting, support, maintenance, and any customer-specific development.

This matters because technology diligence includes assessing hosting costs relative to revenue and growth—not simply whether the system is technically capable of running. [EY](https://www.ey.com/en_gl/services/strategy-transactions/mergers-acquisitions-due-diligence)

## 7. How I would prepare now

I would assemble **three connected items**, rather than spend all the preparation effort on a large narrative document:

1. **An accurate platform overview:** what exists, what is proprietary, how it works, and what is planned.
2. **An indexed evidence room:** records supporting the important claims, with dates, scope, and responsible owners.
3. **A candid gap-and-investment register:** known issues, business impact, current mitigation, proposed action, estimated effort or cost, and ownership.

As a starting exercise, select one recent release, one resolved vulnerability, one production incident, and one restoration exercise—where those records exist—and see whether the team can reconstruct the complete evidence trail. Missing evidence should be recorded as a gap, not reconstructed as though it existed historically.

**The strongest position is not “our software has no problems.” It is “we can substantiate what we own and have built, show how we operate it, identify the limitations honestly, and explain what investment is needed next.”** That is the difference between presenting software and making the software investment understandable.