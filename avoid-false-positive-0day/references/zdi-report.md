# ZDI Submission — <short name of the vulnerability>

## Title
<one-line vulnerability title: pre-auth/privilege + vulnerability class + component>

## Vendor / Product
<Vendor> — <Product, component/plugin/module>

## Affected Versions
<verified version(s) and precise commit SHA with verification date; note unchanged-on-master if re-verified; distinguish verified from inferred versions>

## Vulnerability Type
<CWE with concrete memory/action semantics; secondary CWEs in the same code path listed separately>

## Technical Description
<defect location, the unvalidated data flow from input to the corrupted memory, what check is missing and where the existing checks stop; reference PoC evidence for the verified effect>

## Attack Vector / Preconditions
<who can trigger (privilege/network position), protocol phase, single-connection or multi-step; preconditions stated as deployment requirements, not attack instructions>

## Steps to Reproduce
<numbered minimal steps: setup, trigger, observed result; then `PoC:` line pointing at zdi-reproduce/ driver script, noting verified real-run log file showing the exact effect>

## Impact
<scope on the shared target: process/service/tenant; verified effect stated as verified, escalation potential explicitly marked unverified/no exploit chain attempted>

## Attachments
| File | Purpose |
|---|---|
| zdi-reproduce/<file> | <what it demonstrates> |
