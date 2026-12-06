# Secret Agent Clank regional moby audit

724 unique native class signatures; 724 named; 0 unnamed.

The header stores class signatures. MOBY-FORMS.csv maps classes to form/model candidates; MOBY-MODELS.csv inventories model resources, including scenery and shared assets. Instance indices and signatures are not class IDs. Model byte differences do not automatically mean playable skins.

CINEMATIC-CATALOG.csv includes animation resources, scripts where available, and all listed movies. It does not fabricate actor IDs for prerendered footage. No runtime-spawn completeness claim is made.

| Region | Disc | Archives | Gameplay files | Authored | Pooled | Models | Animation banks | Movies |
|---|---|---|---|---|---|---|---|---|
| ntscu | SCUS_976.23 | 32 | 30 | 8715 | 11864 | 6706 | 285 | 152 |

## Evidence and limits

- Only USA source is available; other regions are not verified.
- Model-form links use exact native registry strings; same-name geometry candidates are preserved, not arbitrarily resolved.
- Prerendered Bink footage does not itself expose runtime moby class signatures.
- All 30 level REL registration tables were expanded; an independent aligned-record scan found no matching 136-byte registry candidates in FE.REL. This does not assert absence of every possible front-end object mechanism.
- Class signatures come from BOG v58 type records at +0x30 and 136-byte REL registrations. Cooked geometry/library hashes and original instance signatures are separate identifiers.
- Only the USA image was available, as confirmed by the owner. PAL and Japanese builds are not represented or claimed verified.

## Source manifest hashes

- ntscu: `5e23cfeb1c888d310cd01c61110edaa361b9400d1ac590cd4299831c11edf8da`

## Actor and cinematic banks

All 50 cooked files were parsed, including 17 Actors banks, shared banks and all 30 levels. They contain 6,706 model records and 5,499 individual animation clips in 285 banks. All 32 WAD payloads were independently searched for BOG headers; exactly the 30 listed gameplay files were found. MOBY-SKINS.csv preserves actor-bank model resources; it does not assert that every actor model is an equippable skin.
