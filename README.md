# Open Evidence

**A Python research prototype for auditing recorded AI-agent actions against explicit authorization policies.**  
Joe B. Williams · v0.2 · MIT License

Open Evidence answers a narrow question: based on the supplied action record and policy, does the recorded action match an authorization rule? The evaluator returns a classification, a human-readable explanation, and flags about its limits.

- `AUTHORIZED`: The supplied record matches an authorization rule in the supplied policy.
- `UNAUTHORIZED`: The supplied record does not match an authorization rule.
- `INDETERMINATE`: The supplied information is insufficient to classify the action. Do not treat this outcome as permission to proceed.

## What is included

| File | Purpose |
| --- | --- |
| [`open_evidence.py`](open_evidence.py) | Standalone evaluator exposing `evaluate_action()` |
| [`test_open_evidence.py`](test_open_evidence.py) | 17 authorization test cases |
| [`test_boundary_cases.py`](test_boundary_cases.py) | 18 boundary test cases |
| [`Open_Evidence_Audit_v02.json`](Open_Evidence_Audit_v02.json) | Synthetic demonstration report generated separately in Colab |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | Checksums for the repository's prototype files |

## Run the tests

From the repository directory:

```sh
python test_open_evidence.py
python test_boundary_cases.py
```

The 35 cases cover defined scenarios. Passing them does not establish comprehensive security or resistance to adversarial inputs. The standalone evaluator does not generate the bundled demonstration report.

## Scope and limitations

Open Evidence evaluates the records and rules it is given. It does not authenticate agent identities, verify the origin or integrity of records, authenticate policies, or prove that a recorded action occurred. It does not intercept tool calls, enforce permissions, or provide cryptographic attestation.

This is the public v0.2 **research prototype**. It is not intended for operational security enforcement. Open Evidence is a separate project from WolfTrack; the repository's [MIT License](LICENSE) applies to Open Evidence, not to WolfTrack.
