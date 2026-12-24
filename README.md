# freebird.report-release.birdbench-demo

SM Cubes 2.0 report release, published in v1.3.0: the root the BirdBench demo installs.

- **C 91.00** and **C 07.00.a** as `freebird.report-release.corep_finrep` v1.0.0 reported them.
- FINREP **F 04.01** and **F 05.01** from the ECB modules: the report-template, reference-output-layer,
  semantic-integrations and transformations modules that
  [freebird.workspace.finrep-all](https://github.com/FreeBIRDHub/freebird.workspace.finrep-all) pins for these
  two reports.

It succeeds [`freebird.report-release.corep_finrep_ecb`](https://github.com/FreeBIRDHub/freebird.report-release.corep_finrep_ecb) v1.0.4 (commit `5ea1385898bc28280f3422a6d1fa3ee30950f7da`), now archived, and installs the same
content: every artefact is byte-identical. Only module names, versions and commits differ (see below).

## The demo's own modules

- **`freebird.semantic-integration-extensions.f-04-01`**: F 04.01's nine mapping assignments, with `USER_EBA_qAFF`
  replaced by `USER_EBA_qAFF_ANNX_V`. That is the shared `EBA_qAFF` mapping read on
  `TYP_FNNCL_ASST_INSTRMNT_ANNX_V`, the variable F 04.01's output layer reports on, with five member pairs:
  `TYP_INSTRMNT_147`, `1114`, `1115`, `1116` and `T2`.
- **`freebird.semantic-integration-extensions.f-05-01`**: F 05.01's 13 EBA-to-FreeBIRD mapping assignments.
- **`freebird.report-template-extensions.f-04-01-f-05-01`**: 92 EBA-vocabulary header annotations, so F 04.01's and
  F 05.01's non-reference layouts show the EBA variables and members.
- **`freebird.manual-derivation-extensions.f-04-01-f-05-01`**: the corrected short-position accounting classification.

Beyond the report modules it also pins the layers a FINREP-wide workspace would otherwise supply: the
derivation configuration for the eight Annex V types (`freebird.configuration-extensions.finrep`), the input
and reference-definition extensions the ECB cubes name, and the routine-coordinate mappings.

## Renamed since freebird.report-release.corep_finrep_ecb v1.0.4

Content unchanged in each:

- `freebird.reference-output-layer.f-04-01-ecb` v1.0.0 -> `freebird.reference-output-layer.f-04-01` v1.1.0
- `freebird.reference-output-layer.f-05-01-ecb` v1.0.0 -> `freebird.reference-output-layer.f-05-01` v1.1.0
- `freebird.report-template-extensions.f-04-01-f-05-01-ecb` v1.0.0 -> `freebird.report-template-extensions.f-04-01-f-05-01` v1.1.0
- `freebird.report-template.f-04-01-ecb` v1.0.0 -> `freebird.report-template.f-04-01` v1.1.0
- `freebird.report-template.f-05-01-ecb` v1.0.0 -> `freebird.report-template.f-05-01` v1.1.0
- `freebird.semantic-integration-extensions.f-04-01-ecb` v1.0.1 -> `freebird.semantic-integration-extensions.f-04-01` v1.1.0
- `freebird.semantic-integrations.f-04-01-ecb` v1.0.0 -> `freebird.semantic-integrations.f-04-01` v1.1.0
- `freebird.semantic-integrations.f-05-01-ecb` v1.0.0 -> `freebird.semantic-integrations.f-05-01` v1.1.0
- `freebird.transformations.f-04-01-ecb` v1.0.0 -> `freebird.transformations.f-04-01` v1.1.0
- `freebird.transformations.f-05-01-ecb` v1.0.0 -> `freebird.transformations.f-05-01` v1.1.0
- `freebird.semantic-integrations.f-05-01` v1.0.0 (F 05.01's 13 EBA assignments) -> `freebird.semantic-integration-extensions.f-05-01` v1.0.0

`freebird.semantic-integrations.f-05-01` itself is now at v1.1.0, the ECB content, and this root pins it there.

## Changes in v1.3.0

v1.3.0 republishes v1.2.1 with a single-commit history. Module versions, dependency pins and documentation are updated; no artefact changes.

## Changes in v1.2.1

v1.2.1 publishes every active FreeBIRDHub module at one version, each pinning its dependencies to their v1.2.1 commits, and adds the Apache License 2.0 to every repository as LICENSE. Content changes: the copyright and EPL-2.0 header comment is removed from the 51 Python files of freebird.generated-python.derivations and from the short-position derivation in freebird.manual-derivation-extensions.finrep and its copy in freebird.manual-derivation-extensions.f-04-01-f-05-01; and freebird.transformations.f-05-01 drops F 05.01's two TYP_INSTRMNT_147 stub rules on TYP_FNNCL_ASST_INSTRMNT_ANNX_V with their 2 cube links, 8 cube structure item links and 8 value routines. No other artefact changes.

## Pinned modules

| Module | Version | Commit |
| --- | --- | --- |
| [freebird.configuration-extensions.finrep](https://github.com/FreeBIRDHub/freebird.configuration-extensions.finrep) | `v1.3.0` | `99104002897c89077a9d043aa860993950130ff8` |
| [freebird.configuration.corep](https://github.com/FreeBIRDHub/freebird.configuration.corep) | `v1.3.0` | `8ffe3384bdbd164cfef844982c3cc01cfee16ac5` |
| [freebird.configuration.finrep](https://github.com/FreeBIRDHub/freebird.configuration.finrep) | `v1.3.0` | `7b55e5d63ac14964b06e3743455549f8d2fe63a0` |
| [freebird.generated-python.derivations](https://github.com/FreeBIRDHub/freebird.generated-python.derivations) | `v1.3.0` | `01efb27f8f4ba2776d31f9c2b621ac56510ad18b` |
| [freebird.input-extensions.c07](https://github.com/FreeBIRDHub/freebird.input-extensions.c07) | `v1.3.0` | `b2deac7417d539630f15df9d4fb0b6309058657d` |
| [freebird.input-extensions.c91](https://github.com/FreeBIRDHub/freebird.input-extensions.c91) | `v1.3.0` | `938b6bf1b0cb995153ac8dfc6e0fe9d6607aa8b7` |
| [freebird.input-extensions.finrep](https://github.com/FreeBIRDHub/freebird.input-extensions.finrep) | `v1.3.0` | `ce9264094dbd33525a51aaa72051cbd0fee92712` |
| [freebird.input-layer.eil](https://github.com/FreeBIRDHub/freebird.input-layer.eil) | `v1.3.0` | `9955487417880ef1da692513277766745580d6d6` |
| [freebird.intermediate-cubes.c91](https://github.com/FreeBIRDHub/freebird.intermediate-cubes.c91) | `v1.3.0` | `62036c3af4b229639861aeebae2149dc53cacc78` |
| [freebird.manual-derivation-extensions.f-04-01-f-05-01](https://github.com/FreeBIRDHub/freebird.manual-derivation-extensions.f-04-01-f-05-01) | `v1.3.0` | `de7f5d7fb52b68e34a827140ad99f46455cd51b4` |
| [freebird.manual-derivations.shared](https://github.com/FreeBIRDHub/freebird.manual-derivations.shared) | `v1.3.0` | `933422d2740e2cf401d4c70d635e9f541ef8a5fe` |
| [freebird.non-reference-definition-extensions.finrep](https://github.com/FreeBIRDHub/freebird.non-reference-definition-extensions.finrep) | `v1.3.0` | `f1ed2f04bef792abb462d9fa4409cccea58ddeb1` |
| [freebird.non-reference-definitions.finrep](https://github.com/FreeBIRDHub/freebird.non-reference-definitions.finrep) | `v1.3.0` | `54f17d873d78708da25fa502b3e9ff099b66b591` |
| [freebird.reference-definition-extensions.c07](https://github.com/FreeBIRDHub/freebird.reference-definition-extensions.c07) | `v1.3.0` | `74255fe52590cf256fabab92b31a4aee95e84176` |
| [freebird.reference-definition-extensions.finrep](https://github.com/FreeBIRDHub/freebird.reference-definition-extensions.finrep) | `v1.3.0` | `d54161d14a9075d4d4bd3f6b1a7913965bc7f19b` |
| [freebird.reference-definition-extensions.shared](https://github.com/FreeBIRDHub/freebird.reference-definition-extensions.shared) | `v1.3.0` | `36716f8864a920074fe603e302552fb113d79745` |
| [freebird.reference-definitions.c07](https://github.com/FreeBIRDHub/freebird.reference-definitions.c07) | `v1.3.0` | `0b4609b3652d069f0945d64b1ad341544736bbfe` |
| [freebird.reference-definitions.c91](https://github.com/FreeBIRDHub/freebird.reference-definitions.c91) | `v1.3.0` | `56941ddd894c7ff6d8b549897ab6607150a034bf` |
| [freebird.reference-definitions.shared](https://github.com/FreeBIRDHub/freebird.reference-definitions.shared) | `v1.3.0` | `7dff279229ecbe84f5ff60ba61ce6ea1a0a47d92` |
| [freebird.reference-output-layer.c07](https://github.com/FreeBIRDHub/freebird.reference-output-layer.c07) | `v1.3.0` | `47fcfe2a6b40be87e3e7ade5c31bbeb3ea40ebcd` |
| [freebird.reference-output-layer.c91](https://github.com/FreeBIRDHub/freebird.reference-output-layer.c91) | `v1.3.0` | `93de279fed5823f1af97e6a685fcf9911cb86b44` |
| [freebird.reference-output-layer.f-04-01](https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-01) | `v1.3.0` | `3b33d6a39e0dc625889a713a96cea0392b3b39c1` |
| [freebird.reference-output-layer.f-05-01](https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-05-01) | `v1.3.0` | `c2eaa3504c2867db11f08438f42b5bce4148ef1b` |
| [freebird.regulatory-sources.c91](https://github.com/FreeBIRDHub/freebird.regulatory-sources.c91) | `v1.3.0` | `04142342eb5cb9dc15c02c1f0c10b729197e8132` |
| [freebird.report-template-extensions.f-04-01-f-05-01](https://github.com/FreeBIRDHub/freebird.report-template-extensions.f-04-01-f-05-01) | `v1.3.0` | `790b87e0584f7278c9b4e3c1ceddb860922bebe7` |
| [freebird.report-template.c-07-00-a](https://github.com/FreeBIRDHub/freebird.report-template.c-07-00-a) | `v1.3.0` | `cfb255bd56182ab044ce217641be7b5ed5fb0810` |
| [freebird.report-template.f-04-01](https://github.com/FreeBIRDHub/freebird.report-template.f-04-01) | `v1.3.0` | `a11e246053777a4e7103651c5ca5feee3d9063db` |
| [freebird.report-template.f-05-01](https://github.com/FreeBIRDHub/freebird.report-template.f-05-01) | `v1.3.0` | `5ce96bcaee41c3866d16f8e6618fbfb219415fab` |
| [freebird.report-templates.c91](https://github.com/FreeBIRDHub/freebird.report-templates.c91) | `v1.3.0` | `191ee1c0137ece4d03d14aa8dc3e07444273377e` |
| [freebird.semantic-integration-extensions.f-04-01](https://github.com/FreeBIRDHub/freebird.semantic-integration-extensions.f-04-01) | `v1.3.0` | `64b7ace8a91563cd8b5c80d6ab80b53e6068099e` |
| [freebird.semantic-integration-extensions.f-05-01](https://github.com/FreeBIRDHub/freebird.semantic-integration-extensions.f-05-01) | `v1.3.0` | `cb757b008aa1b577df77f757db1b2a2b11529848` |
| [freebird.semantic-integration-extensions.finrep](https://github.com/FreeBIRDHub/freebird.semantic-integration-extensions.finrep) | `v1.3.0` | `d1b28a96155996896b0da1cc5d088c3a1698e190` |
| [freebird.semantic-integrations.c07](https://github.com/FreeBIRDHub/freebird.semantic-integrations.c07) | `v1.3.0` | `48413d3e2143a0049dc30027cd55ddbdd0eb0cd6` |
| [freebird.semantic-integrations.c91](https://github.com/FreeBIRDHub/freebird.semantic-integrations.c91) | `v1.3.0` | `d05b5c164772bac8ba6727e9023de2a5b2de5813` |
| [freebird.semantic-integrations.f-04-01](https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-01) | `v1.3.0` | `35898e6da8bf6e04e37ff9f994032e92efd62725` |
| [freebird.semantic-integrations.f-05-01](https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-05-01) | `v1.3.0` | `33861e3989140c39e446a93704027a0d7e91a4fb` |
| [freebird.semantic-integrations.shared](https://github.com/FreeBIRDHub/freebird.semantic-integrations.shared) | `v1.3.0` | `68663eaaaae8fe882d0de9e47281322212a209c9` |
| [freebird.transformations.c07](https://github.com/FreeBIRDHub/freebird.transformations.c07) | `v1.3.0` | `21549384ff2588a4b9798c9b190702fa61b744c1` |
| [freebird.transformations.c91](https://github.com/FreeBIRDHub/freebird.transformations.c91) | `v1.3.0` | `c98cd9848024e6866d83bbd87fd7fd921c3550b1` |
| [freebird.transformations.f-04-01](https://github.com/FreeBIRDHub/freebird.transformations.f-04-01) | `v1.3.0` | `f04607eaf6b17ab1bf2c1f38488f9a337d21061d` |
| [freebird.transformations.f-05-01](https://github.com/FreeBIRDHub/freebird.transformations.f-05-01) | `v1.3.0` | `e6c1b73140ad07dda5d2e21a4a3684333a738816` |

## Test suite

[freebird.testsuite.birdbench-demo](https://github.com/FreeBIRDHub/freebird.testsuite.birdbench-demo), formerly
`freebird.testsuite.corep-finrep-ecb`, holds the demo's cases.

## Known limitation

Nine datapoints of scenario _002 are reported incorrectly. The same nine fail identically on freebird.workspace.finrep-all, so this root inherits the defect and introduces no regression: 44 of the suite's 53 cases pass on both.

| Template | Datapoint | Expected | Reported |
| --- | --- | ---: | ---: |
| F_04_01 | R0010_C0010_OL | 17,400,000 | 19,400,000 |
| F_04_01 | R0050_C0010_OL | 4,000,000 | 6,000,000 |
| F_04_01 | R0120_C0010_OL | 21,037,760,000,000 | 1,037,759,999,993 |
| F_04_01 | R0150_C0010_OL | 20,000,300,000,000 | 300,000,000 |
| F_04_01 | R0180_C0010_OL | 34,000,000,000 | 33,999,999,993 |
| F_04_01 | R0190_C0010_OL | 37,777,777,700,000 | 37,777,777,699,993 |
| F_05_01 | R0010_C0005_OL | 7,000 | 2,000,000,007,000 |
| F_05_01 | R0060_C0030_OL | 6,000,000,000,000 | 2,100,000,006,028 |
| F_05_01 | R0080_C0030_OL | 6,200,000,006,000 | 4,300,000,012,028 |

freebird.transformations.f-04-01 publishes two statements about INSTTTNL_SCTR that disagree. Its value routine BIRD_EX_VALUE__F_04.01_OL__TYP_INSTRMNT_1115_INSTRMNT_RL__INSTTTNL_SCTR carries the unconditional body 'return self.PRTY.INSTTTNL_SCTR', while 18 'Update DataPointCube' routines assign the same column -- R_F_04.01_R0030 sets it to INSTTTNL_SCTR_S1_MDB where MLTLTRL_DVLPMNT_BNK_INDCTR = MLTLTRL_DVLPMNT_BNK_INDCTR_1. The code generator emits the value routine and not the assignments, so the generated cells filter on a column nothing assigns. The generated F_04_01_OL_logic.py contains no reference to MLTLTRL_DVLPMNT_BNK_INDCTR or S1_MDB, on this root and on finrep-all alike.

Fixing this means changing freebird.transformations.f-04-01 -- either making the value routine conditional on the indicator, or emitting the row-assignment routines -- which freebird.workspace.finrep-all also pins. It is deliberately out of scope for this root, which exists to report F 04.01 and F 05.01 from the ECB modules without altering finrep-all.
