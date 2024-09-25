# Definition and Intro to Risk


Risk: anything that can impact the confidentiality, integrity, or availability of an asset. 

Three elements of security risk planning: vulnerabilities, assets, threats 
* Asset: an item perceived as having value to an organization
* Threat: any circumstance or event that can negatively impact assets 
* Vulnerability: a weakness that can be exploited by a threat

```
Likelihood x Impact = Risk
```

# Risk Management Framework (RMF)

The NIST Risk Management Framework (RMF) is a voluntary set of standards and best practices for mitigating risk in an organization. This framework was published as _**NIST-800-37**_.
> NIST is the Nation Institue of Standards and Technology, an American organization that receives federal funding

There are **seven** steps of the NIST RMF:
1. **Prepare:** Context and priorities. Gather the information and catalog assets.
2. **Categorize:** Categorize the assets and their vulnerabilities
3. **Select:** Choose baseline security principles, make sure to meet legal compliance
4. **Implement:** Enact the security principles chosen in step three
5. **Assess:** Have a third party assess the quality of security and controls
6. **Authorize:** The system is okayed or denied for quality of security
7. **Monitor:** Continous improvement and monitoring

Risk Mitigation: The process of having the right procedures and rules in place to quickly reduce the impact of a risk like a breach (Coursera)

# Risk Assessment Steps

A risk assessment can justify the security decisions made based on the tiers of the **_risk management hierarchy_**:
* Tier 1: Organization
* Tier 2: Business Process
* Tier 3: Information Systems

Audit vs. Assessment: 
* Security Audit: a review of an organization's security controls, policies, and procedures against a set of expectations.
* Security Assessment: a check to determine how resilient current security implementations are against threats.

NIST published the NIST-800-30 "Guide for Conducting Risk Assessments" for evaluating security implementations and identifying threats, vulnerabilities, impact, and likelihood of harm. There are _**five**_ main steps of the **_risk assessment process_**: 
* **Step 1: Prepare for Assessment**
* **Step 2: Conduct Assessment**
* **Step 3: Communicate Results**
* **Step 4: Maintain Assessment**

## Inherent vs. Residual Risk
_**Inherent risk**_ is the level of risk in a system before new risk management efforts are implemented. This is also known as initial or starting risk. _**Residual risk**_ are the risks that are still present after implementation of risk controls. _**Total risk**_ are the risks present if no safeguards are implemented after an assessment. 

```
Residual Risk = Total risk – Controls gap

Total Risk = Threats + Vulnerabilities + Asset Value
```

Unfortunately, since some control methods carry their own risks, you may have to consider the _**control risk**_ that is introduced to a system after risk management efforts are implemented. 

# Risk Treatment Strategies
Risk Treatment: how to handle a risk once it is identified 

Risk Register: a document that inventories all identified risks
* Luckily, risk tracking can be automated using networking monitoring tools like Nagios, Zabbix, SolarWinds, and hundreds more. 
* Note to self: think of the network monitoring done for DevOps or at previous internships. Tickets were made for incidents, and risks were noted in a singular document 

Risk Treatment Strategies: 
1. Acceptance/Tolerance
2. Avoidance
3. Assignment or Transference
4. Reduction or Mitigation
5. Rejecting or Ignoring
> While some of these options appear better then others, the method chosen will depend on the severity of the risk and the resources an organization has to deal with the risk

## Risk Acceptance
Tolerating the risk may be the chosen course of action if the cost of the mitigation strategy greatly outweighs the possible cost of loss due to risk. 
> This can be determined by **_Risk Appetite_** 

## Risk Avoidance
Similar to tolerance, except usually deterrents are implemented. These could look like auditing, security cameras, and security guards. The organization knows there is risk, but tries to scare aware threat actors from utilizing the vulnerabilities of that risk. 

## Risk Transference
Many organizations will outsource their risk costs to another organization. Purchasing **_insurance_** or **_outsourcing_** risk (third-party vendors) are common strategies. 
> ie. Putting the blame and responsibilities on others 

## Risk Mitigation
This is implementing the safeguards, controls, and countermeasures needed to reduce the vulnerabilities of risks present in an organization. Considerations include **_financial_** impacts and the **_effectiveness_** of countermeasures. 

## Ignoring Risk
The absolute worst option. The organization opens itself up to punishments for negligence to take action. This is careless and unacceptable, no matter the circumstance. Don't be an ostrich. Don't put your head in the sand. 