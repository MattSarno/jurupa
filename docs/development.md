# Development

Code should be easy to read and easy to change. Everything here exists for one of those two reasons.

## Structure

Build in slices. A slice is a chunk of code that does one thing and is useful on its own.

- A slice owns its data and its logic, and only exposes the few functions other slices need.
- When a slice needs something from another slice, it calls one of those functions. It never copies the logic or reaches inside.
- When something needs two slices, make a new slice that asks both. The first two never know about it.

For example, `garden` knows its frost dates, and `seeds` knows how early each plant is started. `garden-planner` asks both, and works out the day to start your tomatoes.

## Readability

- Choose the version that is easiest to read, not the shortest or the cleverest.
- Use a plain loop instead of a long chain of function calls.
- Put a blank line between steps, so the code reads in chunks.
- Use the standard library before writing your own or asking for a dependency.
- Code should rarely need a comment. Wanting to write one usually means the code is hard to read, so give it a clearer name or make it simpler first.

## Testing

Test the business rules: the things that would be wrong for the user if they broke. For example, planting dates always follow the timeline.

- Write the tests first, and show Matt that they fail for the right reason. Once he approves them, commit them, then write just enough code to pass one at a time.
- Name a test after the behavior it checks, in a few words and without a `test` prefix, such as `late_sowing_delays_harvest`.
- Test a slice through the functions it exposes, so the code behind them can change freely.
- When a bug turns out to be a missing business rule, add a test for that rule.
- When a bug was just bad code, do not add a test. Fix it so the compiler catches it, if it can.

Do not write tests that:
- Repeat what the code already says, like the same math or a hardcoded value.
- Check what the compiler or a library already does.
- Test private helpers.
- Check that one function called another.
- Repeat a case that is already covered with different numbers.
