# Short Responses

For this short response assignment, aim to write a response with the following
qualities (your instructor will give you feedback on these areas):

- [ ] Addresses all parts of the prompt
- [ ] Accurately uses relevant technical terminology
- [ ] Is free of grammar and spelling mistakes (double check with Grammarly!)
- [ ] Uses markdown to enhance readability (preview in VS Code with
      Command/Control + Shift + V)
- [ ] Is easy to comprehend

Write your response in the space provided. Make sure to preview your markdown
to check how it is rendered before submitting.

## Question 1

Boro Bikes rents bikes across the borough. Riders pay 25 cents a minute, and receive an invoice after each ride. Mechanics keep the fleet working, and they repair broken bikes first.

A teammate has drafted one class for the whole system, and has asked you to review it before anyone writes the code:

```mermaid
classDiagram
    class BoroBikes {
        -_bikes: list
        +add_bike(serial) None
        +fleet_size() int
        +invoice_total(minutes) float
        +invoice_text(minutes, name) str
        +repair_priority(serial) str
        +schedule_for(name, days) str
    }
```

- `_bikes` holds the serial number of every bike in the fleet.
- `add_bike(serial)` adds a bike to the fleet.
- `fleet_size()` returns how many bikes are in the fleet.
- `invoice_total(minutes)` returns what a ride of that many minutes costs.
- `invoice_text(minutes, name)` returns the message a rider receives after a ride, such as `'Ana owes 10.0'`.
- `repair_priority(serial)` returns `'urgent'` or `'normal'`, to tell mechanics which broken bikes to repair first.
- `schedule_for(name, days)` returns a mechanic's work schedule, such as `'Sam works 2 days'`.

How would you change this design? Describe the design you would recommend instead, in words or as a diagram.

Explain why you decided to make those changes: describe the questions you asked yourself as you read the diagram, and what each answer told you.

Use the term **responsibility** in your response.

### Your Response

[Write your response here]
