# Aangan Capital – Loan Against Property Voice Agent

## Project Overview

This project implements an AI-powered voice agent using **Retell AI** for Aangan Capital's Loan Against Property (LAP) offering.

The voice agent, Ananya, interacts with existing customers, explains the pre-approved LAP offer of up to **₹75 lakh**, and performs an initial eligibility screening by collecting relevant customer and property details.

The agent is designed to provide a natural conversational experience while following the defined eligibility criteria and routing eligible customers for further assistance.

## Platform Used

- **Voice AI Platform:** Retell AI
- **Agent Name:** Ananya
- **Company:** Aangan Capital
- **Use Case:** Loan Against Property (LAP) eligibility screening

## Key Features

- Natural, conversational customer interaction.
- Initial eligibility screening based on property and financial details.
- Support for English and Hindi conversations.
- Identification of agricultural properties as ineligible.
- Verification of property ownership and original document availability.
- Loan amount validation against the ₹75 lakh offer limit.
- Income verification based on bank-deposited income.
- Loan tenure validation between 3 and 15 years.
- Routing of existing-loan or balance-transfer enquiries to a specialist.
- Handoff of eligible customers for further assistance.

## Eligibility Screening Criteria

The agent collects and evaluates the following details:

| Criteria | Requirement |
|---|---|
| Property Type | Residential, commercial, or industrial |
| Ownership | Sole or joint ownership |
| Documents | Original property documents must be available |
| Loan Amount | Up to ₹75 lakh |
| Occupation | Salaried or self-employed |
| Income | Income should be deposited in a bank account |
| Loan Tenure | 3–15 years |
 
Agricultural properties and cash-only income cases are treated as ineligible under the defined screening criteria.

## Conversation Flow

1. Greet the customer and introduce the voice agent.
2. Explain the pre-approved Loan Against Property offer.
3. Collect property type and ownership details.
4. Confirm availability of original property documents.
5. Ask the requested loan amount.
6. Collect occupation and income details.
7. Ask for the estimated property market value.
8. Confirm the required loan tenure.
9. Evaluate the collected information against the eligibility criteria.
10. Route eligible customers for further assistance.

## Testing and Validation

The agent was tested using multiple customer scenarios to evaluate its responses and eligibility decisions.

Test scenarios included:

- Eligible residential property customer.
- Hindi-speaking eligible customer.
- Agricultural property disqualification.
- Cash-income disqualification.
- Loan request exceeding ₹75 lakh.
- Customer without original property documents.
- Joint property ownership.
- Property value clarification.
- Shop property valuation and tenure discussion.

Testing helped identify improvement areas, particularly in collecting co-owner details and clarifying property valuation.

## Repository Structure

```text
Aangan-Capital-LAP-Voice-Agent/
│
├── README.md
│
├── prompts/
│   └── Aangan_Capital_LAP_Final_Retell_System_Prompt.docx
│
├── test-evidence/
│   ├── Aangan_Capital_LAP_Test_Report.docx
│   └── transcripts/
│       └── Aangan_Capital_All_Call_Transcripts.docx
│
└── recordings/
    └── Call recordings are provided in the shared Google Drive folder.
```

## Important Notes

- The agent performs initial screening only; it does not provide final loan approval.
- Final eligibility and loan sanction are subject to Aangan Capital's verification process.
- The agent does not promise interest rates, disbursement, or specific callback timings.
- Call recordings and transcripts are shared separately through the Google Drive evidence folder.

## Deliverables

- Retell AI voice agent.
- System prompt.
- Call recordings.
- Conversation transcripts.
- Test report documenting scenarios and observations.

## Author

**Poorvika N P**  
Information Science and Engineering Student
