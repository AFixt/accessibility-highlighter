# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

### [1.0.8](https://github.com/AFixt/accessibility-highlighter/compare/v1.0.7...v1.0.8) (2026-12-25)

### Bug Fixes

- quote every text field in the csv report
- show the real version number in the reports
- write logs entries in the shape every reader expects ([#132](https://github.com/AFixt/accessibility-highlighter/issues/132)) ([a5d5a40](https://github.com/AFixt/accessibility-highlighter/commit/a5d5a40c37ba384ecc68a0ea3f0e10c0b4a1e648))
- **ci:** fail the pin check when nothing resolved ([#106](https://github.com/AFixt/accessibility-highlighter/issues/106)) ([9e33cb6](https://github.com/AFixt/accessibility-highlighter/commit/9e33cb64e23fd2a6b0b7b4ae9e4584f76470c50e))
- **ci:** gate licences over the full tree, not just an empty production one ([8ea15b3](https://github.com/AFixt/accessibility-highlighter/commit/8ea15b3713dfb72b0fc411b74aa1c11762581a71))
- **ci:** make the five non-gating checks able to fail ([0870018](https://github.com/AFixt/accessibility-highlighter/commit/0870018f7f6273e29573b83a8359ce7208fa4fc3))
- **cpd:** apply the jscpd 5.x maxlines boundary in the exclusions reporter ([#155](https://github.com/AFixt/accessibility-highlighter/issues/155)) ([6a2d9ff](https://github.com/AFixt/accessibility-highlighter/commit/6a2d9ffe1a12e39f2ab796aa68eec9474258c090))
- **deps:** clear dev dependency advisories and repair the lockfile for npm 10 ([#161](https://github.com/AFixt/accessibility-highlighter/issues/161)) ([ad9d1a5](https://github.com/AFixt/accessibility-highlighter/commit/ad9d1a547c5c1f7697fd0e98baf34cfd5bd5a954))
- **deps:** clear the dev-dependency audit findings ([#151](https://github.com/AFixt/accessibility-highlighter/issues/151)) ([91ad4e3](https://github.com/AFixt/accessibility-highlighter/commit/91ad4e3892b68432315e71bd8c18d400657b73c3))
- **deps:** refresh the stale js-yaml and smol-toml pins ([#120](https://github.com/AFixt/accessibility-highlighter/issues/120)) ([5a836df](https://github.com/AFixt/accessibility-highlighter/commit/5a836df082708598fb06ad655a8170f85eeba12b))
- **release:** run the correct conventionalcommits preset for changelog references ([#153](https://github.com/AFixt/accessibility-highlighter/issues/153)) ([09be0a5](https://github.com/AFixt/accessibility-highlighter/commit/09be0a5925c2b2bc873198a280d4191aa32d2cc2))
- **release:** stop interpolating the dispatch input into the shell ([5839213](https://github.com/AFixt/accessibility-highlighter/commit/5839213cbe6db6cd81e288c8019f42d3ec78931d))
- **scripts:** fail the pin check when one lookup fails, not only when all do ([#109](https://github.com/AFixt/accessibility-highlighter/issues/109)) ([99c5821](https://github.com/AFixt/accessibility-highlighter/commit/99c5821767ce67ba3ee0ca97367904839aae4fa2))
- **scripts:** stop forwarding the github token across a redirect origin ([4422c37](https://github.com/AFixt/accessibility-highlighter/commit/4422c37b067f30c9aa5a60b3c6c3e1292650f0e0))
- **scripts:** stop the pin check loading tls when it does not need it ([5f86c7b](https://github.com/AFixt/accessibility-highlighter/commit/5f86c7b99974e1396f6bcef7053767908b313ead))
- **security:** escape everything the html report interpolates ([#131](https://github.com/AFixt/accessibility-highlighter/issues/131)) ([7adde34](https://github.com/AFixt/accessibility-highlighter/commit/7adde34c62eff9c479839cf0440491fbde0ed052))
- **security:** escape the last two interpolations so the rule has no exceptions ([2dfd6cc](https://github.com/AFixt/accessibility-highlighter/commit/2dfd6cc52e8d7bed1bc00deae379da0af8ef7f29))
- **security:** pass the refs and the remote through the pre-push secret gate ([6277cb1](https://github.com/AFixt/accessibility-highlighter/commit/6277cb1f7e474b7a322650762959ee5ecc523792))
- **security:** run a digest-pinned dependency-check and never pass on exit 14 ([#149](https://github.com/AFixt/accessibility-highlighter/issues/149)) ([82581cd](https://github.com/AFixt/accessibility-highlighter/commit/82581cd836cb0a8f6854a52aa6246be79cf3b2ec))
- **tests:** stop the scan racing a wall clock ([#142](https://github.com/AFixt/accessibility-highlighter/issues/142)) ([8a330c7](https://github.com/AFixt/accessibility-highlighter/commit/8a330c78c5f1c9bcea740aea4351630f31ff5fe0))

### Code Refactoring

- delete src/modules, a test-only layer with no production consumer ([#121](https://github.com/AFixt/accessibility-highlighter/issues/121)) ([4971d08](https://github.com/AFixt/accessibility-highlighter/commit/4971d0854b941825898811974e34d8fb00577215))

### Documentation

- sync the readme coverage table with the raised content script floor ([02e44ce](https://github.com/AFixt/accessibility-highlighter/commit/02e44ceede4509aff53c44203dfab412387bfd7c))
- **adr:** point 0002 and 0004 forward to the decision that supersedes them ([f082abf](https://github.com/AFixt/accessibility-highlighter/commit/f082abf7a243512b6ed18954cc2c6f42cf0bb823))
- **adr:** record why each dependency override exists and when to drop it ([136d694](https://github.com/AFixt/accessibility-highlighter/commit/136d694d696d12049da775274a179acb4ef993d8))
- **release:** repoint the tag-filter comment, and name the rejected version ([0efb3c1](https://github.com/AFixt/accessibility-highlighter/commit/0efb3c166fbaef637262e2144b311167f0e0d7ee))
- **scripts:** name a command that exists for running the pin check ([93ac6e5](https://github.com/AFixt/accessibility-highlighter/commit/93ac6e507b6ad62ef4c3ffedcebb87c3ab81c9f3))

### [1.0.7](https://github.com/AFixt/accessibility-highlighter/compare/v1.0.6...v1.0.7) (2026-08-20)

### Bug Fixes

- **ci:** make the owasp job real — off the 1.1.0 tag, gated, and on prs ([e60f0b4](https://github.com/AFixt/accessibility-highlighter/commit/e60f0b4bbf60c77c61dfaa175587d595873f1fdc))
- **ci:** pin action refs in disabled workflow files too ([e6b9864](https://github.com/AFixt/accessibility-highlighter/commit/e6b986412105b93e6863d5a0474b3531e1c75ff0)), closes [AFixt/batch-scanner#44](https://github.com/AFixt/accessibility-highlighter/issues/44)
- **ci:** pin workflow actions to commit SHAs ([6fc86c5](https://github.com/AFixt/accessibility-highlighter/commit/6fc86c58519cdb7a875c387d6eec750639d5bd47)), closes [AFixt/batch-scanner#44](https://github.com/AFixt/accessibility-highlighter/issues/44)
- **ci:** remove all scheduled (cron) triggers from workflows ([b5645f1](https://github.com/AFixt/accessibility-highlighter/commit/b5645f1a6bf4909f397e7d78193b396c88059d97)), closes [#92](https://github.com/AFixt/accessibility-highlighter/issues/92)
- **ci:** trigger the release workflow on semver tags only ([afcb408](https://github.com/AFixt/accessibility-highlighter/commit/afcb408e938b4eeb18c0f4e3d4ddc7c5e3254211))

### Documentation

- **ci:** correct the Dependabot alerts claim in the CI policy ([1f18dd3](https://github.com/AFixt/accessibility-highlighter/commit/1f18dd332795df533a804daffdd57a4149126b9d))
- **claude:** document the release flow and the main back-merge ([923b283](https://github.com/AFixt/accessibility-highlighter/commit/923b28300022010acb41f997711f01783bb10f20))

### [1.0.6](https://github.com/AFixt/accessibility-highlighter/compare/v1.0.5...v1.0.6) (2026-08-01)

### Bug Fixes

- **build:** stamp the extension version from package.json ([b4a895f](https://github.com/AFixt/accessibility-highlighter/commit/b4a895fa4372154f21839ac69d6843035024cd3d))
- **ci:** make the gitleaks and actionlint installs platform-aware ([6ab1550](https://github.com/AFixt/accessibility-highlighter/commit/6ab155099ce7331177023515373a8dbd4336fe3c))
- **ci:** probe the tool by running it before reusing it ([9b7b7ca](https://github.com/AFixt/accessibility-highlighter/commit/9b7b7ca99eeb793c31884d2400a0c9604f77951f))
- **deps:** resolve fixable npm audit advisories, document the rest ([79ee090](https://github.com/AFixt/accessibility-highlighter/commit/79ee09023cbea8a9241a5dd43052593a3a0dd4c0)), closes [#82](https://github.com/AFixt/accessibility-highlighter/issues/82) [#82](https://github.com/AFixt/accessibility-highlighter/issues/82)
- **docs:** repoint the repository and edge store links at real urls ([9bcd699](https://github.com/AFixt/accessibility-highlighter/commit/9bcd69941da89ab5150940c516b2684f679e3ba6))
- **lint:** skip gitignored files in lint:md ([39a5945](https://github.com/AFixt/accessibility-highlighter/commit/39a5945a2e807888a3bde88f3fdd928f62f57624)), closes [#83](https://github.com/AFixt/accessibility-highlighter/issues/83) [#83](https://github.com/AFixt/accessibility-highlighter/issues/83)
- **release:** point the changelog url templates at the real repository ([db84629](https://github.com/AFixt/accessibility-highlighter/commit/db84629e255a536fe152b58399a8c7736be6ed82))
- **scripts:** make a lychee failure actually fail the link check ([fbead5d](https://github.com/AFixt/accessibility-highlighter/commit/fbead5d1e38cce914bbea785facedbdf7b19db49))

### Documentation

- **adr:** record the advisory-range correction that cleared the audit ([bede806](https://github.com/AFixt/accessibility-highlighter/commit/bede806bb0993b256130516ad6ee22b056cfa17f)), closes [#83](https://github.com/AFixt/accessibility-highlighter/issues/83) [#82](https://github.com/AFixt/accessibility-highlighter/issues/82) [#84](https://github.com/AFixt/accessibility-highlighter/issues/84)
- **adr:** the residual audit findings are false positives ([58f6b2c](https://github.com/AFixt/accessibility-highlighter/commit/58f6b2ccc4a1f73ecac92b070da39f6c8d336e5e)), closes [#82](https://github.com/AFixt/accessibility-highlighter/issues/82)
