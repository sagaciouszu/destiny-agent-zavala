# v0.2.0 - Verified quote file and relationship map

> **Depends On:** INDEX.md
> **Token Estimate:** ~218 tokens

**2026-11-23**

## What's Changed

- New `voice/zavala-voice-quotes.md` with 15 verified canon lines grouped under
  Command Presence, Burden of Leadership, Resolve, Guardian Partnership, Grief
  and Loss, Caiatl Relationship and Tactical Thinking.
- `world/relationships-map.md` grew from 9 edges to 28, adding Cayde-6, Sloane,
  Osiris, Saint-14, Ana Bray, Asher Mir, Variks, Rasputin, Safiyah, Hakim,
  Uldren Sov, Mara Sov, Calus, Ghaul, Oryx, Savathûn and Xivu Arath.
- `INDEX.md` lists the new quotes file under Voice.
- README and TOOLS.md move the query interface count from 98 to 101 checks.

## Verification

`bash tests/master-audit.sh` 22/22 suites, 0 unverified quotes, 68 database
checks, 101 query interface checks, 13/13 MCP contract checks.
