# ATS Engineering Assistant · Proposal preparation

Applications engineers often start a proposal with a short customer enquiry. They must decide what information is missing, find comparable equipment and keep the quotation and drawing consistent. This version brings those tasks into a single proposal workflow.

## A customer requests a paint booth

1. Capture the equipment type and dimensions. If the enquiry says only “paint booth”, the package builder can return a request for more information before producing documents.
2. Compare the interpreted requirement with historical records and engineering checks. Review missing inputs and any assumptions that could change the equipment selection.
3. Build a proposal package and compare its drawing and quotation against the same requirement. A reviewer can then decide which questions to send back to the customer.

## Why the review step matters

A complete-looking document can still contain unresolved engineering issues. The release assessment distinguishes an engineering draft, a proposal requiring customer review and a customer-ready result. It considers blockers and gaps separately. This gives reviewers a reason for the status and a place to start their review.

## Suggested demo

Try a request without dimensions, then supply them. Check whether the package response changes and whether the same dimensions appear across outputs. Trace a flagged issue back to its input before clearing it.

## Scope and limitations

Drawing generation is still under development. Treat output as proposal material. Fabrication approval, final pricing and engineering sign-off remain human responsibilities.

## Explore the implementation

- [Package assembly](backend/app/api/package.py)
- [Release decisions](backend/app/release_gate.py)
- [Drawing checks](backend/tests_drawing_qa.py)

[Return to the README](README.md)
