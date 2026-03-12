# Execution Plans

Execution plans are the durable bridge between intent and implementation.

## When You Need A Plan
Create or update a plan when the task is substantial, cross-cutting, risky, or likely to take more than one implementation step.

## Where Things Live
- `active/`: work currently being executed
- `backlog/`: candidate plans not yet active
- `historical/`: closed plans kept for reference
- `templates/`: starter plan formats

Plans are for humans and agents. They should stay current as reality changes.
