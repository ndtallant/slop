---
name: lifecycle
description: Document a callable's full contract - its inputs, outputs, and state, plus the upstream callables that originate its parameters and the downstream callables that consume its output. Use before changing a function to understand its complete lifecycle.
disable-model-invocation: true
argument-hint: <callable-name>
allowed-tools: Read, Grep, Bash(rg:*)
---

## Target: `$ARGUMENTS`

Occurrences of `$ARGUMENTS` across the repo — its definition and every reference. Use this as the starting map (it already lists every direct caller), then `Read` the relevant files to confirm:

!`rg -nw --heading "$ARGUMENTS" -g '!*.min.*' 2>/dev/null | head -300`

## Input/Output Documentation

Document the complete contract of `$ARGUMENTS`. Success means the full lifecycle is understood: what goes in, what comes out, and what state it reads or mutates.

Trace the contract in two directions:

- **Upstream (inputs):** for each parameter, follow it back to where its value actually originates — the callable that produces it — not just the immediate caller that passes it along. The occurrences above already list every direct caller; to trace an input value further back, use `Grep` on the identifier that supplies it.
- **Downstream (outputs):** the call sites in the occurrences above are where the return value is produced; from each, follow the variable that captures it (use `Grep` on that name) through every callable that *consumes* it, until the value is stored, discarded, or leaves the system.

Keep tracing in each direction until you reach the originators of the inputs and the final consumers of the output. Highlight:

- **Unused / never-set parameters:** call out any parameter that is never supplied by a caller, or supplied but never used, and note that it can be removed without changing behavior.
- **Pass-through functions:** callables that only forward a value between two other callables without transforming it.
- **State:** any state the callable reads or mutates beyond its parameters and return value — instance attributes, globals, I/O, caches. If it is a pure/stateless function, say so explicitly.

### Example

If I have these functions:

```python
def main():
    data: ComplexDataType = fetch_some_data_process()
    transformed_data = the_function_i_am_interested_in(data)
    important_result = do_some_biz_logic(transformed_data)
    send_to_boss_man(important_result)

def the_function_i_am_interested_in(data, optional_arg=None):
    """Crazy complex logic."""

def do_some_biz_logic(transformed_data):
    """Consumes the output of the thing I am interested in."""
```

You will tell me something like:

`the_function_i_am_interested_in` has a single direct caller, `main`.

**Inputs:** Its single required argument, `data`, originates from `fetch_some_data_process` (called in `main`) and is a `ComplexDataType` instance. `ComplexDataType` has <complex caveats and assumptions> baked into it. Its optional argument, `optional_arg`, is never set by any caller and can be safely removed without changing functionality.

**Output:** The return value flows into `do_some_biz_logic`, which uses it for purpose XYZ; that result then flows to `send_to_boss_man`.

**State:** All callables in this chain are stateless functions — no globals, instance attributes, or I/O beyond the passed arguments.
