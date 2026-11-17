# structgate

Constrained decoding on a toy scale. A character-level n-gram model generates JSON, and at every step a validator says which next characters would keep the output valid; everything else gets masked out before sampling. I wanted to see what that actually costs the model, not just whether the output parses.

```bash
python -m structgate evaluate
```

```
mode            valid     rate   mean KL/step   max KL
---------- ---------- -------- -------------- --------
none          3/40        0.07         0.0000   0.0000
grammar      40/40        1.00         1.3496   8.8482
schema       40/40        1.00         0.8209   8.8482
```

40 seeded draws per mode from an order-3 character model. Without constraints only 3 of 40 outputs are valid JSON. With the JSON grammar mask, or a fixed record schema (required keys in order, typed values), all 40 are. The KL column is how far each step's masked distribution moves from what the model wanted, in nats.

The pieces:

- an incremental JSON validator that reports the legal next characters for any prefix (tested against Python's `json` on a set of edge cases)
- a closed-schema validator for flat records with string/number/bool fields
- a masked sampler with seeded, reproducible draws

`python -m structgate gates --min-valid-rate 1.0 --max-mean-kl 2.0 --max-unconstrained-rate 0.2` exits 1 if any of those slip. The upper bound on the unconstrained rate is there so the comparison stays meaningful if the fixture ever changes.

## Masking vs conditioning

Masking one step at a time is greedy. It isn't the same as asking "what would the model generate, given the whole output must be valid", and on small examples you can compute both and see the gap. In one of the examples a word with source probability 1/20 gets 1/2 under step-by-step masking but 1/10 under proper conditioning. That's the DFA part:

```bash
python -m structgate.automaton_cli --input examples/automaton.json
```

AUTOMATON.md and CONDITIONING.md go through the math, and there are browser pages at https://midya8.github.io/structgate/.

## Limits

The n-gram model is a toy so the probabilities are easy to inspect. The schema layer only handles flat records, no nesting or optional fields, and it doesn't support unicode escapes. Legal-next-character doesn't guarantee the output finishes within a length budget.

Tests: `python -m pytest -q` (64 tests). MIT.
