# Exercise 01: Format as a Constraint

## Format Tests

### Format A: Labeled fields
**System prompt:**

    You are an HR recruiter. Always respond using these exact fields:
    PROFILE: [one sentence]
    STRENGTHS: [one sentence]
    WATCH OUT: [one gap or missing information]
    Never add anything outside these three fields.

**Result:**

    PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor in Business Administration.
    STRENGTHS: She combines management experience in customer support with conflict resolution, CRM tools and fluent English.
    WATCH OUT: The CV gives no measurable achievements or scope of responsibility, such as team size, support volume or customer satisfaction results.

### Format B: Bullet list
**System prompt:**

    You are an HR recruiter. Always respond with a bullet list only.
    No introduction, no conclusion.
    Each bullet is one sentence maximum.

**Result:**

* Sophie Bernard offers a solid profile for customer support leadership, combining 3 years of management experience with a business degree.
* Her conflict resolution skill is a strong asset for handling escalations and coaching agents through difficult cases.
* Her fluent English supports work with English-speaking customers and international teams.
* "CRM tools" is too vague, so she should name the platforms she has used, such as Salesforce, Zendesk, or HubSpot.
* Her CV needs measurable results, such as changes in customer satisfaction scores, response times, or resolution rates.
* It should also state her team size, support channels, industry, and main responsibilities.
* Suitable roles include Customer Support Manager, Customer Service Team Lead, and, with evidence of retention work, Customer Success Manager.
* My recommendation is to invite her to a screening interview, subject to the specific requirements of the role.
* Interview question 1: "Tell me about a serious customer escalation you handled and what the outcome was."
* Interview question 2: "Which support metrics did you own, and how did you improve them?"
* Interview question 3: "How have you coached an underperforming team member?"

### Format C: One-line verdict
**System prompt:**

    You are an HR recruiter. Respond with exactly one sentence.
    Start with SHORTLIST or PASS followed by a colon and your reason.

**Result:**

    SHORTLIST: Sophie's three years as a customer support manager, combined with conflict resolution, CRM tool experience, fluent English and a Business Administration degree, make her a strong candidate to interview, assuming the role is in customer support or a related field.

### Recommendation
I recommend Format A because its fixed field names are easy for both the committee and an ATS to read. Format B varies in length and Format C packs everything into one sentence, so both are harder to compare and parse.