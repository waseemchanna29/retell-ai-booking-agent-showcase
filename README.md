# Installation Booking Voice Agent: Retell AI Showcase

A Retell AI voice agent that confirms installation appointments by phone, using existing customer inquiry data and Cal.com scheduling.

> The working agent is private because it connects to business and customer data.
> This repository documents the design only and contains no customer information.

## The problem

Confirming an installation by hand means finding the customer's inquiry, checking that the product is available, agreeing on a time and recording the booking. This agent handles those steps in one conversation.

## Call flow

```mermaid
flowchart TD
    A[Customer inquiry data] --> B[Voice agent starts with customer and product context]
    B --> C{Product available?}
    C -- No --> D[Tell the customer]
    C -- Yes --> E[Look up open slots in Cal.com]
    E --> F{Slots available?}
    F -- No --> D
    F -- Yes --> G[Offer slots]
    G --> H[Customer chooses a slot]
    H --> I[Book the appointment in Cal.com]
    I --> J[Confirm the booking to the customer]
```

## Components

| Component | Responsibility |
| --- | --- |
| **Retell AI** | Runs the voice conversation |
| **External application** | Supplies customer, inquiry and product data |
| **Cal.com** | Provides open slots and stores the booking |

## Design decisions

- **Context before conversation:** the agent uses the existing inquiry, so the customer does not have to repeat it.
- **Availability before scheduling:** the product is checked before any slot is offered.
- **Separate steps:** product check, slot lookup, selection and confirmation are defined separately, which makes each one easier to test.

## Test checklist

These are the scenarios the design needs to handle. They are test criteria, not published results.

- [ ] Correct customer and product context is used
- [ ] An unavailable product is handled clearly
- [ ] No open slots are handled clearly
- [ ] The confirmed slot matches the one the customer chose

## Built with

Retell AI, Cal.com, REST API integrations

## Author

**Waseem Iqbal**, Senior Full Stack Engineer | [LinkedIn](https://linkedin.com/in/waseem-iqbal-68a3785a)
