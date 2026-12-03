# Changelog

## [0.8.0](https://github.com/flakeyard/workflow-check/compare/v0.7.1...v0.8.0) (2026-12-03)


### ⚠ BREAKING CHANGES

* remove forbid-tool-configs input per FY-0044 ([#180](https://github.com/flakeyard/workflow-check/issues/180))

### Features

* remove forbid-tool-configs input per FY-0044 ([#180](https://github.com/flakeyard/workflow-check/issues/180)) ([10bfc05](https://github.com/flakeyard/workflow-check/commit/10bfc058fb68f0abd0c94d99b8a4078010d58e4a))


### Bug Fixes

* **deps:** update flakeyard/action-flake-lock action to v0.4.2 ([#176](https://github.com/flakeyard/workflow-check/issues/176)) ([9e7dd47](https://github.com/flakeyard/workflow-check/commit/9e7dd4713f8a47dcc944613da230e1940e108519))

## [0.7.1](https://github.com/flakeyard/workflow-check/compare/v0.7.0...v0.7.1) (2026-12-02)


### Bug Fixes

* retry stale non-completed jobs in required verdict ([#165](https://github.com/flakeyard/workflow-check/issues/165)) ([5aeba84](https://github.com/flakeyard/workflow-check/commit/5aeba84d4546409108b9887825e3f169e1d4a76e))

## [0.7.0](https://github.com/flakeyard/workflow-check/compare/v0.6.2...v0.7.0) (2026-11-22)


### Features

* accept merge_group and check the title of the queued pull request ([#153](https://github.com/flakeyard/workflow-check/issues/153)) ([db48903](https://github.com/flakeyard/workflow-check/commit/db489031e5d0c8fd8c3ff3b6c32a599385dd7bcf))

## [0.6.2](https://github.com/flakeyard/workflow-check/compare/v0.6.1...v0.6.2) (2026-11-18)


### Bug Fixes

* **deps:** update flakeyard/action-flake-lock action to v0.4.1 ([#132](https://github.com/flakeyard/workflow-check/issues/132)) ([c50737d](https://github.com/flakeyard/workflow-check/commit/c50737dfd4b214476898f00db02a96545d265766))
* **deps:** update flakeyard/action-setup-nix action to v0.1.9 ([#133](https://github.com/flakeyard/workflow-check/issues/133)) ([03f5ef3](https://github.com/flakeyard/workflow-check/commit/03f5ef3de5bd5c6dae9d8f8a0eabda4b42659731))

## [0.6.1](https://github.com/flakeyard/workflow-check/compare/v0.6.0...v0.6.1) (2026-11-17)


### Bug Fixes

* take the shell library from lib-actions ([#127](https://github.com/flakeyard/workflow-check/issues/127)) ([e45fd51](https://github.com/flakeyard/workflow-check/commit/e45fd515cdc8d2a7c8efc5bbf9956db3f971164e))

## [0.6.0](https://github.com/flakeyard/workflow-check/compare/v0.5.1...v0.6.0) (2026-11-17)


### Features

* check the root flake.lock of a repository whose flake is in a subdirectory ([#120](https://github.com/flakeyard/workflow-check/issues/120)) ([89206b8](https://github.com/flakeyard/workflow-check/commit/89206b8fd76b7d88794df0cd3a70deb7869b23a2))
* forbid the configuration files of atom-markdown and atom-text ([#121](https://github.com/flakeyard/workflow-check/issues/121)) ([873bb78](https://github.com/flakeyard/workflow-check/commit/873bb783a4cfcb57e5debcd42561b91a8b0b2656))
* run apps of the flake on request ([#122](https://github.com/flakeyard/workflow-check/issues/122)) ([a3ff09e](https://github.com/flakeyard/workflow-check/commit/a3ff09e53c5fb5048aeb00bf57e8ae5def2b3496))

## [0.5.1](https://github.com/flakeyard/workflow-check/compare/v0.5.0...v0.5.1) (2026-11-17)


### Bug Fixes

* **deps:** update flakeyard/action-flake-lock action to v0.4.0 ([#119](https://github.com/flakeyard/workflow-check/issues/119)) ([b63c1f2](https://github.com/flakeyard/workflow-check/commit/b63c1f2e54546a1d83fea7a1cd3ccb2a24c7a821))

## [0.5.0](https://github.com/flakeyard/workflow-check/compare/v0.4.0...v0.5.0) (2026-11-15)


### Features

* forbid the configuration files of statix and shellcheck ([#108](https://github.com/flakeyard/workflow-check/issues/108)) ([e852f04](https://github.com/flakeyard/workflow-check/commit/e852f045d4b6e10e41be2c393d7f2664b0da729e))


### Bug Fixes

* **deps:** update flakeyard/action-flake-lock action to v0.3.1 ([#114](https://github.com/flakeyard/workflow-check/issues/114)) ([9d306a6](https://github.com/flakeyard/workflow-check/commit/9d306a675408a55c14880bc0225109d77c7badb2))
* **deps:** update flakeyard/action-setup-nix action to v0.1.8 ([#115](https://github.com/flakeyard/workflow-check/issues/115)) ([922a850](https://github.com/flakeyard/workflow-check/commit/922a8507b84c16fd56950cd0c178ef8f02c4448a))
* **deps:** update flakeyard/action-shell-lib action to v0.3.2 ([#111](https://github.com/flakeyard/workflow-check/issues/111)) ([c9564a1](https://github.com/flakeyard/workflow-check/commit/c9564a19afa6d89b80a4b2ef5714c9d4bea4eb9d))
* keep the exit codes of command substitutions and of functions under set -e ([#105](https://github.com/flakeyard/workflow-check/issues/105)) ([a8da3a3](https://github.com/flakeyard/workflow-check/commit/a8da3a38b7c178cb253f7e280eaf28f15a05719e))

## [0.4.0](https://github.com/flakeyard/workflow-check/compare/v0.3.5...v0.4.0) (2026-11-13)


### Features

* forbid configuration files of atom tools ([#89](https://github.com/flakeyard/workflow-check/issues/89)) ([3a722b4](https://github.com/flakeyard/workflow-check/commit/3a722b427cd3399532caac860b006118526ca1de))
* override inputs of the flake in the flake jobs ([#88](https://github.com/flakeyard/workflow-check/issues/88)) ([c44fa30](https://github.com/flakeyard/workflow-check/commit/c44fa301a5ed2ee303ef3b7fe2add5b990e71555))


### Bug Fixes

* **deps:** update flakeyard/action-flake-lock action to v0.3.0 ([#99](https://github.com/flakeyard/workflow-check/issues/99)) ([1e3083d](https://github.com/flakeyard/workflow-check/commit/1e3083deed1a61001379b739479ed687ce335b3b))
* **deps:** update flakeyard/action-setup-nix action to v0.1.7 ([#98](https://github.com/flakeyard/workflow-check/issues/98)) ([3967df3](https://github.com/flakeyard/workflow-check/commit/3967df3363fc5f800c733874bd194c0dd13feead))
* **deps:** update flakeyard/action-shell-lib action to v0.3.1 ([#86](https://github.com/flakeyard/workflow-check/issues/86)) ([df58fd8](https://github.com/flakeyard/workflow-check/commit/df58fd8e9599c01a9e5556a8e08dc974ea92ffdd))
* name every job of check.yaml after its id ([#87](https://github.com/flakeyard/workflow-check/issues/87)) ([73de178](https://github.com/flakeyard/workflow-check/commit/73de1785c182a8ebe95c1ced89ddf0ced66ce969))

## [0.3.5](https://github.com/flakeyard/workflow-check/compare/v0.3.4...v0.3.5) (2026-11-12)


### Bug Fixes

* **deps:** update flakeyard/action-flake-lock action to v0.2.3 ([#82](https://github.com/flakeyard/workflow-check/issues/82)) ([06b520e](https://github.com/flakeyard/workflow-check/commit/06b520e93f079e36d58e379fa20913cc6a4295f1))
* **deps:** update flakeyard/action-setup-nix action to v0.1.6 ([#83](https://github.com/flakeyard/workflow-check/issues/83)) ([fcc2d93](https://github.com/flakeyard/workflow-check/commit/fcc2d930adb94463cc1acfb985152ab683ca52d2))
* **deps:** update flakeyard/action-shell-lib action to v0.2.0 ([#75](https://github.com/flakeyard/workflow-check/issues/75)) ([6123b44](https://github.com/flakeyard/workflow-check/commit/6123b44045ee308633776c8aa00c2967ccf2d190))
* **deps:** update flakeyard/action-shell-lib action to v0.3.0 ([#77](https://github.com/flakeyard/workflow-check/issues/77)) ([ee0c5a3](https://github.com/flakeyard/workflow-check/commit/ee0c5a3b3dd661615e59e970eb6200fb8b30b9c8))
* run the checks of meta through run-step.sh of the shell library ([#79](https://github.com/flakeyard/workflow-check/issues/79)) ([7b2bfec](https://github.com/flakeyard/workflow-check/commit/7b2bfec17573c5fd7a4c416b2cd1dbad76f91478))
* run the flake, status and verdict actions through run-step.sh ([#80](https://github.com/flakeyard/workflow-check/issues/80)) ([18a9378](https://github.com/flakeyard/workflow-check/commit/18a937865bbd345baa976ed562d1b2c9074cbc79))
* update action-shell-lib to v0.3.0 and record ADR-0004 ([#78](https://github.com/flakeyard/workflow-check/issues/78)) ([f6e6fc4](https://github.com/flakeyard/workflow-check/commit/f6e6fc49147edf80402473b7ab9bdde38f849558))

## [0.3.4](https://github.com/flakeyard/workflow-check/compare/v0.3.3...v0.3.4) (2026-11-12)


### Bug Fixes

* **deps:** update flakeyard/action-flake-lock action to v0.2.2 ([#72](https://github.com/flakeyard/workflow-check/issues/72)) ([20e38b0](https://github.com/flakeyard/workflow-check/commit/20e38b079662f6bcccfa1fa0b06b4aba1a7921f2))
* **deps:** update flakeyard/action-setup-nix action to v0.1.5 ([#73](https://github.com/flakeyard/workflow-check/issues/73)) ([69dd535](https://github.com/flakeyard/workflow-check/commit/69dd535ece3976e0def12e1194bcbeba1e9d6e04))
* **deps:** update flakeyard/action-shell-lib action to v0.1.4 ([#70](https://github.com/flakeyard/workflow-check/issues/70)) ([4dc36bc](https://github.com/flakeyard/workflow-check/commit/4dc36bcd46ebd5ab5cb646d5f8f32671a41661e5))
* retry transient errors of paginated reads of the API ([#67](https://github.com/flakeyard/workflow-check/issues/67)) ([1ec5b49](https://github.com/flakeyard/workflow-check/commit/1ec5b49a9d90929c9ed540cf02b6f85366f25545))


### Performance Improvements

* list the directories of other Renovate configurations once ([#66](https://github.com/flakeyard/workflow-check/issues/66)) ([b0cae30](https://github.com/flakeyard/workflow-check/commit/b0cae301861cb8d469a9bc7c3321831c676c4cf1))

## [0.3.3](https://github.com/flakeyard/workflow-check/compare/v0.3.2...v0.3.3) (2026-11-11)


### Bug Fixes

* **deps:** update flakeyard/action-flake-lock action to v0.2.1 ([#63](https://github.com/flakeyard/workflow-check/issues/63)) ([41743a4](https://github.com/flakeyard/workflow-check/commit/41743a4ec637f645c06145921405f7061ba7d190))

## [0.3.2](https://github.com/flakeyard/workflow-check/compare/v0.3.1...v0.3.2) (2026-11-11)


### Bug Fixes

* **deps:** update flakeyard/action-setup-nix action to v0.1.4 ([#45](https://github.com/flakeyard/workflow-check/issues/45)) ([acb3a35](https://github.com/flakeyard/workflow-check/commit/acb3a350c8b6aa43799b203c195885665ea0398f))

## [0.3.1](https://github.com/flakeyard/workflow-check/compare/v0.3.0...v0.3.1) (2026-11-11)


### Bug Fixes

* **deps:** update flakeyard/action-shell-lib action to v0.1.3 ([#54](https://github.com/flakeyard/workflow-check/issues/54)) ([1b991f7](https://github.com/flakeyard/workflow-check/commit/1b991f7ee0c8f1a49d4b1ff3753f2e96c4a7c16b))

## [0.3.0](https://github.com/flakeyard/workflow-check/compare/v0.2.0...v0.3.0) (2026-11-10)


### Features

* check the end of life of nixpkgs with action-flake-lock ([#48](https://github.com/flakeyard/workflow-check/issues/48)) ([2d27d8c](https://github.com/flakeyard/workflow-check/commit/2d27d8c8f119187807da4278e302b8d7850c0b26))


### Bug Fixes

* call the shell library once in every job ([#49](https://github.com/flakeyard/workflow-check/issues/49)) ([b3df11b](https://github.com/flakeyard/workflow-check/commit/b3df11b69714fdab290d871cc7aedd9877ebc23e))
* **deps:** update flakeyard/action-flake-lock action to v0.2.0 ([#46](https://github.com/flakeyard/workflow-check/issues/46)) ([c6ef272](https://github.com/flakeyard/workflow-check/commit/c6ef272554d1c28a50ed5030ad5514069ee1f5f1))
* source report, API, contents and forms from the shell library ([#50](https://github.com/flakeyard/workflow-check/issues/50)) ([7c7ac98](https://github.com/flakeyard/workflow-check/commit/7c7ac98721eaca4dc26ef3f960f92903f17bb37e))

## [0.2.0](https://github.com/flakeyard/workflow-check/compare/v0.1.2...v0.2.0) (2026-11-10)


### Features

* check flake.lock with action-flake-lock ([#35](https://github.com/flakeyard/workflow-check/issues/35)) ([05f794b](https://github.com/flakeyard/workflow-check/commit/05f794b47932af054a9183d0dfafe0e9d3e39c9a))


### Bug Fixes

* **deps:** update flakeyard/action-setup-nix action to v0.1.2 ([#34](https://github.com/flakeyard/workflow-check/issues/34)) ([b42f2e1](https://github.com/flakeyard/workflow-check/commit/b42f2e10d8dfabf35feadd42df02b2e45830ff3a))

## [0.1.2](https://github.com/flakeyard/workflow-check/compare/v0.1.1...v0.1.2) (2026-11-04)


### Bug Fixes

* encode file names in paths of the contents API ([#21](https://github.com/flakeyard/workflow-check/issues/21)) ([ce4eb48](https://github.com/flakeyard/workflow-check/commit/ce4eb48906e2bb5bb30d806592a5e9ac5f4086a6))
* fail on a skipped job that is missing from needs ([#17](https://github.com/flakeyard/workflow-check/issues/17)) ([20b96d1](https://github.com/flakeyard/workflow-check/commit/20b96d1968fe8bb0b5f990e9256c7f842b49ae19))
* keep flake.lock as committed in the flake checks ([#16](https://github.com/flakeyard/workflow-check/issues/16)) ([88944db](https://github.com/flakeyard/workflow-check/commit/88944db97fb231efe66b9053b9df67a99448c539))
* match names in ASCII whatever the locale ([#20](https://github.com/flakeyard/workflow-check/issues/20)) ([f4255ca](https://github.com/flakeyard/workflow-check/commit/f4255ca2b08364a709f05b82cf2b43acb597ffa8))
* reject repository names of dots only ([#19](https://github.com/flakeyard/workflow-check/issues/19)) ([9870a57](https://github.com/flakeyard/workflow-check/commit/9870a57cf25b525c2e1ec87753c87756d0a8a030))
* retry GitHub API requests that fail transiently ([#25](https://github.com/flakeyard/workflow-check/issues/25)) ([0a8f83a](https://github.com/flakeyard/workflow-check/commit/0a8f83ac401e20181e944f898ee6a21e957253e1))
* tell the jobs of the check workflow by their ids ([#18](https://github.com/flakeyard/workflow-check/issues/18)) ([b2017f4](https://github.com/flakeyard/workflow-check/commit/b2017f4e21f42b81d413f22064616fe7f5ffb86b))

## [0.1.1](https://github.com/flakeyard/workflow-check/compare/v0.1.0...v0.1.1) (2026-11-03)


### Bug Fixes

* name flake jobs after the matrix ([#13](https://github.com/flakeyard/workflow-check/issues/13)) ([9febad0](https://github.com/flakeyard/workflow-check/commit/9febad013845b9b254479bef4568e1932f13feec))

## 0.1.0 (2026-11-03)


### Features

* check workflow with the status protocol ([#4](https://github.com/flakeyard/workflow-check/issues/4)) ([b009c72](https://github.com/flakeyard/workflow-check/commit/b009c7273acfa08a9522186f75674b264000fbb7))
* context and commit-status actions ([#2](https://github.com/flakeyard/workflow-check/issues/2)) ([6c78d85](https://github.com/flakeyard/workflow-check/commit/6c78d8521db0def28ad763c8b5fddcbc192525c5))
* flake checks on every declared system ([#8](https://github.com/flakeyard/workflow-check/issues/8)) ([ea349af](https://github.com/flakeyard/workflow-check/commit/ea349afd64a8475d21b9d937d78b616577817a32))
* immutable release check of preset and template tags ([#7](https://github.com/flakeyard/workflow-check/issues/7)) ([25c8112](https://github.com/flakeyard/workflow-check/commit/25c8112de2aa3468df5393533a8ab5fbbd561bfc))
* pull request title check ([#5](https://github.com/flakeyard/workflow-check/issues/5)) ([8d1997e](https://github.com/flakeyard/workflow-check/commit/8d1997ecfcb3ee9307cd614daf79834b90af4737))
* renovate.json check through the contents API ([#6](https://github.com/flakeyard/workflow-check/issues/6)) ([c58515f](https://github.com/flakeyard/workflow-check/commit/c58515f92a4b7f1c266047c17bbcdbec63849d8e))
* required verdict with the jobs cross-check ([#3](https://github.com/flakeyard/workflow-check/issues/3)) ([908f314](https://github.com/flakeyard/workflow-check/commit/908f31450f70adf40855dcd8ac65c88cc26bc85b))
