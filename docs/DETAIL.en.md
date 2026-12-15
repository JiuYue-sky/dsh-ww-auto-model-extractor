# [Unofficial] Wuthering Waves Stylized Blender Showcase & UE Handoff (`dsh-ww-auto-model-extractor`)

> **DeepSeek Harness Cordis 4.2 Plugin (`v0.2.1`)** — Deterministic 3-tier texture auditing, isolated Blender stylized toon-shader & in-game animation/facial showcase assembly, multi-gate verification, and standardized UE-handoff packaging for officially released playable characters in a legitimate local *Wuthering Waves* live client (**no Unreal Engine installation required**).

> [!WARNING]
> **Unofficial Notice & Compliance Boundaries**
> - **Non-Affiliation**: This is an unofficial third-party technical research tool and is **not** affiliated with, endorsed, sponsored, or approved by **Kuro Games** (广州库洛科技有限公司).
> - **Zero Assets / Zero Keys / Zero Remote Key Search**: This repository and plugin bundle **zero** game assets, **zero** proprietary Oodle DLLs, and **zero** AES keys, and provide **no** remote key lookup. If the host has not prepared local keys yet, temporarily disable this plugin and open a new session or prepare a local key file manually. When local FModel keys already exist or the host provides a local path (`.json`, `.zip`, `.txt`/`.key`, or directory), the plugin backs up `AppSettings.json` to `.bak` and links local FModel automatically, reporting `HOST_KEYS_INVALID` only when the key itself is unusable.
> - **No Commercial Use, Trading, or Beta Leaks**: Strictly limited to personal offline study and stylized rendering/animation research on **officially released live characters**. Commercial use, monetization, paid commissions, asset/key redistribution, private trading, closed-beta/pre-download datamining, and NSFW derivatives are strictly prohibited.

> [!IMPORTANT]
> **Blender "Auto-Run Python Script" Prompt Notice (`ww_action_sync.py`)**
>
> The generated `<ModelId>_showcase.blend` embeds a fully open-source, readable helper script **`ww_action_sync.py`** (zero network access, zero disk writes, never mutates raw animation keyframes). It automatically syncs timeline frame ranges and companion facial shape-key actions (`*_ShapeKeys`) when switching animations, and adds a **`WW Showcase`** panel (`N` sidebar). Click **Allow Execution** to enable it; if declined, the model, toon materials, and animations still remain intact.

---

## Quick Start & Compatibility

- **DeepSeek Harness**: `>=0.2.1-rc.2 <1.0.0` (verified on **DSH `0.3.0-rc.2` / Cordis `4.2.0`**, Desktop / Web / CLI profiles; DSH 0.3.0 Desktop bundles Node `24.22.3`, while standalone CLI/npm hosts require Node `^24.22.3 || >=26.13.1`).
- **OS**: Windows 10 / 11 (x64).
- **Required Host Game**: Legitimate local official live *Wuthering Waves* client (hard gate `FATAL_MISSING_WUTHERING_WAVES`; never downloads the game).
- **Blender**: `3.6 LTS` / `4.2 LTS` / `5.x` (verified on `5.2.3 LTS`; optional consent-gated portable download into isolated `runtime/` if absent; never mutates host global Blender config).
- **Python**: `3.10+` or automatic fallback to Blender's embedded Python (zero extra `pip install`).
- **Unreal Engine**: **Not required** (outputs standardized `ue_handoff/handoff_manifest.json` + Rest-Pose `.fbx`).
- **Sibling Skill Pack**: For Antigravity / Claude Code / Cursor / Codex / CLI outside DSH, use the standalone `ww-auto-model-extractor-skill` repository (do not mix installations).

### Plugin Configuration (Schemastery `Config`)

| Option | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `enabled` | `boolean` | `true` | Enable or disable the 5 `dsh_ww_*` tools and embedded SOP skill. |
| `maxAnims` | `natural (1..64)` | `6` | Default maximum number of baked in-game animations assembled per character. |

### Registered Tools

| Tool | Role & Key Parameters |
| :--- | :--- |
| `dsh_ww_self_audit` | Runs internal package, license, Cordis 4.2 manifest/locale, open-source decoder (`Zlib-ng`/`Detex`/`ACL`), and zero-leak self-audit. |
| `dsh_ww_preflight_check` | **Mandatory Step 0**: runs self-audit, local live WW client gate, local FModel/key detection & backup link (`keys_file`, `consent_link_fmodel`), consent-gated `blender`/`oodle`/`fmodel` bootstrap, and isolated Blender sandbox smoke test. |
| `dsh_ww_list_characters` | Lists officially released playable characters mounted in the local client (`query` supports Chinese, lowercase Pinyin/English, and PascalCase folder matching). |
| `dsh_ww_extract_and_showcase` | Runs the full pipeline: local verification → parsing with D1–D4 bake filtering → 3-tier unassociated-alpha texture audit → sandboxed Blender toon shader (`Ramp`/`TypeMask`/`HairUVMap`/`CommonNoiseMap`/`SDF`) + ribbon & facial shape-key assembly → Rest-Pose FBX round-trip → delivery report. |
| `dsh_ww_verify_delivery` | Independently cross-verifies an existing deliverable directory (`deliverable_dir`) alongside a fresh plugin self-audit. |

---

## Delivery Rules (Decisions D1–D4) & Blender Notes

1. **Unbaked Curve Deferral (D1 / D4)**: Clips containing only `Root`/`IK_*` control curves without per-frame bone poses are automatically filtered in Stage 1 and recorded under `ue_handoff/handoff_manifest.json -> deferred_to_ue_animations`; aerial loops (`Jump_Loop`) are retained with `is_aerial_loop: true` (D3).
2. **Do not assign `*_ShapeKeys` to `Armature`**: `*_ShapeKeys` actions belong to mesh shape-key slots (`KEY`) for facial expressions; switch body actions via the `WW Showcase` sidebar (`N`).
3. **Do not run `Reorient Bones`**: Preserve native `UEFormat` `+X` bone axes so `.ueanim` clips play cleanly.

---

## Disclaimer, Licensing & Contact

- **IP Ownership**: All *Wuthering Waves* game assets and trademarks remain the exclusive intellectual property of **Kuro Games** (广州库洛科技有限公司).
- **License Scope**: The root `LICENSE` (MIT) applies solely to original source code in this project; bundled open-source components follow their respective upstream licenses in `THIRD_PARTY_LICENSES.md` (`MIT AND Apache-2.0 AND GPL-3.0-or-later`).
- **Maintainer & Rights-Holder Contact**: Open a GitHub Issue or email `jiuyue200712@gmail.com` for compatibility feedback or prompt rights-holder review/removal.
