## Rewrite v1 to v4

With the process being of low to medium complexity, the rewrite focused on
- creating a sequential processing of a TransactionItem
  - while removing the looping over multiple mails
  - referring to the dataflow model "Input-Processing-Output"
- with conditional checkpoints to determine next steps in the sequence

![Legacy Diagram](https://raw.githubusercontent.com/rpapub/PurposefulPromethium/refs/heads/docs/diagrams/v4+.svg)
