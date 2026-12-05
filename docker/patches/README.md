# Patches applied to TrinityCore (forever branch)

Applied in name order right after the `git clone` (see the Dockerfile). The 1.60 fixes previously carried in
patches 0002-0004 are now included in the upstream `forever` branch, so only changes not yet upstream belong here.
The build stops if a remaining patch no longer applies.

| File | What it fixes |
|---|---|
| `0005-classic-client-info-unknown-fields.patch` | Newer 1.60 clients add fields to the realm-list ticket JSON. Ignore unknown fields only in `ClientInformation`, while still parsing the known secret and client metadata needed to issue a ticket. |
