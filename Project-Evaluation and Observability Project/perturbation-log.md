# Perturbation Log

For each system, make one deliberate change to an input or configuration, predict the outcome, run
it, and record what actually happened. See the starters in the Instructions, or design your own (your
own experiment earns more credit).

---

### System 1 — validated, routed pipeline

- **Change I made (file + what I changed): Used the retry test scenario where a normally valid extraction response is perturbed with an invalid/null required field, causing validation to fail.**
- **Command I ran: .venv/bin/pytest tests/test_us01_retry.py -v**
- **What I predicted: The validation failure would be treated as recoverable and the pipeline would retry instead of silently accepting the invalid extraction.**
- **What actually happened (paste the key output line): The retry suite completed successfully with 13 passed, 1 skipped, including the retry/error-feedback behavior.**
- **How this differs from the unperturbed run: A valid extraction completes without needing validation-driven recovery. The perturbed invalid response exercised the retry safeguard before the extraction could be accepted.**

---

### System 2 — schema-enforced two-pass extraction

- **Change I made (file + what I changed): Used income_sum_mismatch.txt, where the stated monthly income total intentionally does not equal the extracted line-item sum, instead of the clean appraisal_informal_sqft.txt fixture.**
- **Command I ran: .venv/bin/mortgage-extract fixtures/documents/income_sum_mismatch.txt --mode replay**
- **What I predicted: The document would still be classified and extracted, but the arithmetic consistency validator would flag the mismatch rather than silently accepting the stated total.**
- **What actually happened (paste the key output line): "consistent": false; the discrepancy for total_monthly_income reported "calculated": 9642.17, "stated": 10892.17, and "delta": -1250.0.**
- **How this differs from the unperturbed run:appraisal_informal_sqft.txt returned "consistent": true with "discrepancies": [], while the perturbed mismatch fixture preserved the extracted values and explicitly reported the arithmetic inconsistency.**

---

### System 3 — multi-source synthesis

- **Change I made (file + what I changed):Enabled the source-failure simulation with --simulate-timeout, deliberately making the logistics source unavailable.**
- **Command I ran: .venv/bin/supply-chain-investigate meridian --offline --simulate-timeout**
- **What I predicted:The investigation would continue rather than abort, annotate the failed logistics source, and move logistics-dependent claims into incomplete or single-source evidence.**
- **What actually happened (paste the key output line):Sources unavailable: logistics unavailable (timeout). The briefing still completed, and late_shipment_count appeared under Incomplete with missing source: timeout reading logistics.**
- **How this differs from the unperturbed run:In the normal run, logistics contributed evidence, including the 78.0% on-time-delivery value that conflicted with the supplier-audit value of 95.0%. With logistics unavailable, only the 95.0% supplier-audit value remained and logistics-dependent evidence became incomplete.**
