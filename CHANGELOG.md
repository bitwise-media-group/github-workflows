# Changelog

## [9.0.1](https://github.com/bitwise-media-group/github-workflows/compare/v9.0.0...v9.0.1) (2027-01-02)


### Bug Fixes

* **deps:** update codecov/codecov-action action to v7.2.0 ([#368](https://github.com/bitwise-media-group/github-workflows/issues/368)) ([1706b03](https://github.com/bitwise-media-group/github-workflows/commit/1706b03cf3eb7a434b4abafe58b2576972a89497))
* **deps:** update dependency jdx/mise to v2026.12.13 ([#359](https://github.com/bitwise-media-group/github-workflows/issues/359)) ([0f2fe4d](https://github.com/bitwise-media-group/github-workflows/commit/0f2fe4de03e7c7f65e2dc8806842515406ffc164))
* **deps:** update dependency jdx/mise to v2026.12.14 ([#362](https://github.com/bitwise-media-group/github-workflows/issues/362)) ([5e58099](https://github.com/bitwise-media-group/github-workflows/commit/5e580994be3c6efaabcaedc94bed9397ffa52597))
* **deps:** update dependency jdx/mise to v2026.12.15 ([#365](https://github.com/bitwise-media-group/github-workflows/issues/365)) ([c87ab30](https://github.com/bitwise-media-group/github-workflows/commit/c87ab308b49a688a84c73f5a5e43c43ac8f5a6fd))
* **deps:** update dependency jdx/mise to v2026.12.16 ([#369](https://github.com/bitwise-media-group/github-workflows/issues/369)) ([bd3872d](https://github.com/bitwise-media-group/github-workflows/commit/bd3872dead47c84dd7b97a376eabf31518c65442))
* **deps:** update dependency jdx/mise to v2026.12.17 ([#371](https://github.com/bitwise-media-group/github-workflows/issues/371)) ([4bb5822](https://github.com/bitwise-media-group/github-workflows/commit/4bb5822b63cee3980fb7217546f52d97538d62a9))
* **deps:** update dependency jdx/mise to v2026.12.18 ([#372](https://github.com/bitwise-media-group/github-workflows/issues/372)) ([ff7d6cb](https://github.com/bitwise-media-group/github-workflows/commit/ff7d6cbd260b84a395f5dff5b5bb85181066c83f))
* **deps:** update dependency jdx/mise to v2026.12.19 ([#374](https://github.com/bitwise-media-group/github-workflows/issues/374)) ([d6f8790](https://github.com/bitwise-media-group/github-workflows/commit/d6f8790cb7d4d1d2403e0d75e49801d75c01305e))
* **deps:** update dependency jdx/mise to v2026.12.20 ([#376](https://github.com/bitwise-media-group/github-workflows/issues/376)) ([c89db07](https://github.com/bitwise-media-group/github-workflows/commit/c89db07f5e665560f130120a101966c21b16fe77))
* **deps:** update dependency jdx/mise to v2026.12.21 ([#377](https://github.com/bitwise-media-group/github-workflows/issues/377)) ([d3b8b41](https://github.com/bitwise-media-group/github-workflows/commit/d3b8b418e17dd30f59a4a44bf92ec4324c4b0f80))
* **deps:** update dependency jdx/mise to v2026.12.22 ([#381](https://github.com/bitwise-media-group/github-workflows/issues/381)) ([faf9599](https://github.com/bitwise-media-group/github-workflows/commit/faf9599097e904c27850240a6e68ba9293c052d1))
* **deps:** update jdx/mise-action action to v5.7.0 ([#370](https://github.com/bitwise-media-group/github-workflows/issues/370)) ([cbf89e9](https://github.com/bitwise-media-group/github-workflows/commit/cbf89e9550880285ec6d546b4ce3a9ca327a237d))
* **deps:** update jdx/mise-action action to v5.7.1 ([#375](https://github.com/bitwise-media-group/github-workflows/issues/375)) ([7b46213](https://github.com/bitwise-media-group/github-workflows/commit/7b462139d74a62ecac27fd82731eb5f9d36835e3))
* **deps:** update jdx/mise-action action to v5.8.0 ([#378](https://github.com/bitwise-media-group/github-workflows/issues/378)) ([c4dd309](https://github.com/bitwise-media-group/github-workflows/commit/c4dd309ba6c66a79595332c5fe9c1be1384d11df))
* **deps:** update renovatebot/github-action action to v48.0.4 ([#363](https://github.com/bitwise-media-group/github-workflows/issues/363)) ([ac3e211](https://github.com/bitwise-media-group/github-workflows/commit/ac3e21183e1d30a9647c5f394c2d0a4380dd6dd0))
* **deps:** update zizmorcore/zizmor-action action to v0.10.0 ([#379](https://github.com/bitwise-media-group/github-workflows/issues/379)) ([e5ea0f8](https://github.com/bitwise-media-group/github-workflows/commit/e5ea0f87d983a716c406d4aa10ad5cfb490252c8))
* **renovate:** mount buildx outside the image's linked plugin folder ([a322edb](https://github.com/bitwise-media-group/github-workflows/commit/a322edb8cb11da314512a798d8bc2afe8218ba1d))

## [9.0.0](https://github.com/bitwise-media-group/github-workflows/compare/v8.5.1...v9.0.0) (2026-12-22)


### ⚠ BREAKING CHANGES

* .github/workflows/merge-notice.yaml is removed. Callers pinned to an earlier release keep working, but upgrading past this release breaks them. Delete .github/workflows/merge-notice.yaml and copy examples/pull_request_template.md to .github/pull_request_template.md.

### Features

* replace merge-notice workflow with a pull request template ([365e890](https://github.com/bitwise-media-group/github-workflows/commit/365e890c0811f034b0cae2b9d52104fdc2c22aaa))


### Bug Fixes

* avoid piping into grep -q in task-detection steps ([cd3f7f3](https://github.com/bitwise-media-group/github-workflows/commit/cd3f7f343768e1a3c2e61da5109de66805240287))
* **deps:** update actions/create-github-app-token action to v3.5.0 ([#354](https://github.com/bitwise-media-group/github-workflows/issues/354)) ([259b8cf](https://github.com/bitwise-media-group/github-workflows/commit/259b8cf460fb9d4e8b3d1f66e743643825574825))
* **deps:** update actions/upload-pages-artifact action to v5.0.1 ([#351](https://github.com/bitwise-media-group/github-workflows/issues/351)) ([c975ae0](https://github.com/bitwise-media-group/github-workflows/commit/c975ae0575a1627b385810a91af4d975aed3c82a))
* **deps:** update aws-actions/configure-aws-credentials action to v6.3.3 ([#347](https://github.com/bitwise-media-group/github-workflows/issues/347)) ([081887f](https://github.com/bitwise-media-group/github-workflows/commit/081887ff08224c3d87fd28c76429620a12319520))
* **deps:** update dependency jdx/mise to v2026.12.10 ([#349](https://github.com/bitwise-media-group/github-workflows/issues/349)) ([6862c1c](https://github.com/bitwise-media-group/github-workflows/commit/6862c1ca5f0c1b589d29e050db61921bc053d05d))
* **deps:** update dependency jdx/mise to v2026.12.11 ([#352](https://github.com/bitwise-media-group/github-workflows/issues/352)) ([a84b61b](https://github.com/bitwise-media-group/github-workflows/commit/a84b61b6ca3f7af5cfc857404b7f21c64f6a2a2d))
* **deps:** update dependency jdx/mise to v2026.12.12 ([#355](https://github.com/bitwise-media-group/github-workflows/issues/355)) ([a9b57a4](https://github.com/bitwise-media-group/github-workflows/commit/a9b57a4b8af4810753feb8b8825d6864a6c90f2c))
* **deps:** update dependency jdx/mise to v2026.12.5 ([#330](https://github.com/bitwise-media-group/github-workflows/issues/330)) ([a7f2192](https://github.com/bitwise-media-group/github-workflows/commit/a7f2192d34c5be0478eb0bf34aaf5c376befa043))
* **deps:** update dependency jdx/mise to v2026.12.6 ([#334](https://github.com/bitwise-media-group/github-workflows/issues/334)) ([60ff432](https://github.com/bitwise-media-group/github-workflows/commit/60ff43229d13f5a06cb19d583ea9461974f394eb))
* **deps:** update dependency jdx/mise to v2026.12.7 ([#339](https://github.com/bitwise-media-group/github-workflows/issues/339)) ([fba5ae9](https://github.com/bitwise-media-group/github-workflows/commit/fba5ae9c48a30ce33aa0ee12760b9e580316cd3e))
* **deps:** update dependency jdx/mise to v2026.12.8 ([#342](https://github.com/bitwise-media-group/github-workflows/issues/342)) ([99f2a6c](https://github.com/bitwise-media-group/github-workflows/commit/99f2a6cb2675fe79c5ea010550ac4688e07779d5))
* **deps:** update dependency jdx/mise to v2026.12.9 ([#346](https://github.com/bitwise-media-group/github-workflows/issues/346)) ([848ed55](https://github.com/bitwise-media-group/github-workflows/commit/848ed552d7ca14d48fc387ba7d651b5e460f5b8a))
* **deps:** update github/codeql-action action to v4.39.6 ([#335](https://github.com/bitwise-media-group/github-workflows/issues/335)) ([0f1bf05](https://github.com/bitwise-media-group/github-workflows/commit/0f1bf0527bf793301f3dbf80ce654d65aeb67e84))
* **deps:** update github/codeql-action action to v4.39.7 ([#345](https://github.com/bitwise-media-group/github-workflows/issues/345)) ([7c5db99](https://github.com/bitwise-media-group/github-workflows/commit/7c5db9903a3069f4d8463b85e8edca428ea9e9ad))
* **deps:** update googleapis/release-please-action action to v5.0.1 ([#332](https://github.com/bitwise-media-group/github-workflows/issues/332)) ([ddecedc](https://github.com/bitwise-media-group/github-workflows/commit/ddecedccf78609d9b9ced599ee6aafe9d603a0f5))
* **deps:** update googleapis/release-please-action action to v5.0.2 ([#336](https://github.com/bitwise-media-group/github-workflows/issues/336)) ([1f7cbe3](https://github.com/bitwise-media-group/github-workflows/commit/1f7cbe3fe0874b89e87c91909dea83cb349d2f3a))
* **deps:** update googleapis/release-please-action action to v5.0.3 ([#344](https://github.com/bitwise-media-group/github-workflows/issues/344)) ([40f3801](https://github.com/bitwise-media-group/github-workflows/commit/40f3801064150d65130b615d7ae884a62c871ab8))
* **deps:** update googleapis/release-please-action action to v5.0.4 ([#353](https://github.com/bitwise-media-group/github-workflows/issues/353)) ([54c4d79](https://github.com/bitwise-media-group/github-workflows/commit/54c4d792718910d9d66b977da8ecbd986eb43c04))
* **deps:** update jdx/mise-action action to v5.6.0 ([#331](https://github.com/bitwise-media-group/github-workflows/issues/331)) ([e14f67f](https://github.com/bitwise-media-group/github-workflows/commit/e14f67fa55ff6d2bca14dd1828dcbfd440cb2c23))
* **deps:** update jdx/mise-action action to v5.6.1 ([#341](https://github.com/bitwise-media-group/github-workflows/issues/341)) ([afcd5ac](https://github.com/bitwise-media-group/github-workflows/commit/afcd5ac7016b5fef9e207487ebd45328068fce07))
* **deps:** update jdx/mise-action action to v5.6.2 ([#348](https://github.com/bitwise-media-group/github-workflows/issues/348)) ([6451ba3](https://github.com/bitwise-media-group/github-workflows/commit/6451ba3c23c1c67bbca6184a901329e3993016f3))
* **deps:** update renovatebot/github-action action to v48.0.2 ([#328](https://github.com/bitwise-media-group/github-workflows/issues/328)) ([25d7429](https://github.com/bitwise-media-group/github-workflows/commit/25d7429029587000ab9d5f2a628f9321ff48b775))
* **deps:** update renovatebot/github-action action to v48.0.3 ([#340](https://github.com/bitwise-media-group/github-workflows/issues/340)) ([0ff09de](https://github.com/bitwise-media-group/github-workflows/commit/0ff09debbfb5018989a1e13f3dbc3ed7affa3b6c))

## [8.5.1](https://github.com/bitwise-media-group/github-workflows/compare/v8.5.0...v8.5.1) (2026-12-09)


### Bug Fixes

* **deps:** update aws-actions/configure-aws-credentials action to v6.3.1 ([#311](https://github.com/bitwise-media-group/github-workflows/issues/311)) ([307517b](https://github.com/bitwise-media-group/github-workflows/commit/307517b74e57becff71e78929c25f525988bfcef))
* **deps:** update aws-actions/configure-aws-credentials action to v6.3.2 ([#319](https://github.com/bitwise-media-group/github-workflows/issues/319)) ([45ea0dc](https://github.com/bitwise-media-group/github-workflows/commit/45ea0dcc1fbd8ce3cf424e8b869be37b1f810ea4))
* **deps:** update dependency jdx/mise to v2026.11.16 ([#317](https://github.com/bitwise-media-group/github-workflows/issues/317)) ([2eef1a9](https://github.com/bitwise-media-group/github-workflows/commit/2eef1a98849f78000ee833376c7f94223ff92b3d))
* **deps:** update dependency jdx/mise to v2026.12.0 ([#320](https://github.com/bitwise-media-group/github-workflows/issues/320)) ([fb3ee57](https://github.com/bitwise-media-group/github-workflows/commit/fb3ee57a39b9c864930f3e5276ecb494f66cdb20))
* **deps:** update dependency jdx/mise to v2026.12.1 ([#322](https://github.com/bitwise-media-group/github-workflows/issues/322)) ([111ff04](https://github.com/bitwise-media-group/github-workflows/commit/111ff043e99a33e8157ad62f857e9c565d9d1053))
* **deps:** update dependency jdx/mise to v2026.12.2 ([#323](https://github.com/bitwise-media-group/github-workflows/issues/323)) ([93de8ff](https://github.com/bitwise-media-group/github-workflows/commit/93de8ff819759e110ba4ae15a19b95719e39ee6c))
* **deps:** update dependency jdx/mise to v2026.12.3 ([#324](https://github.com/bitwise-media-group/github-workflows/issues/324)) ([e10c6f7](https://github.com/bitwise-media-group/github-workflows/commit/e10c6f78c00ecf87a42d78dfbffb0bb13c959ff0))
* **deps:** update dependency jdx/mise to v2026.12.4 ([#326](https://github.com/bitwise-media-group/github-workflows/issues/326)) ([12e6421](https://github.com/bitwise-media-group/github-workflows/commit/12e6421f06a0ecad6cd049e50599b8f5f6df4102))
* **deps:** update github/codeql-action action to v4.39.5 ([#308](https://github.com/bitwise-media-group/github-workflows/issues/308)) ([5456344](https://github.com/bitwise-media-group/github-workflows/commit/5456344442057f2ba9b6d595552bde3026e92a1b))
* **deps:** update jdx/mise-action action to v5.4.0 ([#316](https://github.com/bitwise-media-group/github-workflows/issues/316)) ([52201e2](https://github.com/bitwise-media-group/github-workflows/commit/52201e2049870dda890b7fe48b09fd0d4534bb10))
* **deps:** update jdx/mise-action action to v5.5.0 ([#321](https://github.com/bitwise-media-group/github-workflows/issues/321)) ([f356105](https://github.com/bitwise-media-group/github-workflows/commit/f356105456c0973338c384fc8f92de987cf40e32))
* **deps:** update renovatebot/github-action action to v48 ([#315](https://github.com/bitwise-media-group/github-workflows/issues/315)) ([0cbce46](https://github.com/bitwise-media-group/github-workflows/commit/0cbce460109767cd864eb7a4c27042fc10e73944))

## [8.5.0](https://github.com/bitwise-media-group/github-workflows/compare/v8.4.0...v8.5.0) (2026-11-27)


### Features

* **patchy-publish:** publish to ghcr, and prepare build contexts ([e77022b](https://github.com/bitwise-media-group/github-workflows/commit/e77022bced23d3bce35d9582562581bf043dc403))


### Bug Fixes

* **deps:** update actions/create-github-app-token action to v3.4.0 ([#296](https://github.com/bitwise-media-group/github-workflows/issues/296)) ([2a8d55a](https://github.com/bitwise-media-group/github-workflows/commit/2a8d55a5ecb405a72b9a63b3c1acf369f6dfbcdd))
* **deps:** update dependency jdx/mise to v2026.11.10 ([#295](https://github.com/bitwise-media-group/github-workflows/issues/295)) ([71d504f](https://github.com/bitwise-media-group/github-workflows/commit/71d504fbad9ef70034bf58cc540493a0b8883448))
* **deps:** update dependency jdx/mise to v2026.11.11 ([#299](https://github.com/bitwise-media-group/github-workflows/issues/299)) ([0803d97](https://github.com/bitwise-media-group/github-workflows/commit/0803d974574b1d4fe0f504ff29758ec83ad09541))
* **deps:** update dependency jdx/mise to v2026.11.12 ([#300](https://github.com/bitwise-media-group/github-workflows/issues/300)) ([09c9feb](https://github.com/bitwise-media-group/github-workflows/commit/09c9feb925c3d349867c2b15c09d5ec8f2bdb870))
* **deps:** update dependency jdx/mise to v2026.11.13 ([#304](https://github.com/bitwise-media-group/github-workflows/issues/304)) ([ddec7a7](https://github.com/bitwise-media-group/github-workflows/commit/ddec7a7c626d3134eb8e45b10eae6f0432dc357e))
* **deps:** update dependency jdx/mise to v2026.11.14 ([#307](https://github.com/bitwise-media-group/github-workflows/issues/307)) ([d579a57](https://github.com/bitwise-media-group/github-workflows/commit/d579a579ffb3ea676af4666273b39e40202a412b))
* **deps:** update dependency jdx/mise to v2026.11.8 ([#286](https://github.com/bitwise-media-group/github-workflows/issues/286)) ([2ecdbc1](https://github.com/bitwise-media-group/github-workflows/commit/2ecdbc1262032618e7b05a8b48c7862f36dc6102))
* **deps:** update dependency jdx/mise to v2026.11.9 ([#291](https://github.com/bitwise-media-group/github-workflows/issues/291)) ([9cb3b76](https://github.com/bitwise-media-group/github-workflows/commit/9cb3b766a02442c2615884663522040463cc3737))
* **deps:** update github/codeql-action action to v4.39.4 ([#298](https://github.com/bitwise-media-group/github-workflows/issues/298)) ([cc271d0](https://github.com/bitwise-media-group/github-workflows/commit/cc271d0eecd07c8f1757ee1cb28673f8bb108ef0))
* **deps:** update jdx/mise-action action to v5.2.10 ([#297](https://github.com/bitwise-media-group/github-workflows/issues/297)) ([867dab4](https://github.com/bitwise-media-group/github-workflows/commit/867dab4e5456748ea91cfb6dd21c037b956a5334))
* **deps:** update jdx/mise-action action to v5.2.9 ([#289](https://github.com/bitwise-media-group/github-workflows/issues/289)) ([9cd49b4](https://github.com/bitwise-media-group/github-workflows/commit/9cd49b44a5659f3e3cbf29f3a8c42016e42903ed))
* **deps:** update jdx/mise-action action to v5.3.0 ([#301](https://github.com/bitwise-media-group/github-workflows/issues/301)) ([1df2532](https://github.com/bitwise-media-group/github-workflows/commit/1df2532903e3929f62e4c6ada915a458ba3721d5))
* **deps:** update renovatebot/github-action action to v46.3.14 ([#290](https://github.com/bitwise-media-group/github-workflows/issues/290)) ([71bf890](https://github.com/bitwise-media-group/github-workflows/commit/71bf890c919bf97175dec3845d0dfbf2f7aec5b2))
* **deps:** update renovatebot/github-action action to v46.3.15 ([#305](https://github.com/bitwise-media-group/github-workflows/issues/305)) ([d0f4040](https://github.com/bitwise-media-group/github-workflows/commit/d0f4040db92cfdff7aafb864d185672df38c99c3))
* **deps:** update zizmorcore/zizmor-action action to v0.9.2 ([#302](https://github.com/bitwise-media-group/github-workflows/issues/302)) ([4c60ebc](https://github.com/bitwise-media-group/github-workflows/commit/4c60ebc9f3048ce94965247cd9e6923fe266fba7))

## [8.4.0](https://github.com/bitwise-media-group/github-workflows/compare/v8.3.0...v8.4.0) (2026-11-16)


### Features

* add a runs-on input to every reusable workflow ([c36b631](https://github.com/bitwise-media-group/github-workflows/commit/c36b63192e701d3898935fb3c11e626b2d3a7705))
* **release:** run any toolchain's release task, not only GoReleaser ([2de6e90](https://github.com/bitwise-media-group/github-workflows/commit/2de6e902eb77a4ed61ef7de80490f679ca288cc7))
* **renovate:** opt-in docker input for image-building post-upgrade tasks ([f08eea3](https://github.com/bitwise-media-group/github-workflows/commit/f08eea3749806e1179d05972bf20e74fa9ba9fb7))


### Bug Fixes

* **deps:** update dependency jdx/mise to v2026.11.5 ([#274](https://github.com/bitwise-media-group/github-workflows/issues/274)) ([f2823b1](https://github.com/bitwise-media-group/github-workflows/commit/f2823b1f5bd4434bec4e90eb21bc2a3503c5de43))
* **deps:** update dependency jdx/mise to v2026.11.6 ([#279](https://github.com/bitwise-media-group/github-workflows/issues/279)) ([983ba6b](https://github.com/bitwise-media-group/github-workflows/commit/983ba6baf4f3393b8fca7ce97de1acde969258b0))
* **deps:** update dependency jdx/mise to v2026.11.7 ([#281](https://github.com/bitwise-media-group/github-workflows/issues/281)) ([14451c8](https://github.com/bitwise-media-group/github-workflows/commit/14451c8789dad53e8575b450859c3ac40ef6d7d9))
* **deps:** update jdx/mise-action action to v5.2.8 ([#283](https://github.com/bitwise-media-group/github-workflows/issues/283)) ([6b77149](https://github.com/bitwise-media-group/github-workflows/commit/6b77149d83cf7817c5d11b42323cabeee68f2aff))
* **deps:** update renovatebot/github-action action to v46.3.13 ([#275](https://github.com/bitwise-media-group/github-workflows/issues/275)) ([d358ef9](https://github.com/bitwise-media-group/github-workflows/commit/d358ef9e28b92da6cdafa431ef2d3bcf241d87eb))
* **patchy-publish:** verify mise against its signed packslip ([41babe5](https://github.com/bitwise-media-group/github-workflows/commit/41babe5241cec9a8f261a5a664b01718fc6b812c))
* set up QEMU and buildx for multi-platform image builds in ci and patchy-publish ([60345f6](https://github.com/bitwise-media-group/github-workflows/commit/60345f6488e06e7d6a7ad3fe1efac0e88eb9ead5))

## [8.3.0](https://github.com/bitwise-media-group/github-workflows/compare/v8.2.1...v8.3.0) (2026-11-11)


### Features

* **renovate:** run on renovate/* CI completion and default-branch pushes ([5d8e371](https://github.com/bitwise-media-group/github-workflows/commit/5d8e371c132d91c252663851680c701795acce9d))

## [8.2.1](https://github.com/bitwise-media-group/github-workflows/compare/v8.2.0...v8.2.1) (2026-11-11)


### Bug Fixes

* **ci:** don't fail fork PRs on tokenless Codecov upload errors ([0d82d5f](https://github.com/bitwise-media-group/github-workflows/commit/0d82d5f9301d342ad13c8a6cde0f25858439c79d))
* **deps:** update dependency jdx/mise to v2026.11.4 ([#267](https://github.com/bitwise-media-group/github-workflows/issues/267)) ([450f97e](https://github.com/bitwise-media-group/github-workflows/commit/450f97e58cda3a02d73881acba6f41d6b1a3eecc))

## [8.2.0](https://github.com/bitwise-media-group/github-workflows/compare/v8.1.1...v8.2.0) (2026-11-11)


### Features

* **actions:** publish and promote patchy build artifacts on the release pipeline ([dfc3063](https://github.com/bitwise-media-group/github-workflows/commit/dfc30637c555ca50c8f18859e7e28118274dcaf6))
* **ci:** run the docs-build task as its own CI leg ([fbb08e6](https://github.com/bitwise-media-group/github-workflows/commit/fbb08e6f36357ebf3b59746b2cb1a540865bec7f))
* **ci:** upload lcov coverage ([b84aa20](https://github.com/bitwise-media-group/github-workflows/commit/b84aa20a9c124c8621701bc02ec2192cc1113c81))
* **release:** optionally publish docs on every push to main ([6033e6a](https://github.com/bitwise-media-group/github-workflows/commit/6033e6ad31dc8167ec1b8e1d30f45f55988c012e))


### Bug Fixes

* **deps:** update actions/add-to-project action to v2.0.1 ([#260](https://github.com/bitwise-media-group/github-workflows/issues/260)) ([c18daf6](https://github.com/bitwise-media-group/github-workflows/commit/c18daf615481edd02ab80c842555f86d280e3011))
* **deps:** update dependency jdx/mise to v2026.11.0 ([#251](https://github.com/bitwise-media-group/github-workflows/issues/251)) ([eddcc70](https://github.com/bitwise-media-group/github-workflows/commit/eddcc70d71a7924806028c28d8c8af4260d787a4))
* **deps:** update dependency jdx/mise to v2026.11.1 ([#254](https://github.com/bitwise-media-group/github-workflows/issues/254)) ([777f7ec](https://github.com/bitwise-media-group/github-workflows/commit/777f7ec9577d516908a0493c2d08bde2fb03b2e9))
* **deps:** update dependency jdx/mise to v2026.11.2 ([#255](https://github.com/bitwise-media-group/github-workflows/issues/255)) ([17d942a](https://github.com/bitwise-media-group/github-workflows/commit/17d942aac9aaf91245d3ac22258db6a6b0eab407))
* **deps:** update dependency jdx/mise to v2026.11.3 ([#258](https://github.com/bitwise-media-group/github-workflows/issues/258)) ([c8419eb](https://github.com/bitwise-media-group/github-workflows/commit/c8419eb6a82d08a02f4367aa7a90fd95ce8da393))
* **deps:** update dependency jdx/mise to v2026.11.4 ([#262](https://github.com/bitwise-media-group/github-workflows/issues/262)) ([541a0da](https://github.com/bitwise-media-group/github-workflows/commit/541a0da283ce886233153ec95001710a866bb8f5))
* **deps:** update docker/login-action action to v4.8.0 ([#256](https://github.com/bitwise-media-group/github-workflows/issues/256)) ([9a7c50d](https://github.com/bitwise-media-group/github-workflows/commit/9a7c50d256d8166e8403eda8da72238c30677737))
* **deps:** update github/codeql-action action to v4.39.2 ([#250](https://github.com/bitwise-media-group/github-workflows/issues/250)) ([23553c5](https://github.com/bitwise-media-group/github-workflows/commit/23553c5efe4fb57741acd1c56b7e1978d0ebc85a))
* **deps:** update github/codeql-action action to v4.39.3 ([#253](https://github.com/bitwise-media-group/github-workflows/issues/253)) ([1c6587b](https://github.com/bitwise-media-group/github-workflows/commit/1c6587bd02468cc6f99fe221ea14b5e7f8506ec7))
* **deps:** update jdx/mise-action action to v5.2.6 ([#247](https://github.com/bitwise-media-group/github-workflows/issues/247)) ([d1cc124](https://github.com/bitwise-media-group/github-workflows/commit/d1cc1240b4d97189513c40f9c61ac747c521b9d1))
* **deps:** update jdx/mise-action action to v5.2.7 ([#259](https://github.com/bitwise-media-group/github-workflows/issues/259)) ([4a6672c](https://github.com/bitwise-media-group/github-workflows/commit/4a6672c8aaed9b7322ae616b02989ad2893f7e45))
* **deps:** update renovatebot/github-action action to v46.3.12 ([#242](https://github.com/bitwise-media-group/github-workflows/issues/242)) ([2d2be51](https://github.com/bitwise-media-group/github-workflows/commit/2d2be51ee2d06287da094ca9dd7cfe5a9ae184c7))
* **deps:** update zizmorcore/zizmor-action action to v0.8.1 ([#249](https://github.com/bitwise-media-group/github-workflows/issues/249)) ([8b0b999](https://github.com/bitwise-media-group/github-workflows/commit/8b0b999041bc1e18edd68fccb44fe8007a831a3d))
* **examples:** scope release-patchy permissions to each job ([dfc3063](https://github.com/bitwise-media-group/github-workflows/commit/dfc30637c555ca50c8f18859e7e28118274dcaf6))
* **security:** run zizmor in its own job ([b9e904d](https://github.com/bitwise-media-group/github-workflows/commit/b9e904dcd9a67a03c52d3204f0ebfb50c6bc1790))

## [8.1.1](https://github.com/bitwise-media-group/github-workflows/compare/v8.1.0...v8.1.1) (2026-11-05)


### Bug Fixes

* **deps:** update dependency jdx/mise to v2026.10.22 ([#233](https://github.com/bitwise-media-group/github-workflows/issues/233)) ([ce65cce](https://github.com/bitwise-media-group/github-workflows/commit/ce65cce88b86d9455a6c1ea7e4777661e3b3eb23))
* **deps:** update dependency jdx/mise to v2026.10.23 ([#235](https://github.com/bitwise-media-group/github-workflows/issues/235)) ([6291405](https://github.com/bitwise-media-group/github-workflows/commit/6291405e66ccb21d294691d17acb00c017aac110))
* **deps:** update dependency jdx/mise to v2026.10.24 ([#236](https://github.com/bitwise-media-group/github-workflows/issues/236)) ([1249673](https://github.com/bitwise-media-group/github-workflows/commit/1249673fbb36775453c9e4daf66e8e8e9037108c))
* **deps:** update dependency jdx/mise to v2026.10.25 ([#238](https://github.com/bitwise-media-group/github-workflows/issues/238)) ([da38673](https://github.com/bitwise-media-group/github-workflows/commit/da386731f08a097b85eb092f1b1febabda682fdc))
* **deps:** update jdx/mise-action action to v5.2.5 ([#239](https://github.com/bitwise-media-group/github-workflows/issues/239)) ([954f8b3](https://github.com/bitwise-media-group/github-workflows/commit/954f8b32b876ca2691eb249d5ddbbbf35749ebf3))
* **deps:** update renovatebot/github-action action to v46.3.11 ([#237](https://github.com/bitwise-media-group/github-workflows/issues/237)) ([afc64dc](https://github.com/bitwise-media-group/github-workflows/commit/afc64dca73cd92e274b78e4410c5f996b9aa8029))
* **release:** free runner disk space before the goreleaser build ([6135ea8](https://github.com/bitwise-media-group/github-workflows/commit/6135ea8568edfca789dbb6bfc1ebb7d63023d985))

## [8.1.0](https://github.com/bitwise-media-group/github-workflows/compare/v8.0.1...v8.1.0) (2026-10-31)


### Features

* **release:** run the repo's release and docs-build mise tasks ([62f05ec](https://github.com/bitwise-media-group/github-workflows/commit/62f05ec17d034b63bdf4430af380bbc2e5000a2c))


### Bug Fixes

* **deps:** update dependency jdx/mise to v2026.10.15 ([#216](https://github.com/bitwise-media-group/github-workflows/issues/216)) ([2f9c5f1](https://github.com/bitwise-media-group/github-workflows/commit/2f9c5f170541fb3126646b70ad8eccf278e2f3a8))
* **deps:** update dependency jdx/mise to v2026.10.17 ([#219](https://github.com/bitwise-media-group/github-workflows/issues/219)) ([14f0f06](https://github.com/bitwise-media-group/github-workflows/commit/14f0f06a81e8acfbc2f22070f16e524e73cf4638))
* **deps:** update dependency jdx/mise to v2026.10.18 ([#222](https://github.com/bitwise-media-group/github-workflows/issues/222)) ([8541920](https://github.com/bitwise-media-group/github-workflows/commit/854192099fd63f6a5a448b15357c7bee3b4bc616))
* **deps:** update dependency jdx/mise to v2026.10.19 ([#226](https://github.com/bitwise-media-group/github-workflows/issues/226)) ([568ac00](https://github.com/bitwise-media-group/github-workflows/commit/568ac00af15271d97599afc4b5ee8bf6562d03c9))
* **deps:** update dependency jdx/mise to v2026.10.20 ([#228](https://github.com/bitwise-media-group/github-workflows/issues/228)) ([8047ca5](https://github.com/bitwise-media-group/github-workflows/commit/8047ca5b065febb6ec29881e8048c8599cdc9e8d))
* **deps:** update dependency jdx/mise to v2026.10.21 ([#229](https://github.com/bitwise-media-group/github-workflows/issues/229)) ([f697d49](https://github.com/bitwise-media-group/github-workflows/commit/f697d493157959735fcffe98da223a7f7f94b16a))
* **deps:** update docker/login-action action to v4.7.0 ([#224](https://github.com/bitwise-media-group/github-workflows/issues/224)) ([2fa0fe1](https://github.com/bitwise-media-group/github-workflows/commit/2fa0fe16bfbb23e34aad8d0e001555067a7965ea))
* **deps:** update github/codeql-action action to v4.39.1 ([#221](https://github.com/bitwise-media-group/github-workflows/issues/221)) ([d0d0880](https://github.com/bitwise-media-group/github-workflows/commit/d0d0880bbdf52e1d8b4e5d578260b17e1a7615f1))
* **deps:** update jdx/mise-action action to v5.2.1 ([#217](https://github.com/bitwise-media-group/github-workflows/issues/217)) ([8260708](https://github.com/bitwise-media-group/github-workflows/commit/82607084bc3c708f3f08fda3c441712bce81716a))
* **deps:** update jdx/mise-action action to v5.2.2 ([#220](https://github.com/bitwise-media-group/github-workflows/issues/220)) ([426eeba](https://github.com/bitwise-media-group/github-workflows/commit/426eebacaa7b728c6d76799e389cf0b42fbd4371))
* **deps:** update jdx/mise-action action to v5.2.3 ([#225](https://github.com/bitwise-media-group/github-workflows/issues/225)) ([b5e0172](https://github.com/bitwise-media-group/github-workflows/commit/b5e0172c743811c67074b020575c797c13254fbe))
* **deps:** update jdx/mise-action action to v5.2.4 ([#230](https://github.com/bitwise-media-group/github-workflows/issues/230)) ([c33dc7c](https://github.com/bitwise-media-group/github-workflows/commit/c33dc7ce172139150ab5541bdb697b82c1a1c22a))
* **deps:** update renovatebot/github-action action to v46.3.10 ([#227](https://github.com/bitwise-media-group/github-workflows/issues/227)) ([c88a61e](https://github.com/bitwise-media-group/github-workflows/commit/c88a61e58e36914b01ac833e7ceda2e462657ccd))
* **deps:** update zizmorcore/zizmor-action action to v0.8.0 ([#223](https://github.com/bitwise-media-group/github-workflows/issues/223)) ([e29f41f](https://github.com/bitwise-media-group/github-workflows/commit/e29f41febd0f4cd8f7c9df7366569a77a5b6b4f8))

## [8.0.1](https://github.com/bitwise-media-group/github-workflows/compare/v8.0.0...v8.0.1) (2026-10-22)


### Bug Fixes

* **ci:** upload test results via codecov-action ([044fb16](https://github.com/bitwise-media-group/github-workflows/commit/044fb16239003c9cff4095bcb7fef060f6a61876))
* **deps:** update actions ([#193](https://github.com/bitwise-media-group/github-workflows/issues/193)) ([4598a6a](https://github.com/bitwise-media-group/github-workflows/commit/4598a6adac2ad3682a93e2a5ce7dc7a7f07ba2f9))
* **deps:** update actions/create-github-app-token action to v3.3.0 ([#204](https://github.com/bitwise-media-group/github-workflows/issues/204)) ([8f61fa6](https://github.com/bitwise-media-group/github-workflows/commit/8f61fa60a86f9d9d7f7016e16ca6fed82bac6aad))
* **deps:** update dependency jdx/mise to v2026.10.10 ([#206](https://github.com/bitwise-media-group/github-workflows/issues/206)) ([300b4b2](https://github.com/bitwise-media-group/github-workflows/commit/300b4b24c62b4ed03c828729fcd6753a29e94e34))
* **deps:** update dependency jdx/mise to v2026.10.11 ([#208](https://github.com/bitwise-media-group/github-workflows/issues/208)) ([6bcf956](https://github.com/bitwise-media-group/github-workflows/commit/6bcf9567ade893c46d247714a240928fc3d518cf))
* **deps:** update dependency jdx/mise to v2026.10.12 ([#212](https://github.com/bitwise-media-group/github-workflows/issues/212)) ([ae0f042](https://github.com/bitwise-media-group/github-workflows/commit/ae0f0427a9a9078b6f9c76c65d1fcc055df42507))
* **deps:** update dependency jdx/mise to v2026.10.13 ([#213](https://github.com/bitwise-media-group/github-workflows/issues/213)) ([d97e6af](https://github.com/bitwise-media-group/github-workflows/commit/d97e6afe11a62d7aa690f4179c28ecb521e56b25))
* **deps:** update dependency jdx/mise to v2026.10.14 ([#214](https://github.com/bitwise-media-group/github-workflows/issues/214)) ([145a634](https://github.com/bitwise-media-group/github-workflows/commit/145a6349b0a5477527d5701b5e091b0d5195fad7))
* **deps:** update dependency jdx/mise to v2026.10.4 ([#194](https://github.com/bitwise-media-group/github-workflows/issues/194)) ([2b4ae41](https://github.com/bitwise-media-group/github-workflows/commit/2b4ae41151de5219033b122924aab8ac5c6f6036))
* **deps:** update dependency jdx/mise to v2026.10.5 ([#197](https://github.com/bitwise-media-group/github-workflows/issues/197)) ([0ebea76](https://github.com/bitwise-media-group/github-workflows/commit/0ebea7648cf1b5218e6f18431d841c6d37d5c3f4))
* **deps:** update dependency jdx/mise to v2026.10.6 ([#198](https://github.com/bitwise-media-group/github-workflows/issues/198)) ([01edaf8](https://github.com/bitwise-media-group/github-workflows/commit/01edaf8b329965fd4585a5b5b9339852499575a7))
* **deps:** update dependency jdx/mise to v2026.10.7 ([#199](https://github.com/bitwise-media-group/github-workflows/issues/199)) ([fa94c0e](https://github.com/bitwise-media-group/github-workflows/commit/fa94c0e9a18151a0ed4db1902e9bea42d3ffd618))
* **deps:** update dependency jdx/mise to v2026.10.8 ([#200](https://github.com/bitwise-media-group/github-workflows/issues/200)) ([402abfa](https://github.com/bitwise-media-group/github-workflows/commit/402abfab8075de1f623a6934eb35ef41fb1c97b7))
* **deps:** update dependency jdx/mise to v2026.10.9 ([#205](https://github.com/bitwise-media-group/github-workflows/issues/205)) ([16bae39](https://github.com/bitwise-media-group/github-workflows/commit/16bae39571efa700846aeb4c3c3992a7add5ae0e))
* **deps:** update github/codeql-action action to v4.38.3 ([#196](https://github.com/bitwise-media-group/github-workflows/issues/196)) ([49e7a56](https://github.com/bitwise-media-group/github-workflows/commit/49e7a564615c9976a9dfec553824db045e899462))
* **deps:** update github/codeql-action action to v4.39.0 ([#209](https://github.com/bitwise-media-group/github-workflows/issues/209)) ([b31f372](https://github.com/bitwise-media-group/github-workflows/commit/b31f3721f23588307709dae390b7ab0400216088))
* **deps:** update jdx/mise-action action to v5.1.2 ([#202](https://github.com/bitwise-media-group/github-workflows/issues/202)) ([3f33e25](https://github.com/bitwise-media-group/github-workflows/commit/3f33e2545c7f21fffa1dfdaa5d782bc8b60216f5))
* **deps:** update jdx/mise-action action to v5.2.0 ([#211](https://github.com/bitwise-media-group/github-workflows/issues/211)) ([c296d8a](https://github.com/bitwise-media-group/github-workflows/commit/c296d8a8a9bb4c9418924e0f164332f1fc9d675b))
* **deps:** update renovatebot/github-action action to v46.3.8 ([#201](https://github.com/bitwise-media-group/github-workflows/issues/201)) ([90adfbf](https://github.com/bitwise-media-group/github-workflows/commit/90adfbfdb92ffdaf6607acdb35093fbcf9bc06ec))
* **deps:** update renovatebot/github-action action to v46.3.9 ([#215](https://github.com/bitwise-media-group/github-workflows/issues/215)) ([f9f9a95](https://github.com/bitwise-media-group/github-workflows/commit/f9f9a9514c80fe4493dd9e9e3ba270e36bd3b0c5))
* **deps:** update zizmorcore/zizmor-action action to v0.7.0 ([#207](https://github.com/bitwise-media-group/github-workflows/issues/207)) ([f1a0996](https://github.com/bitwise-media-group/github-workflows/commit/f1a0996f5f468487b7ee1cf269819f4786456285))
* **deps:** update zizmorcore/zizmor-action action to v0.7.1 ([#210](https://github.com/bitwise-media-group/github-workflows/issues/210)) ([e9994de](https://github.com/bitwise-media-group/github-workflows/commit/e9994de63d0b4ef9c8b8239d6a4b8ecb37548f57))

## [8.0.0](https://github.com/bitwise-media-group/github-workflows/compare/v7.0.1...v8.0.0) (2026-10-09)


### ⚠ BREAKING CHANGES

* **release:** the homebrew-tap-token secret is removed from release.yaml; callers passing it must drop it. A .goreleaser.yaml that publishes a Homebrew cask now requires app-client-id + app-private-key, with the App installed on the tap repository, and should push the cask to bot/<repo>-{{ .Tag }} with pull_request enabled so the release workflow can merge it.

### Features

* **release:** push the homebrew cask with an app token and publish the release last ([408ba17](https://github.com/bitwise-media-group/github-workflows/commit/408ba17bd3db5ff63079986fcbda52f02bd7b98a))


### Bug Fixes

* **renovate:** save the repository cache only from trusted runs ([98a180b](https://github.com/bitwise-media-group/github-workflows/commit/98a180b221f8906f1af04c08717ff431a7c0d7b6))

## [7.0.1](https://github.com/bitwise-media-group/github-workflows/compare/v7.0.0...v7.0.1) (2026-10-08)


### Bug Fixes

* **deps:** update dependency jdx/mise to v2026.10.2 ([#185](https://github.com/bitwise-media-group/github-workflows/issues/185)) ([8bb7caa](https://github.com/bitwise-media-group/github-workflows/commit/8bb7caa5857499492db56e246161d4643f8f18c6))
* **deps:** update dependency jdx/mise to v2026.10.3 ([#188](https://github.com/bitwise-media-group/github-workflows/issues/188)) ([0e16d4b](https://github.com/bitwise-media-group/github-workflows/commit/0e16d4bc630a97e0883e93e9ff014f282ac53809))
* **deps:** update jdx/mise-action action to v5.1.0 ([#183](https://github.com/bitwise-media-group/github-workflows/issues/183)) ([c677240](https://github.com/bitwise-media-group/github-workflows/commit/c6772400f87ce63a2fc1cc2ece29f5b1b162b1b5))
* **deps:** update jdx/mise-action action to v5.1.1 ([#186](https://github.com/bitwise-media-group/github-workflows/issues/186)) ([832d081](https://github.com/bitwise-media-group/github-workflows/commit/832d0813944c52f6b2526b8195d857095bc47dfd))
* **deps:** update renovatebot/github-action action to v46.3.7 ([#187](https://github.com/bitwise-media-group/github-workflows/issues/187)) ([64a7ae4](https://github.com/bitwise-media-group/github-workflows/commit/64a7ae4eed188f2783e5473084500895f179bc92))

## [7.0.0](https://github.com/bitwise-media-group/github-workflows/compare/v6.3.0...v7.0.0) (2026-10-06)


### ⚠ BREAKING CHANGES

* the go-version-file, node-version-file and cache-dependency-path inputs are removed from ci.yaml, and go-version-file from security.yaml and release.yaml; callers passing them must drop them. Go now follows the mise pin (GOTOOLCHAIN=auto still honours a newer go.mod directive), and CI no longer restores setup-go's module/build cache or setup-node's npm cache.
* dependabot-merge.yaml, dependabot-dist.yaml and update-tools.yaml no longer exist. Callers pinned to a commit SHA keep working; callers on a floating tag must move to Renovate or stay on v6.

### Features

* install every toolchain from the mise pins instead of setup-* actions ([4c2a63e](https://github.com/bitwise-media-group/github-workflows/commit/4c2a63edb3f510bee3d3aed7455ecc52a4ee38ae))
* remove the dependabot-merge, dependabot-dist and update-tools workflows ([8db57bf](https://github.com/bitwise-media-group/github-workflows/commit/8db57bfb2ddd698c70a1c50f2300c0053dbf0f09))
* **renovate:** add a per-repository renovate workflow ([6f8b860](https://github.com/bitwise-media-group/github-workflows/commit/6f8b86018f5ea41e6a20109d92268db6545d57d0))


### Bug Fixes

* **deps:** update codecov/codecov-action action to v7.1.0 ([#157](https://github.com/bitwise-media-group/github-workflows/issues/157)) ([2a01f25](https://github.com/bitwise-media-group/github-workflows/commit/2a01f25f42aec58fc5f7e7b91987a9447a5b3b46))
* **deps:** update codecov/codecov-action action to v7.1.1 ([#163](https://github.com/bitwise-media-group/github-workflows/issues/163)) ([99a37e5](https://github.com/bitwise-media-group/github-workflows/commit/99a37e558d2f4c409cd793fa76435b795f919933))
* **deps:** update dependency jdx/mise to v2026.10.0 ([#180](https://github.com/bitwise-media-group/github-workflows/issues/180)) ([e52c667](https://github.com/bitwise-media-group/github-workflows/commit/e52c6677501b0c80da1023d64995d014faba0418))
* **deps:** update dependency jdx/mise to v2026.10.1 ([#181](https://github.com/bitwise-media-group/github-workflows/issues/181)) ([dc3d0bf](https://github.com/bitwise-media-group/github-workflows/commit/dc3d0bf64cb7a742d2ac6d137b9c136ca0859e97))
* **deps:** update dependency jdx/mise to v2026.9.10 ([#162](https://github.com/bitwise-media-group/github-workflows/issues/162)) ([594fdad](https://github.com/bitwise-media-group/github-workflows/commit/594fdad627801dc223f96d7c84c360fbec8fa055))
* **deps:** update dependency jdx/mise to v2026.9.11 ([#164](https://github.com/bitwise-media-group/github-workflows/issues/164)) ([08ca2b2](https://github.com/bitwise-media-group/github-workflows/commit/08ca2b2ab4197d1d93d70d7f17214f400248c7d0))
* **deps:** update dependency jdx/mise to v2026.9.12 ([#166](https://github.com/bitwise-media-group/github-workflows/issues/166)) ([e8272a5](https://github.com/bitwise-media-group/github-workflows/commit/e8272a545ee5d179f54759e569226278047fd73e))
* **deps:** update dependency jdx/mise to v2026.9.13 ([#170](https://github.com/bitwise-media-group/github-workflows/issues/170)) ([35e1258](https://github.com/bitwise-media-group/github-workflows/commit/35e125843be6dc1ac1deae5c20b77404381ab65f))
* **deps:** update dependency jdx/mise to v2026.9.14 ([#171](https://github.com/bitwise-media-group/github-workflows/issues/171)) ([70be577](https://github.com/bitwise-media-group/github-workflows/commit/70be5770d8b854abf90a1ff982ceb8d63cec8024))
* **deps:** update dependency jdx/mise to v2026.9.15 ([#173](https://github.com/bitwise-media-group/github-workflows/issues/173)) ([b999303](https://github.com/bitwise-media-group/github-workflows/commit/b999303b6b67ea47f0a61f44df1e98767bf17bd7))
* **deps:** update dependency jdx/mise to v2026.9.16 ([#175](https://github.com/bitwise-media-group/github-workflows/issues/175)) ([cd9d307](https://github.com/bitwise-media-group/github-workflows/commit/cd9d3073fb5d8dee1ea2f9e059ab46d053d9b563))
* **deps:** update dependency jdx/mise to v2026.9.17 ([#177](https://github.com/bitwise-media-group/github-workflows/issues/177)) ([744d4a8](https://github.com/bitwise-media-group/github-workflows/commit/744d4a892c6751417b78202826d27f9d81e27243))
* **deps:** update dependency jdx/mise to v2026.9.18 ([#179](https://github.com/bitwise-media-group/github-workflows/issues/179)) ([cb0524c](https://github.com/bitwise-media-group/github-workflows/commit/cb0524c506bf6d7d8333b61cc4335c93623be4bb))
* **deps:** update dependency jdx/mise to v2026.9.2 ([#145](https://github.com/bitwise-media-group/github-workflows/issues/145)) ([76d694b](https://github.com/bitwise-media-group/github-workflows/commit/76d694b39e30f957a9b42a9690011bf8520d676e))
* **deps:** update dependency jdx/mise to v2026.9.3 ([#146](https://github.com/bitwise-media-group/github-workflows/issues/146)) ([554776f](https://github.com/bitwise-media-group/github-workflows/commit/554776f51e76fb5e40eae944445a09192b295109))
* **deps:** update dependency jdx/mise to v2026.9.4 ([#149](https://github.com/bitwise-media-group/github-workflows/issues/149)) ([86d38c0](https://github.com/bitwise-media-group/github-workflows/commit/86d38c03362a0b3356192fb2079edd0e91196809))
* **deps:** update dependency jdx/mise to v2026.9.5 ([#150](https://github.com/bitwise-media-group/github-workflows/issues/150)) ([22634c5](https://github.com/bitwise-media-group/github-workflows/commit/22634c57f3ec380c48a3c1dc786665c0eebba7dd))
* **deps:** update dependency jdx/mise to v2026.9.6 ([#152](https://github.com/bitwise-media-group/github-workflows/issues/152)) ([f364cf9](https://github.com/bitwise-media-group/github-workflows/commit/f364cf9324f0478c6347bc28df6a4d309b6428cc))
* **deps:** update dependency jdx/mise to v2026.9.7 ([#153](https://github.com/bitwise-media-group/github-workflows/issues/153)) ([050cadd](https://github.com/bitwise-media-group/github-workflows/commit/050cadd0b06c0cd40ad29534310e9e660c2505bf))
* **deps:** update dependency jdx/mise to v2026.9.8 ([#156](https://github.com/bitwise-media-group/github-workflows/issues/156)) ([114feaf](https://github.com/bitwise-media-group/github-workflows/commit/114feafbf987899508650b83073605aa5bee0a6f))
* **deps:** update dependency jdx/mise to v2026.9.9 ([#158](https://github.com/bitwise-media-group/github-workflows/issues/158)) ([69f27ac](https://github.com/bitwise-media-group/github-workflows/commit/69f27ac8427ae252d384c9bf3d5a35a58ef4e459))
* **deps:** update docker/setup-buildx-action action to v4.4.0 ([#159](https://github.com/bitwise-media-group/github-workflows/issues/159)) ([6e973dc](https://github.com/bitwise-media-group/github-workflows/commit/6e973dc69b27bf1544fb64dbfdf09dbb562affd9))
* **deps:** update docker/setup-buildx-action action to v4.4.1 ([#161](https://github.com/bitwise-media-group/github-workflows/issues/161)) ([0dd307b](https://github.com/bitwise-media-group/github-workflows/commit/0dd307b4d05ba718876d5cd0c29d3a88b515d4d4))
* **deps:** update docker/setup-qemu-action action to v4.4.0 ([#160](https://github.com/bitwise-media-group/github-workflows/issues/160)) ([c8b6c75](https://github.com/bitwise-media-group/github-workflows/commit/c8b6c758e7bdf21e4aee0d97b9a75c7b26792924))
* **deps:** update github/codeql-action action to v4.38.0 ([#148](https://github.com/bitwise-media-group/github-workflows/issues/148)) ([8d84310](https://github.com/bitwise-media-group/github-workflows/commit/8d843100e815f00889d1bfc4b6cb51c81ec6fbdb))
* **deps:** update github/codeql-action action to v4.38.1 ([#165](https://github.com/bitwise-media-group/github-workflows/issues/165)) ([08fdf22](https://github.com/bitwise-media-group/github-workflows/commit/08fdf222534af6a0ed9dfe1a850b12c6b868794c))
* **deps:** update github/codeql-action action to v4.38.2 ([#169](https://github.com/bitwise-media-group/github-workflows/issues/169)) ([bc58cda](https://github.com/bitwise-media-group/github-workflows/commit/bc58cdab16553ed5ebc366c441f12d0a1dc84150))
* **deps:** update jdx/mise-action action to v5 ([#176](https://github.com/bitwise-media-group/github-workflows/issues/176)) ([1b2ac57](https://github.com/bitwise-media-group/github-workflows/commit/1b2ac57feb273266537b9f5241e49783eadbb90c))
* **deps:** update renovatebot/github-action action to v46.2.6 ([#144](https://github.com/bitwise-media-group/github-workflows/issues/144)) ([43187f3](https://github.com/bitwise-media-group/github-workflows/commit/43187f322d94b75805b0ec83913b98c0f699b169))
* **deps:** update renovatebot/github-action action to v46.3.0 ([#151](https://github.com/bitwise-media-group/github-workflows/issues/151)) ([a0f4d84](https://github.com/bitwise-media-group/github-workflows/commit/a0f4d8484e3c96ccecb9d4080b7409b3cbec67f5))
* **deps:** update renovatebot/github-action action to v46.3.1 ([#154](https://github.com/bitwise-media-group/github-workflows/issues/154)) ([00fa0b0](https://github.com/bitwise-media-group/github-workflows/commit/00fa0b0df7d111d40c92a7baeadacc5f4e879135))
* **deps:** update renovatebot/github-action action to v46.3.2 ([#167](https://github.com/bitwise-media-group/github-workflows/issues/167)) ([eb1232c](https://github.com/bitwise-media-group/github-workflows/commit/eb1232c0258c968dfbc2d1c2191ea8fe65e728b8))
* **deps:** update renovatebot/github-action action to v46.3.3 ([#168](https://github.com/bitwise-media-group/github-workflows/issues/168)) ([78a47e7](https://github.com/bitwise-media-group/github-workflows/commit/78a47e7cb5fee6ecb8c3349b2b8467cbae66c29b))
* **deps:** update renovatebot/github-action action to v46.3.4 ([#172](https://github.com/bitwise-media-group/github-workflows/issues/172)) ([352beaa](https://github.com/bitwise-media-group/github-workflows/commit/352beaa6739d6cfe5153f9125158a732342d15c2))
* **deps:** update renovatebot/github-action action to v46.3.5 ([#174](https://github.com/bitwise-media-group/github-workflows/issues/174)) ([db39795](https://github.com/bitwise-media-group/github-workflows/commit/db39795178eaceab6b32c0f5cddcb9e173fbfa48))
* **deps:** update renovatebot/github-action action to v46.3.6 ([#178](https://github.com/bitwise-media-group/github-workflows/issues/178)) ([271c6bc](https://github.com/bitwise-media-group/github-workflows/commit/271c6bcb2929f16bf117c62c41dac93c42beeb9e))
* **deps:** update zizmorcore/zizmor-action action to v0.6.4 ([#147](https://github.com/bitwise-media-group/github-workflows/issues/147)) ([eb8ac1a](https://github.com/bitwise-media-group/github-workflows/commit/eb8ac1a8f97eab92108917f53160888103ca6b82))

## [6.3.0](https://github.com/bitwise-media-group/github-workflows/compare/v6.2.0...v6.3.0) (2026-09-07)


### Features

* **release:** sign and notarize macOS binaries via goreleaser notarize.macos ([0c8828c](https://github.com/bitwise-media-group/github-workflows/commit/0c8828cdda1e76c6559a934520f9036d38614eac))


### Bug Fixes

* **deps:** update actions/deploy-pages action to v5.0.1 ([#135](https://github.com/bitwise-media-group/github-workflows/issues/135)) ([5bde981](https://github.com/bitwise-media-group/github-workflows/commit/5bde981478081e6fefa4603d4999b58e5dcf5d8b))
* **deps:** update astral-sh/setup-uv action to v10 ([#114](https://github.com/bitwise-media-group/github-workflows/issues/114)) ([e805d08](https://github.com/bitwise-media-group/github-workflows/commit/e805d08a14e348b1b15850e8cca351c6223ea864))
* **deps:** update dependency jdx/mise to v2026.8.10 ([#122](https://github.com/bitwise-media-group/github-workflows/issues/122)) ([7a95699](https://github.com/bitwise-media-group/github-workflows/commit/7a95699deb26fb3586b41e9a95f3c45ddca2350e))
* **deps:** update dependency jdx/mise to v2026.8.11 ([#124](https://github.com/bitwise-media-group/github-workflows/issues/124)) ([4509c5f](https://github.com/bitwise-media-group/github-workflows/commit/4509c5f11fb2d04c55d18b60fcd514cba19a0fee))
* **deps:** update dependency jdx/mise to v2026.8.12 ([#125](https://github.com/bitwise-media-group/github-workflows/issues/125)) ([aeaa806](https://github.com/bitwise-media-group/github-workflows/commit/aeaa806384542451285e2393c15a0cc9611f6d64))
* **deps:** update dependency jdx/mise to v2026.8.14 ([#127](https://github.com/bitwise-media-group/github-workflows/issues/127)) ([3f3b3fd](https://github.com/bitwise-media-group/github-workflows/commit/3f3b3fd38f35a578b675a726f3895a4f7588c218))
* **deps:** update dependency jdx/mise to v2026.8.15 ([#131](https://github.com/bitwise-media-group/github-workflows/issues/131)) ([f082951](https://github.com/bitwise-media-group/github-workflows/commit/f08295180c3ed1178e06cb6590e76e1df94e33e2))
* **deps:** update dependency jdx/mise to v2026.8.16 ([#132](https://github.com/bitwise-media-group/github-workflows/issues/132)) ([69da67b](https://github.com/bitwise-media-group/github-workflows/commit/69da67bcb357c25f3aa10f8d66bf82bb867a3cd0))
* **deps:** update dependency jdx/mise to v2026.8.5 ([#113](https://github.com/bitwise-media-group/github-workflows/issues/113)) ([0e0d526](https://github.com/bitwise-media-group/github-workflows/commit/0e0d5269e69b686dd0f6cb821c546bfb73e7f933))
* **deps:** update dependency jdx/mise to v2026.8.6 ([#118](https://github.com/bitwise-media-group/github-workflows/issues/118)) ([02a90c1](https://github.com/bitwise-media-group/github-workflows/commit/02a90c149f9aa7e010ad3ec7071bda7ed7ffc9a8))
* **deps:** update dependency jdx/mise to v2026.8.8 ([#119](https://github.com/bitwise-media-group/github-workflows/issues/119)) ([f375ae6](https://github.com/bitwise-media-group/github-workflows/commit/f375ae685ae83965106e9b4b880818ff93bbac7c))
* **deps:** update dependency jdx/mise to v2026.8.9 ([#121](https://github.com/bitwise-media-group/github-workflows/issues/121)) ([4a065c5](https://github.com/bitwise-media-group/github-workflows/commit/4a065c5304057587a6236fe97cc10d3e4f9be7b2))
* **deps:** update dependency jdx/mise to v2026.9.0 ([#133](https://github.com/bitwise-media-group/github-workflows/issues/133)) ([32c5436](https://github.com/bitwise-media-group/github-workflows/commit/32c5436406f9997226ce4be33c7816825f35cbc3))
* **deps:** update dependency jdx/mise to v2026.9.1 ([#136](https://github.com/bitwise-media-group/github-workflows/issues/136)) ([b71bbfa](https://github.com/bitwise-media-group/github-workflows/commit/b71bbfaff46d81d1c6c67728790f50d50151d2ba))
* **deps:** update docker/setup-buildx-action action to v4.3.0 ([#120](https://github.com/bitwise-media-group/github-workflows/issues/120)) ([65e9de5](https://github.com/bitwise-media-group/github-workflows/commit/65e9de55b99a7e5087ef741b484d70e0f68327c5))
* **deps:** update docker/setup-qemu-action action to v4.3.0 ([#134](https://github.com/bitwise-media-group/github-workflows/issues/134)) ([507d8fe](https://github.com/bitwise-media-group/github-workflows/commit/507d8fe406e7ee85d5124f278c8b132429557344))
* **deps:** update github/codeql-action action to v4.37.7 ([#117](https://github.com/bitwise-media-group/github-workflows/issues/117)) ([9ed478e](https://github.com/bitwise-media-group/github-workflows/commit/9ed478ed7b0b240afba28117532f6469ca97d629))
* **deps:** update github/codeql-action action to v4.37.8 ([#123](https://github.com/bitwise-media-group/github-workflows/issues/123)) ([eb198bc](https://github.com/bitwise-media-group/github-workflows/commit/eb198bc72a5654c00426566f1b35204eb8a7e737))
* **deps:** update github/codeql-action action to v4.37.9 ([#128](https://github.com/bitwise-media-group/github-workflows/issues/128)) ([d9296d3](https://github.com/bitwise-media-group/github-workflows/commit/d9296d3c6ffd6bb64bb5b5fb367d05dc42101089))
* **deps:** update jdx/mise-action action to v4.2.5 ([#116](https://github.com/bitwise-media-group/github-workflows/issues/116)) ([e3cb682](https://github.com/bitwise-media-group/github-workflows/commit/e3cb68276ee2b6cc0edce5df31fe32807777f45a))
* **deps:** update jdx/mise-action action to v4.3.0 ([#126](https://github.com/bitwise-media-group/github-workflows/issues/126)) ([f3ee43a](https://github.com/bitwise-media-group/github-workflows/commit/f3ee43af4d7c6265fee233db8a94b5627fd13ed3))
* **deps:** update zizmorcore/zizmor-action action to v0.6.3 ([#129](https://github.com/bitwise-media-group/github-workflows/issues/129)) ([cea5d48](https://github.com/bitwise-media-group/github-workflows/commit/cea5d48be390e651ea1d9c1a1218b034384b9a07))

## [6.2.0](https://github.com/bitwise-media-group/github-workflows/compare/v6.1.1...v6.2.0) (2026-08-15)


### Features

* **merge:** squash-merge Renovate pull requests instead of fast-forwarding ([52cd8d7](https://github.com/bitwise-media-group/github-workflows/commit/52cd8d7d7c46ae2217aa0e5a1da03e6329b98ebc))


### Bug Fixes

* **deps:** update dependency jdx/mise to v2026.8.4 ([#111](https://github.com/bitwise-media-group/github-workflows/issues/111)) ([96a3ac2](https://github.com/bitwise-media-group/github-workflows/commit/96a3ac249b29263ba24077ebb5ed50935df7c714))
* v-prefix the mise-action version input so renovate can track it ([feb4025](https://github.com/bitwise-media-group/github-workflows/commit/feb4025a6103af72896ba2abdfb8fb9cf710a28c))

## [6.1.1](https://github.com/bitwise-media-group/github-workflows/compare/v6.1.0...v6.1.1) (2026-08-13)


### Bug Fixes

* **deps:** Bump jdx/mise-action from 4.2.3 to 4.2.4 ([#101](https://github.com/bitwise-media-group/github-workflows/issues/101)) ([2d0c51e](https://github.com/bitwise-media-group/github-workflows/commit/2d0c51e77b3db00631c48f7119c8c8e9bbf2b050))
* **update-tools:** create the bump commit via the API so it lands verified ([c374777](https://github.com/bitwise-media-group/github-workflows/commit/c3747772888d4d93b6befe550723ab2eafad7c1f))

## [6.1.0](https://github.com/bitwise-media-group/github-workflows/compare/v6.0.3...v6.1.0) (2026-08-12)


### Features

* add reusable update-tools workflow ([c9a856e](https://github.com/bitwise-media-group/github-workflows/commit/c9a856eef976e71158fdd83b1aaff6b86442afc4))


### Bug Fixes

* **deps:** Bump actions/attest from 4.2.1 to 4.2.2 in the actions group ([#98](https://github.com/bitwise-media-group/github-workflows/issues/98)) ([7a86caa](https://github.com/bitwise-media-group/github-workflows/commit/7a86caa73e6a79501414d543b71e39ec9597476a))
* **deps:** Bump jdx/mise-action from 4.2.3 to 4.2.4 ([#95](https://github.com/bitwise-media-group/github-workflows/issues/95)) ([b63a9df](https://github.com/bitwise-media-group/github-workflows/commit/b63a9df90c997991a7811daa8d36b81531926aff))
* **deps:** Bump the github group with 2 updates ([#94](https://github.com/bitwise-media-group/github-workflows/issues/94)) ([8104aab](https://github.com/bitwise-media-group/github-workflows/commit/8104aabfa7dc55d93ba02d73a9e73afa73cec8e6))
* **deps:** Bump the github group with 2 updates ([#99](https://github.com/bitwise-media-group/github-workflows/issues/99)) ([cf38444](https://github.com/bitwise-media-group/github-workflows/commit/cf384447023c497fb6ce5e277cd8e2f82824b944))
* **deps:** Bump zizmorcore/zizmor-action from 0.6.1 to 0.6.2 ([#96](https://github.com/bitwise-media-group/github-workflows/issues/96)) ([9906493](https://github.com/bitwise-media-group/github-workflows/commit/99064937b94f76dab8fd836bbf08be79e3b2ba95))

## [6.0.3](https://github.com/bitwise-media-group/github-workflows/compare/v6.0.2...v6.0.3) (2026-08-07)


### Bug Fixes

* **deps:** Bump actions/attest from 4.2.0 to 4.2.1 in the actions group ([#91](https://github.com/bitwise-media-group/github-workflows/issues/91)) ([307e7a0](https://github.com/bitwise-media-group/github-workflows/commit/307e7a09d7a56555c0c5d6004bdf05159de8e72e))
* **deps:** Bump docker/login-action from 4.5.1 to 4.5.2 ([#89](https://github.com/bitwise-media-group/github-workflows/issues/89)) ([7884db5](https://github.com/bitwise-media-group/github-workflows/commit/7884db5e93b5b9b65d4ec12d7ee3a9fd1dd8ef5a))
* **deps:** Bump docker/login-action from 4.5.2 to 4.6.0 ([#92](https://github.com/bitwise-media-group/github-workflows/issues/92)) ([acf5d24](https://github.com/bitwise-media-group/github-workflows/commit/acf5d24314f6d56df68278dcf1e7d6dcfa16a7b3))
* **deps:** Bump the github group with 2 updates ([#93](https://github.com/bitwise-media-group/github-workflows/issues/93)) ([3ef4685](https://github.com/bitwise-media-group/github-workflows/commit/3ef4685b5485a174730adc4804b24030b180fe5a))

## [6.0.2](https://github.com/bitwise-media-group/github-workflows/compare/v6.0.1...v6.0.2) (2026-08-01)


### Bug Fixes

* **dependabot-dist:** create the dist rebuild commit via the API so it is signed ([dfa38fe](https://github.com/bitwise-media-group/github-workflows/commit/dfa38fed4f5b52207e981280132fd32dce8df814))
* **dependabot-merge:** watch the review-ack workflow in the example caller ([3d7dfde](https://github.com/bitwise-media-group/github-workflows/commit/3d7dfde0b42c000e7115b1afb1bbfce33d07ef74))
* **deps:** Bump astral-sh/setup-uv from 8.3.2 to 9.0.0 ([#83](https://github.com/bitwise-media-group/github-workflows/issues/83)) ([61bee57](https://github.com/bitwise-media-group/github-workflows/commit/61bee5791823b422fb7671c62971bd5f8bbec21d))
* **deps:** Bump docker/login-action from 4.4.0 to 4.5.0 ([#84](https://github.com/bitwise-media-group/github-workflows/issues/84)) ([caf1102](https://github.com/bitwise-media-group/github-workflows/commit/caf1102eed33831f1d70d2bc43ce48f3f6562581))
* **deps:** Bump docker/login-action from 4.5.0 to 4.5.1 ([#87](https://github.com/bitwise-media-group/github-workflows/issues/87)) ([aaa2f18](https://github.com/bitwise-media-group/github-workflows/commit/aaa2f18d559442622736c06a3e0e806abb867067))
* **deps:** Bump jdx/mise-action from 4.2.0 to 4.2.1 ([#80](https://github.com/bitwise-media-group/github-workflows/issues/80)) ([f4c2746](https://github.com/bitwise-media-group/github-workflows/commit/f4c2746bbecb4feab9e75dfee26d1df27fa6969c))
* **deps:** Bump jdx/mise-action from 4.2.1 to 4.2.3 ([#86](https://github.com/bitwise-media-group/github-workflows/issues/86)) ([bb1f244](https://github.com/bitwise-media-group/github-workflows/commit/bb1f244de57e9d48097453635fd92881e33ce757))
* **deps:** Bump the actions group across 1 directory with 3 updates ([#81](https://github.com/bitwise-media-group/github-workflows/issues/81)) ([6c0b8bf](https://github.com/bitwise-media-group/github-workflows/commit/6c0b8bf139721f373ea833b50e253261ddbadb1b))
* **deps:** Bump the github group across 1 directory with 2 updates ([#82](https://github.com/bitwise-media-group/github-workflows/issues/82)) ([0485e33](https://github.com/bitwise-media-group/github-workflows/commit/0485e33b0014112f8ba91777fbf8a82758babc27))
* **deps:** Bump the github group with 2 updates ([#79](https://github.com/bitwise-media-group/github-workflows/issues/79)) ([f86a925](https://github.com/bitwise-media-group/github-workflows/commit/f86a9258bf569cf7ff89ac41b7f97d1fac9ba1ab))
* **deps:** Bump zizmorcore/zizmor-action from 0.5.7 to 0.6.0 ([#76](https://github.com/bitwise-media-group/github-workflows/issues/76)) ([cac62bf](https://github.com/bitwise-media-group/github-workflows/commit/cac62bf38d183c96052ba47e256adc11e4be5d9b))
* **deps:** Bump zizmorcore/zizmor-action from 0.6.0 to 0.6.1 ([#85](https://github.com/bitwise-media-group/github-workflows/issues/85)) ([ff75a24](https://github.com/bitwise-media-group/github-workflows/commit/ff75a2465203e51e56b37b3daa0b930ddd283c37))

## [6.0.1](https://github.com/bitwise-media-group/github-workflows/compare/v6.0.0...v6.0.1) (2026-07-20)


### Bug Fixes

* **deps:** Bump actions/setup-node in the actions group ([#73](https://github.com/bitwise-media-group/github-workflows/issues/73)) ([311b61b](https://github.com/bitwise-media-group/github-workflows/commit/311b61b8011242012160870a01f91add8086bc73))
* **deps:** Bump astral-sh/setup-uv from 8.3.0 to 8.3.1 ([#69](https://github.com/bitwise-media-group/github-workflows/issues/69)) ([de911e0](https://github.com/bitwise-media-group/github-workflows/commit/de911e05c799ca779c60fad1a253c496a43fd64c))
* **deps:** Bump astral-sh/setup-uv from 8.3.1 to 8.3.2 ([#72](https://github.com/bitwise-media-group/github-workflows/issues/72)) ([f5daeb7](https://github.com/bitwise-media-group/github-workflows/commit/f5daeb7d1fc6b8a287f34e85cb66ff5df804e540))
* **deps:** Bump the github group with 2 updates ([#71](https://github.com/bitwise-media-group/github-workflows/issues/71)) ([2939905](https://github.com/bitwise-media-group/github-workflows/commit/2939905df7104193d901cffac6f5786695b04858))
* **release:** skip container attestation when no images are built ([d02eb1d](https://github.com/bitwise-media-group/github-workflows/commit/d02eb1de4912b6c69d076d36c13af4d545a51fea))

## [6.0.0](https://github.com/bitwise-media-group/github-workflows/compare/v5.0.0...v6.0.0) (2026-07-13)


### ⚠ BREAKING CHANGES

* **release:** the goreleaser job now requests packages: write, and a reusable workflow may not request more than its caller grants — every caller of release.yaml must add packages: write to its permissions block (see examples/release.yaml), even when it builds no images.

### Features

* **release:** attest docker image digests if they exist ([eb99eed](https://github.com/bitwise-media-group/github-workflows/commit/eb99eed59d6c6fd91e7c198f1edc03cb42569a40))
* **release:** build and attest container images via goreleaser dockers_v2 ([b462b79](https://github.com/bitwise-media-group/github-workflows/commit/b462b798ce1c48a8d56d115b060a9aa291f89ae0))


### Bug Fixes

* **deps:** Bump astral-sh/setup-uv from 8.2.0 to 8.3.0 ([#65](https://github.com/bitwise-media-group/github-workflows/issues/65)) ([550e39e](https://github.com/bitwise-media-group/github-workflows/commit/550e39e4ada0bd40b55497ca0e90e7d005ae935e))
* **release:** put the syft shim in RUNNER_TEMP, not the workspace ([df2163f](https://github.com/bitwise-media-group/github-workflows/commit/df2163f543c66411334c07ec5726ce8e451150c7))

## [5.0.0](https://github.com/bitwise-media-group/github-workflows/compare/v4.4.0...v5.0.0) (2026-07-10)


### ⚠ BREAKING CHANGES

* the Makefile contract is removed. The workflows never invoke `make <target>` and no longer recognise the legacy make/ submodule layout; every consuming repo must define its canonical tasks (lint, build, test, e2e) in a root mise.toml or mount the shared library at .mise/ before taking this major.

### Features

* run the canonical CI gates as mise tasks ([503c1a0](https://github.com/bitwise-media-group/github-workflows/commit/503c1a08e4d61aa4e87da8a97919c62709ef0ea5))


### Bug Fixes

* **deps:** Bump the github group with 2 updates ([#60](https://github.com/bitwise-media-group/github-workflows/issues/60)) ([f5d544b](https://github.com/bitwise-media-group/github-workflows/commit/f5d544bd54fce74403bc02d532c6e675f2256823))
* pin the mise binary hash, not the tarball hash ([9956b15](https://github.com/bitwise-media-group/github-workflows/commit/9956b15fc64831a28a1e17e7050ac1d6bf5a45a7))

## [4.4.0](https://github.com/bitwise-media-group/github-workflows/compare/v4.3.1...v4.4.0) (2026-07-05)


### Features

* **dependabot-dist:** reusable workflow to rebuild committed dist/ on Dependabot PRs ([8572995](https://github.com/bitwise-media-group/github-workflows/commit/857299502838f64c02aa6c86a6a5a840df8ee9cf))

## [4.3.1](https://github.com/bitwise-media-group/github-workflows/compare/v4.3.0...v4.3.1) (2026-07-04)


### Bug Fixes

* **add-to-project:** restore the reusable workflow clobbered by workflows-sync ([9e30241](https://github.com/bitwise-media-group/github-workflows/commit/9e302410110d773452cc5d77af764915fd8cade3))
* **dependabot-merge:** retry auto-merge after the approval-raised review-ack check settles ([8af393e](https://github.com/bitwise-media-group/github-workflows/commit/8af393e52c723fa8f3e07f07f171bc66e7cb0c03))
* **deps:** Bump bitwise-media-group/github-workflows/.github/workflows/add-to-project.yaml ([#50](https://github.com/bitwise-media-group/github-workflows/issues/50)) ([218bbdc](https://github.com/bitwise-media-group/github-workflows/commit/218bbdce2523c68f9f735a6a9e1aa0816d8d0b97))
* **deps:** Bump goreleaser/goreleaser-action ([#51](https://github.com/bitwise-media-group/github-workflows/issues/51)) ([06546be](https://github.com/bitwise-media-group/github-workflows/commit/06546be4003a3a7030e91970113a73dfc6dab1ec))
* **release:** install syft from the make library pin for SBOM generation ([6548ec2](https://github.com/bitwise-media-group/github-workflows/commit/6548ec284f7884c7030cf82db1f4804904b6fc8b))

## [4.3.0](https://github.com/bitwise-media-group/github-workflows/compare/v4.2.0...v4.3.0) (2026-07-04)


### Features

* support the shared Makefile library submodule in CI ([1deab39](https://github.com/bitwise-media-group/github-workflows/commit/1deab3954252cc146d54b0c60d8ff69acfb1c998))


### Bug Fixes

* **deps:** Bump zizmorcore/zizmor-action from 0.5.6 to 0.5.7 ([#33](https://github.com/bitwise-media-group/github-workflows/issues/33)) ([959ba90](https://github.com/bitwise-media-group/github-workflows/commit/959ba90ed33e32947ac818ffd9e3fb65515bd254))

## [4.2.0](https://github.com/bitwise-media-group/github-workflows/compare/v4.1.1...v4.2.0) (2026-07-03)


### Features

* **dependabot-merge:** squash-merge Dependabot PRs instead of fast-forwarding ([b7771a1](https://github.com/bitwise-media-group/github-workflows/commit/b7771a11d74ee9b1295e143650155f05c8b3c142))

## [4.1.1](https://github.com/bitwise-media-group/github-workflows/compare/v4.1.0...v4.1.1) (2026-07-03)


### Bug Fixes

* **dependabot:** update commit message for actions ecosystem ([73bf248](https://github.com/bitwise-media-group/github-workflows/commit/73bf2486a245aec38c20705180f27d77bb2584f7)), closes [#39](https://github.com/bitwise-media-group/github-workflows/issues/39)
* **deps:** Bump actions/attest in the actions group across 1 directory ([cc12b81](https://github.com/bitwise-media-group/github-workflows/commit/cc12b8144cc8e475edd718a29a3b3ad7823e2c0d))

## [4.1.0](https://github.com/bitwise-media-group/github-workflows/compare/v4.0.4...v4.1.0) (2026-07-01)


### Features

* add reusable add-to-project workflow ([bdbbccc](https://github.com/bitwise-media-group/github-workflows/commit/bdbbccc908d93828cb81c94ee53dfd822310b62a))

## [4.0.4](https://github.com/bitwise-media-group/github-workflows/compare/v4.0.3...v4.0.4) (2026-06-30)


### Bug Fixes

* **release:** pull Git LFS objects in the docs publish job ([3fe6080](https://github.com/bitwise-media-group/github-workflows/commit/3fe6080586e36ba0789ce25ca2463628d505923a))

## [4.0.3](https://github.com/bitwise-media-group/github-workflows/compare/v4.0.2...v4.0.3) (2026-06-29)


### Bug Fixes

* make Dependabot auto-merge match modern gh and indirect deps ([1e7e5d8](https://github.com/bitwise-media-group/github-workflows/commit/1e7e5d8fd1e7d99b90e51b72ced0362590ca9171))

## [4.0.2](https://github.com/bitwise-media-group/github-workflows/compare/v4.0.1...v4.0.2) (2026-06-29)


### Bug Fixes

* **merge:** grant statuses:read for the legacy commit-status rollup ([3bbf3b3](https://github.com/bitwise-media-group/github-workflows/commit/3bbf3b31dda983239599531dd850f224faa7706b))

## [4.0.1](https://github.com/bitwise-media-group/github-workflows/compare/v4.0.0...v4.0.1) (2026-06-29)


### Bug Fixes

* **merge:** grant checks:read so ff-merge can read the check-run rollup ([5a651ab](https://github.com/bitwise-media-group/github-workflows/commit/5a651ab63596ff9223d4a9be753096989f7912bc))

## [4.0.0](https://github.com/bitwise-media-group/github-workflows/compare/v3.2.1...v4.0.0) (2026-06-29)


### ⚠ BREAKING CHANGES

* callers must now grant `pages: write`. GitHub resolves a reusable workflow's permissions as the union of every job and ignores `if:`, so the docs job's pages:write is required even on repos without a zensical.toml or the run fails at startup. Add `pages: write` to the caller's permissions block (see examples/release.yaml). Consuming repos should also delete their inline docs job and set Settings -> Pages -> Source -> GitHub Actions.

### Features

* build and publish Zensical docs to Pages on release ([c619e32](https://github.com/bitwise-media-group/github-workflows/commit/c619e322bed4f2cdd65687dc9b29a8ae06b2f9a0))

## [3.2.1](https://github.com/bitwise-media-group/github-workflows/compare/v3.2.0...v3.2.1) (2026-06-29)


### Bug Fixes

* **ci:** verify committed dist/ after build; drop redundant npm ci ([aaa75ed](https://github.com/bitwise-media-group/github-workflows/commit/aaa75ed70a1a0d5f879012013ffba8579a869bbe))
* **release:** verify dist/ in CI, not after the release is cut ([f68fb68](https://github.com/bitwise-media-group/github-workflows/commit/f68fb688e2d5bb02a9bb4237a03d3412849bbb31))

## [3.2.0](https://github.com/bitwise-media-group/github-workflows/compare/v3.1.0...v3.2.0) (2026-06-28)


### Features

* **ci:** set up uv when a pyproject.toml exists ([53a25ac](https://github.com/bitwise-media-group/github-workflows/commit/53a25ac74013273c0114fe8672a8a2b3588ff0b4))
* **release:** expose release-please outputs to callers ([e0317e4](https://github.com/bitwise-media-group/github-workflows/commit/e0317e41fa26149ff5026811e9c630863adac495))


### Bug Fixes

* **release:** drop ${{ }} braces from a workflow_call output description ([e148d2c](https://github.com/bitwise-media-group/github-workflows/commit/e148d2c0905c23a156f6b361b07f763617576e53))

## [3.1.0](https://github.com/bitwise-media-group/github-workflows/compare/v3.0.0...v3.1.0) (2026-06-28)


### Features

* **ci:** add coverage input to make Codecov upload optional ([0c184d2](https://github.com/bitwise-media-group/github-workflows/commit/0c184d2f966f392c50cda768560ec911c3b3eaee))
* close linked issues on fast-forward merge ([554c035](https://github.com/bitwise-media-group/github-workflows/commit/554c035c40b10c23f444b5191ecd2e1771bfcf6b))

## [3.0.0](https://github.com/bitwise-media-group/github-workflows/compare/v2.0.0...v3.0.0) (2026-06-24)


### ⚠ BREAKING CHANGES

* consuming repos must update their callers. merge.yaml callers drop the pull_request(labeled) and pull_request_review triggers and add the new required merge-review-ack.yaml companion (kept in the workflow_run list) — without it, approvals no longer trigger auto-merge (only /merge or the scheduled sweep do). dependabot-merge.yaml callers drop the pull_request_target trigger. Hand-adding the auto-merge label no longer attempts a merge immediately; it arms and the merge happens on the next workflow_run or scheduled sweep.

### Features

* **release:** author the release as a GitHub App via optional app-client-id ([19e0245](https://github.com/bitwise-media-group/github-workflows/commit/19e02457091622148360c68e74b40524db2ae248))
* route auto-merge through events that add no PR checks ([76308d7](https://github.com/bitwise-media-group/github-workflows/commit/76308d717e5a33a8a9d24d0a49f35efd819d3665))

## [2.0.0](https://github.com/bitwise-media-group/github-workflows/compare/v1.1.0...v2.0.0) (2026-06-21)


### ⚠ BREAKING CHANGES

* the reusable workflow moved from .github/workflows/codeql.yaml to .github/workflows/security.yaml. Consumers must update their caller's uses: from bitwise-media-group/github-workflows/.github/workflows/codeql.yaml@<ref> to .../security.yaml@<ref>.
* auto-merge.yaml is removed; its behaviour now lives in merge.yaml (wire the four auto-merge triggers on the caller). merge.yaml no longer accepts a pr-number input (it resolves the PR from the event), and the auto-merge arming comment input is now 'arm-command' (was 'command'). Consumers pinned @v1 are unaffected until they move to @v2.
* the per-language workflow files are removed. Consumers must repoint uses: to ci.yaml/codeql.yaml/release.yaml@v2, provide the canonical Makefile targets (stubbing N/A ones as no-ops), and set vanity-tags: true to keep the floating major tag.

### Features

* add a languages override and opt-in zizmor scan to the CodeQL workflow ([ba40cbc](https://github.com/bitwise-media-group/github-workflows/commit/ba40cbcbf53291edb37d491ba0c4bcda2fcb25c9))
* fold auto-merge into the merge workflow ([6497957](https://github.com/bitwise-media-group/github-workflows/commit/6497957be31da28483d73d1f8448aa321571bb93))
* generalize ci/codeql/release into language-agnostic workflows ([bf13819](https://github.com/bitwise-media-group/github-workflows/commit/bf138192fe829d1fb26597cd37aa57fa1d994a7c))
* rename reusable codeql workflow to security, standardise names ([75ae004](https://github.com/bitwise-media-group/github-workflows/commit/75ae00493a0b68dd5e7e65eb9ef992f6e457f1ca))


### Bug Fixes

* harden reusable workflow security posture ([7f4724a](https://github.com/bitwise-media-group/github-workflows/commit/7f4724a7252551d0d540806bc806fe65c3335cfa))
* **merge:** do not cancel pending ff-merge events ([048f8c2](https://github.com/bitwise-media-group/github-workflows/commit/048f8c2b8682c7d24ec4c14dd1fa920524aee3a6))
* **merge:** request workflows scope so ff-merge can push workflow-file changes ([7ac5ca8](https://github.com/bitwise-media-group/github-workflows/commit/7ac5ca81c1de918bc23d5da917c82a89c2f63d72))
* **release-go:** re-pin release-please-action to its current v5.0.0 commit ([dfa6330](https://github.com/bitwise-media-group/github-workflows/commit/dfa633002ef98b9c9d7be4b92762cd68aa385e12))

## [1.1.0](https://github.com/bitwise-media-group/github-workflows/compare/v1.0.0...v1.1.0) (2026-06-16)


### Features

* **dependabot:** add reusable auto-approve + fast-forward merge workflow ([34378a4](https://github.com/bitwise-media-group/github-workflows/commit/34378a4263ea6b707b4c69ec6b730e5757890c73))
* **merge:** add reusable auto-merge workflow ([a090028](https://github.com/bitwise-media-group/github-workflows/commit/a0900287538fa70dde1adf42fd164344cb161ba5))


### Bug Fixes

* **auto-merge:** gate merge-on-review to same-repo PRs (forks lack pull_request_review secrets) ([00e5e3f](https://github.com/bitwise-media-group/github-workflows/commit/00e5e3f1337aa6b03f66e1604fccfb481290e6fa))
* **auto-merge:** mint app token in arm job so callers keep permissions: {} ([94f22f4](https://github.com/bitwise-media-group/github-workflows/commit/94f22f4ae5c00a77bfbaa6b2247c46327fefdcda))

## 1.0.0 (2026-06-15)


### Features

* add reusable workflow library ([ad8c9e3](https://github.com/bitwise-media-group/github-workflows/commit/ad8c9e38e233a04ee3aee7c94aedde8dc64ceb85))


### Bug Fixes

* **merge:** correct typo for client-id ([cbdf68e](https://github.com/bitwise-media-group/github-workflows/commit/cbdf68e3660977d4419d42a01def3fc49e23c4db))
* **merge:** pin ff-merge to a commit SHA ([595a6a0](https://github.com/bitwise-media-group/github-workflows/commit/595a6a0db0905cf9d0873b8dfdb195a4b5166729))
* **release:** gate privileged release jobs on a trusted-event allowlist ([3c4e293](https://github.com/bitwise-media-group/github-workflows/commit/3c4e29392864512a160dc61064b88f71e47e55bf))
