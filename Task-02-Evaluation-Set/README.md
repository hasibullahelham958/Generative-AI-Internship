
# Task 2: Testing Prompts with an Evaluation Set

## Objective
Evaluate and compare two prompt versions for customer support message classification using a fixed test set of 25 messages.

## Method
- Selected 25 customer support messages.
- Assigned an expected category to each message.
- Tested Prompt Version 1 and Prompt Version 2.
- Compared AI outputs with the expected answers.
- Measured accuracy and format compliance.
- Identified common classification errors.

## Results

| Metric | Prompt Version 1 | Prompt Version 2 |
|---|---:|---:|
| Messages tested | 25 | 25 |
| Correct answers | 21 | 23 |
| Accuracy | 84% | 92% |
| Format breaks | 0 | 0 |

## Key Findings
Prompt Version 2 improved accuracy from 84% to 92%.

It fixed three errors but introduced one new error. Two errors remained:
- M030: A sarcastic complaint about delayed delivery.
- M046: A payment-related issue involving an automatically cancelled order.

## Conclusion
Using a fixed evaluation set makes prompt testing more reliable because both prompts are evaluated on the same messages and expected answers. It helps measure performance fairly, identify recurring mistakes, and improve prompts based on evidence.
