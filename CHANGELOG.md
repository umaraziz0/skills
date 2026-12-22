# Changelog

## [4.0.0](https://github.com/umaraziz0/skills/compare/v3.1.0...v4.0.0) (2026-12-22)


### ⚠ BREAKING CHANGES

* **tight-review:** tight-review is removed; use code-review-full.

### Features

* **babysit-pr:** allow model invocation when user asks to babysit a PR ([38a79c0](https://github.com/umaraziz0/skills/commit/38a79c09ec1d4d3c590c25476b24667e14df16ff))
* **code-review-full:** add validated Bugs review axis ([3f0d83f](https://github.com/umaraziz0/skills/commit/3f0d83ff5a1338dd2ce78f78f2398b6f124688c0))
* **code-review-full:** run sub-agents at high reasoning effort ([eec0a58](https://github.com/umaraziz0/skills/commit/eec0a58a7fbf9b54dc44e597408e4784af721859))
* **code-review-full:** vendor upstream code-review skill unmodified ([75aeb1b](https://github.com/umaraziz0/skills/commit/75aeb1be2416d07a3a45b866b1000619ef646345))
* **implement-with-verify:** review with code-review-full ([e544543](https://github.com/umaraziz0/skills/commit/e54454311bbdb7452ee31a5d1e355d6bfd7f9db9))
* **tight-review:** remove skill in favour of code-review-full ([c2dd56a](https://github.com/umaraziz0/skills/commit/c2dd56a6bc4b9bf4af6533710234d6a2d69d84a1))


### Bug Fixes

* **cleanup-tests:** remove skill for caldoai `prune-tests` ([543dda9](https://github.com/umaraziz0/skills/commit/543dda9bddf3131540158019477a434e7486232c))
* **file-pr:** deprecate skill, use mattpocock `pr` instead ([66299f4](https://github.com/umaraziz0/skills/commit/66299f48c71bfee12fc0660b14e8e40537d5f6ec))
* **implement-with-verify:** commit once done, following upstream flow ([11c71e3](https://github.com/umaraziz0/skills/commit/11c71e3b255feb9155e380b3c423b111df6ae275))
* **implement-with-verify:** fetch ticket's spec alongside the ticket ([1e20d11](https://github.com/umaraziz0/skills/commit/1e20d11d87e554fc48cb0691172b446ef1d130d8))
* **implement-with-verify:** fix every review finding, not a chosen few ([cf52555](https://github.com/umaraziz0/skills/commit/cf52555efe9d6a3e799037980d4e4b9335af7fe3))
* **update-docs:** add `disable-model-invocation: true` ([e87aa93](https://github.com/umaraziz0/skills/commit/e87aa9319d3564eb87d2df833c33fe1e403defd3))
* **verify-implementation:** also explicitly check for authorization ([9796a91](https://github.com/umaraziz0/skills/commit/9796a91de185dbd3e729882d4f59eba586773c7e))
* **verify-implementation:** update to work with pstack generated `verify-` skill ([abc828d](https://github.com/umaraziz0/skills/commit/abc828da0f6269e34c93afe4eb623c1de70c3a5d))

## [3.1.0](https://github.com/umaraziz0/skills/compare/v3.0.0...v3.1.0) (2026-11-14)


### Features

* create `implement-with-verify` skill ([cb0ff1d](https://github.com/umaraziz0/skills/commit/cb0ff1d99a3bc8280b1a9d069c4956e18dfcb899))
* **verify-implementation:** add skill that exercises a change end to end ([3b18acd](https://github.com/umaraziz0/skills/commit/3b18acd9829109650fae736c206a7474e90ea8ed))


### Bug Fixes

* **babysit-pr:** prompt user on major fixes ([fc85240](https://github.com/umaraziz0/skills/commit/fc852404ffeddfa861d2a64f894395224b137ccc))
* **babysit-pr:** remove mention of `file-pr` ([9917f36](https://github.com/umaraziz0/skills/commit/9917f36ae02507f215a9303f0e6222e70c92444f))
* remove ssh skill ([7c69b23](https://github.com/umaraziz0/skills/commit/7c69b232dcc4a9ff86e89da82592428f8669da56))
* **ssh:** harden security ([a4ac04e](https://github.com/umaraziz0/skills/commit/a4ac04e22f76475698dafc66c5cd80551f7de260))
* **ssh:** prompt user for any `sudo` commands ([5ef4e16](https://github.com/umaraziz0/skills/commit/5ef4e16255fa4232e9deb8d126b9c98546cab74e))
* **verify-implementation:** require a viewed screenshot for UI checks ([327bb7e](https://github.com/umaraziz0/skills/commit/327bb7e9a40f4ea22a1d079403969e47c24533d1))

## [3.0.0](https://github.com/umaraziz0/skills/compare/v2.0.0...v3.0.0) (2026-09-22)


### ⚠ BREAKING CHANGES

* separate `pr-and-babysit` into `file-pr` and `babysit-pr`

### Features

* create `update-docs` skill ([94b4a80](https://github.com/umaraziz0/skills/commit/94b4a80544edbffa8feb8aa1e6c74da28e351b62))
* separate `pr-and-babysit` into `file-pr` and `babysit-pr` ([3b2df22](https://github.com/umaraziz0/skills/commit/3b2df22ecfd46249f3fb5b7f4cefda4c54a40fcc))


### Bug Fixes

* **pr-and-babysit:** use `technical-writing` skill on PR desc if available ([fd792b9](https://github.com/umaraziz0/skills/commit/fd792b91ce608e941921c519829e00990f6ad5f2))
* **update-docs:** call `technical-writing` when available ([59790e4](https://github.com/umaraziz0/skills/commit/59790e4661203b7d1a298898964f9d8506c54a18))
* **update-docs:** exclude `AGENTS.md` files in laravel projects - assume managed by boost ([70ba41c](https://github.com/umaraziz0/skills/commit/70ba41c4dc97d370ea865a1beef4777013e70088))
* **update-docs:** exclude `CONTRIBUTING.md` ([a7d1703](https://github.com/umaraziz0/skills/commit/a7d1703955010db457745739f3a7c392dbef0271))
* **update-docs:** exclude skill files ([26cfd1b](https://github.com/umaraziz0/skills/commit/26cfd1be018c43ee638201a3627941f7d80b9dff))
* **update-docs:** optimize skill ([a250ccd](https://github.com/umaraziz0/skills/commit/a250ccdb001d8e7d8c6cde4b7a9567041d1b102c))

## [2.0.0](https://github.com/umaraziz0/skills/compare/v1.1.2...v2.0.0) (2026-09-10)


### ⚠ BREAKING CHANGES

* remove `dependabot-merge`
* sunset `generate-pr-description`, agents can directly create PR & use template

### Features

* create `cleanup-tests` skill ([8645504](https://github.com/umaraziz0/skills/commit/864550441c52b9a6fe891ccbf5bd0451b9b92ed8))
* create `dependabot-merge` skill ([c24927c](https://github.com/umaraziz0/skills/commit/c24927c114b1a1ed089a57335b534680cdfc2c30))
* create `pr-and-babysit` skill ([3403530](https://github.com/umaraziz0/skills/commit/34035308436b0051439b907528694a74daef3175))
* sunset `generate-pr-description`, agents can directly create PR & use template ([2961dfd](https://github.com/umaraziz0/skills/commit/2961dfddb70f70390fd17d5787f5cb9b044097f6))


### Bug Fixes

* **cleanup-tests:** remove `/tdd` dependency ([cbedded](https://github.com/umaraziz0/skills/commit/cbedded323a40998a05ad1cfa81f24e1a1aed172))
* **clenaup-tests:** add `next-step` attribute to unresolved findings ([af6f59b](https://github.com/umaraziz0/skills/commit/af6f59bdbe4b9c43a6864d0565b11259b98f82f5))
* **dependabot-merge:** lax invocation ([44fac72](https://github.com/umaraziz0/skills/commit/44fac72de72cd77cb6decbd3542ea6f4a08ca51b))
* **dependabot-merge:** optimize with guidelines ([7100225](https://github.com/umaraziz0/skills/commit/7100225dba0c83afa38327dfa6e19b64fdd40ef2))
* **generate-pr-description:** optimize skill against guidelines ([504e53a](https://github.com/umaraziz0/skills/commit/504e53a67ef0d4d1a2a82f96c457bb1d2c0e39a5))
* remove `dependabot-merge` ([0b438e7](https://github.com/umaraziz0/skills/commit/0b438e7e37d6a6804cc2ffc3a350889b18f384eb))
* **review-pr-breaking:** optimize skill against guidelines ([929a9b4](https://github.com/umaraziz0/skills/commit/929a9b4bca8113de451c623982fdf0f6178944f2))
* **ssh:** fix not allowing other `SSH_` prefixed envs ([aed1de1](https://github.com/umaraziz0/skills/commit/aed1de119192d2a561ec96d4e63ea206a5df7054))
* **ssh:** optimize with guidelines ([42999c0](https://github.com/umaraziz0/skills/commit/42999c0673e7fc5166d664afa24e5f7687cf212e))
* **tight-review:** fix output formatting ([c9156ea](https://github.com/umaraziz0/skills/commit/c9156ea926dc4d7e0387f040401a44dc010c5be5))
* **tight-review:** optimize skill with guidelines ([cd9eee0](https://github.com/umaraziz0/skills/commit/cd9eee0fa4942d5cbc0749d5b1e1812ada542927))
* **tight-review:** update to implementation-only ([26b36bb](https://github.com/umaraziz0/skills/commit/26b36bbcdf16b7dfa0814acc58cd8e3370bbb068))

## [1.1.2](https://github.com/umaraziz0/skills/compare/v1.1.1...v1.1.2) (2026-08-02)


### Bug Fixes

* **tight-review:** modify to be more lax ([2517c9c](https://github.com/umaraziz0/skills/commit/2517c9c61f62e32086090d4d64b66f93a0d07937))

## [1.1.1](https://github.com/umaraziz0/skills/compare/v1.1.0...v1.1.1) (2026-07-30)


### Bug Fixes

* **ssh:** remove environment feature ([1d36f55](https://github.com/umaraziz0/skills/commit/1d36f551d28fa99056857cb630e19172d611a773))

## [1.1.0](https://github.com/umaraziz0/skills/compare/v1.0.0...v1.1.0) (2026-07-25)


### Features

* add `tight-review` skill ([107f487](https://github.com/umaraziz0/skills/commit/107f487da666691bbe41cc5e6e79c37db3b98778))
* **tight-review:** add modes ([cc69574](https://github.com/umaraziz0/skills/commit/cc69574c3afdae8d09e276e7388a7687ed657dcf))
* **tight-review:** add subtypes ([04096ad](https://github.com/umaraziz0/skills/commit/04096adb63193735eb635cce78cdcf0dde75e237))

## 1.0.0 (2026-07-18)


### ⚠ BREAKING CHANGES

* reset skills

### Features

* rewrite `generate-pr-description` ([61fb34e](https://github.com/umaraziz0/skills/commit/61fb34e2a029da74411bb2a1cd028b2ff20482df))
* setup repo for skills.sh install ([2cd7ee3](https://github.com/umaraziz0/skills/commit/2cd7ee317acea08b31742b198c73d23cc8a49496))
* setup skills ([9937c3e](https://github.com/umaraziz0/skills/commit/9937c3e027a69ee2799ba8125dfbc06933a3a1fb))
* **ssh:** add environment context support ([1c72a38](https://github.com/umaraziz0/skills/commit/1c72a3833bc6360ec727858dd84cb67205bc38bc))


### Bug Fixes

* fix template path on `generate-pr-description` ([51bb1bd](https://github.com/umaraziz0/skills/commit/51bb1bded2db18a70b0131052a4177c422483da6))
* make skills more project-agnostic ([5d3aa35](https://github.com/umaraziz0/skills/commit/5d3aa3504a90c20bb16ee39d8c11f23a95a28727))
* reset skills ([37f0de4](https://github.com/umaraziz0/skills/commit/37f0de49f495fdde82ccab8d79e023cb3e295417))
* rewrite `review-pr-breaking` ([a25bd91](https://github.com/umaraziz0/skills/commit/a25bd914e844894728916e8c99c3d20c47ee8eea))
* rewrite `ssh` ([4a7d87b](https://github.com/umaraziz0/skills/commit/4a7d87bcc2958063cb4e77c17783bcc01124c41c))
* **ssh:** fix environment context ([6249842](https://github.com/umaraziz0/skills/commit/6249842da522deb36fc86bcb09d9de8f8a95edda))
* **ssh:** fix flow ([b0eb701](https://github.com/umaraziz0/skills/commit/b0eb701671a42e5cd9d1f8c7fc3ee453ddb06231))
* **ssh:** fix ssh skill flow ([b213a09](https://github.com/umaraziz0/skills/commit/b213a09b128d6b7849133c48413478e05d3492b3))
* **ssh:** optimize skill file ([b832c8e](https://github.com/umaraziz0/skills/commit/b832c8ecd633b270fc91e5bf1a0597c0420604ae))
* **ssh:** update security ([a1636f0](https://github.com/umaraziz0/skills/commit/a1636f0eb2af71dbfc85716036bbc9936e25c562))
* trim `review-pr-breaking` ([376f0d0](https://github.com/umaraziz0/skills/commit/376f0d0ae8724c57b3db2066942d821027348dfd))
* update `review-pr-breaking` to consider queue workers ([0c37b73](https://github.com/umaraziz0/skills/commit/0c37b73658b4f1075c33a0728b49963e29b89b3e))

## Changelog
