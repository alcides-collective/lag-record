# LAG: public record of the detector's flags

[LAG](https://lag.jakubdudek.com) measures how long a site could have been live before CERT Polska put its
domain on the Warning List. Next to that it runs a detector that reads Certificate Transparency logs and flags
names it expects CERT to list. This repository is the proof that a flag was made before the listing.

- `commitments.txt`: one line per flag, written when the flag is made: the SHA-256, in hex, of
  `<name>|<unix time of the flag>|<salt>`. Nothing else about the name is published at that moment.
- `reveals.csv`: one line per flag that CERT Polska later listed:
  `hash,name,flagged_unix,salt,listed_unix,cert_entry_id`.

A flagged name that CERT never lists is never revealed. The history of this repository is never rewritten:
lines are only appended, by commits whose times GitHub records.

## Check a reveal

```sh
printf '%s' 'example.com|1796300000|0123456789abcdef0123456789abcdef' | shasum -a 256
```

The result must equal the `hash` of the reveal, and that hash must be in `commitments.txt` in a commit made
before `listed_unix`. `cert_entry_id` is CERT Polska's own number of the entry (`RegisterPositionId` in
https://hole.cert.pl/domains/v2/).

A domain named in `reveals.csv` is one that CERT Polska listed; the listing is CERT Polska's assessment. LAG is
independent and is not affiliated with, endorsed or supported by NASK or CERT Polska. Method:
https://lag.jakubdudek.com/method

## Freezes

Each model is frozen before it is scored: the file's SHA-256 and the commit of LAG's code that holds it are
written here before the race starts, and the model does not change while it runs. A new model is a new
freeze, scored separately.

| Model | SHA-256 of the file | LAG commit | Race counts list entries after |
|---|---|---|---|
| `lag-2026-12-06.joblib` | `45fa783a0e38692c4d3be0b3c597e6b68af1ead5680b88bdd48ea5247075a505` | `a5742ab0d31a3172465dc0a838d072045e3f1cd9` | 2026-12-06 14:05:00 UTC (unix 1796565900) |
