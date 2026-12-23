# Me0wo-License

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/Sn0wo2/Me0wo-License)

> Me0wo Public License 2.0 lets you choose when to share source, whether to allow commercial use and which AI vendors to exclude.

Version 2.0 replaces the four 1.3 editions with one base license and two
optional attachments.

## Choose terms for a release

Copy [LICENSE](LICENSE) unchanged into your project. On its own, it allows commercial use,
requires source sharing for object distribution and network use, and excludes
no AI vendors. This repository uses those defaults.

To change a default, create a `SELECTION` file beside `LICENSE`. Its first
line must be `Me0wo Public License 2.0 Selection`. Keys and values are
case-sensitive. Add each key at most once, except `Vendor`; omitted settings
keep their defaults. Keep the license file names unchanged, because Section 0
incorporates the attachments by name.

| Setting | Default | Other choices | Attachment |
| --- | --- | --- | --- |
| `Source` | `Required` | `Relaxed` removes the source and same-license requirements in Section 11 | None |
| `Commercial` | `Allowed` | `NC` limits use to non-commercial purposes | [LICENSE-NC](LICENSE-NC) for `NC` |
| `AI` | `Unrestricted` | `Named` excludes listed parties. `ALL` excludes every qualifying AI vendor | [LICENSE-AI](LICENSE-AI) for either exclusion |

The selected terms apply together. Only the licensor can choose them for a
release. An unused attachment has no effect. A missing required attachment
or an invalid selection grants no permission pending clarification.

## Exclude specific vendors

For example, to exclude Anthropic while keeping the source and commercial
defaults, ship `LICENSE`, `LICENSE-AI` and this `SELECTION` notice.

```text
Me0wo Public License 2.0 Selection
AI: Named
Vendor: Anthropic, PBC
```

Use one `Vendor` line per legal entity. `Named` requires at least one; other
modes must omit them.

The list stays fixed for that release, even if a website later changes.

## Exclude all AI vendors

To exclude all qualifying vendors while keeping the same defaults, use the
same files with this notice. Omit all `Vendor` lines.

```text
Me0wo Public License 2.0 Selection
AI: ALL
```

`ALL` covers people and organizations that develop AI models for others or
supply models, assistants, inference APIs, training or evaluation services
to others. Free and nonprofit providers qualify too. Internal AI use or
general-purpose hosting alone does not qualify.

To also restrict commercial use and allow closed-source additions, add
`LICENSE-NC` to the same files and use this notice.

```text
Me0wo Public License 2.0 Selection
Source: Relaxed
Commercial: NC
AI: ALL
```

`NC` covers for-profit internal use and production, paid products or services
and compensated services. Separate permission for commercial use
alone leaves AI exclusions in force.

## How the AI exclusion works

Both modes follow the vendor exclusion approach of [MITNC](https://github.com/the-shop/mitnc).
Excluded parties receive no rights, even for unrelated work. The exclusion
extends to controlled entities, business successors and agents acting on
their behalf. In `Named` mode, list related foundations or subsidiaries
separately if they are not controlled.

- You may publish a compliant public repository without screening visitors
  or targeting an excluded party.
- You may not send the Work or a Derivative Work to a provider you know or
  have reason to know is excluded, even through a proxy or a zero-retention
  API.
- You may use a tool locally if you keep the Work away from excluded parties,
  act independently and comply with the other selected terms.

## Distribution and network use

Give recipients the complete license, including the unchanged selection
notice and selected attachments. Give network users prominent access to the
same materials. Preserve applicable notices, mark modified files and credit
the licensor and designated contributors.

With `Source: Required`, three additional duties apply.

- **Object distribution.** Supply matching source with the object, keep a
  free download available for at least five years after the last distribution
  of that version, or make a written offer valid for the same period to
  provide the source at no additional charge.
- **Network use.** Offer users a free download of the exact deployed source
  throughout use. Replace secrets and customer data with safe examples and
  instructions for running an equivalent instance.
- **Derivative works.** Apply the same complete license to the whole
  derivative when distributing it, making it available or using it over a
  network.

Section 5 covers contribution licensing and the written opt-out, at
submission, from the separate relicensing grant. Mark submissions `Not a Contribution` to exclude
them from the definition of a contribution. Under Section 7, violations
terminate rights immediately and reinstatement requires written approval.

## Migrating from 1.3

These are the closest settings for the [four archived editions](https://github.com/Sn0wo2/Me0wo-License/tree/feab8ae7b2475705b2e454382257931632584998).
The 2.0 equivalents use `AI: Unrestricted`; 1.3 had no AI setting.

| Version 1.3 file | Source | Commercial |
| --- | --- | --- |
| `LICENSE` | `Required` | `Allowed` |
| `LICENSE-RELAXED` | `Relaxed` | `Allowed` |
| `LICENSE-NC` | `Required` | `NC` |
| `LICENSE-NC-RELAXED` | `Relaxed` | `NC` |

In 2.0, `LICENSE-NC` requires the base `LICENSE`. Pin references for past
releases to the archived revision. Adopt the new terms only where you hold
the necessary rights. Existing grants for earlier copies remain in effect.

## Package metadata

These are custom licenses, not SPDX-registered identifiers. For npm, use
`"license": "SEE LICENSE IN LICENSE"`. For Cargo, use
`license-file = "LICENSE"` and include `SELECTION` and the selected
attachments in the package. If your SBOM requires SPDX, define
`LicenseRef-Me0wo-2.0` and any selected attachment as extracted licenses in
the SPDX document, pointing each at its license file. Do not treat those
names as registered SPDX identifiers.

`NC` and AI exclusions make those variants source-available; they do not meet
the OSI open source definition. This README is not legal advice.
