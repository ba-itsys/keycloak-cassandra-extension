# Changelog

## [6.3.1](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.3.0...v6.3.1) (2026-12-25)


### Dependencies

* **deps:** Bump org.apache.maven.plugins:maven-source-plugin ([8a2c8d5](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/8a2c8d50122a7b8206d0bd75901302ce4a51b912))

## [6.3.0](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.2.4...v6.3.0) (2026-12-21)


### Features

* Upgrade to Keycloak 26.8.4 ([5d1d0cc](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/5d1d0cc747690770d3383657013597d96f4933c4))


### Dependencies

* **deps-dev:** Bump org.apache.maven.plugins:maven-surefire-plugin ([b76dcc6](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/b76dcc69606ed44471f8f400c587ee2314f586d6))

## [6.2.4](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.2.3...v6.2.4) (2026-12-01)


### Bug Fixes

* allow re-adding an idp link with the same broker user id ([c147bc3](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/c147bc33f54b80a2203f95740ef90aeb6ef69494))

## [6.2.3](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.2.2...v6.2.3) (2026-12-01)


### Bug Fixes

* fail if idp link already exists per user and idp ([9d2bf96](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/9d2bf96bc22c92365caa914b32644295380a763f))


### Dependencies

* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([f22424c](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/f22424c29d8ceb5cca8230273670bfe7bb35a44f))

## [6.2.2](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.2.1...v6.2.2) (2026-11-11)


### Bug Fixes

* set transient users in user session ([2eb3771](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/2eb3771a1da70cdd82e659e8b0018fee79aafe41))


### Dependencies

* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([5cf77bd](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/5cf77bd3cdb4e54c29c4bfec3b77cfc56625ceef))

## [6.2.1](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.2.0...v6.2.1) (2026-11-03)


### Dependencies

* **deps-dev:** bump asm.version from 9.10.1 to 9.11.1 ([0dbd4c4](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/0dbd4c4f24fe5af458f741070ace2fa4b1df0a8f))
* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([facdd51](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/facdd518d4c6ce59009379e5525b5b97e305049d))
* **deps-dev:** bump org.apache.maven.plugins:maven-surefire-plugin ([cef5a30](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/cef5a30ce0d5e8f328556f109a45c7daac0e19a3))
* **deps:** bump cassandra-java-driver.version from 4.19.3 to 4.19.4 ([32103b6](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/32103b6903a74980b96b7bf5144a40ed6a88568d))
* **deps:** bump org.jacoco:jacoco-maven-plugin from 0.8.15 to 0.8.16 ([7a903bc](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/7a903bc2b24fa41b0212a7a781fbe3782f6900e8))

## [6.2.0](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.1.3...v6.2.0) (2026-10-19)


### Features

* update to Keycloak 26.8.1 ([5459791](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/54597912dfd87622a29296d4b14ada80619c9bb4))


### Bug Fixes

* build the jar with a fixed name and update docker-compose ([#232](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/232)) ([12ec51e](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/12ec51e64ba5754731d13b0f94c1a812bea42f93))
* disable jpa realm provider when cassandra serves realms ([#334](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/334)) ([e2f3b80](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/e2f3b80db20c23be18f26fef61d3a8ef704b69b9))
* realm users tab functionality ([7bd9733](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/7bd97337ef7b883f631fdb90df39448eb88a79f2)), closes [#338](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/338) [#339](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/339)
* treat components without parent as realm components ([91091c6](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/91091c6542d6c581d2b2aea1108538aea6706d3f))


### Dependencies

* **deps:** bump org.slf4j:slf4j-nop from 2.0.19 to 2.0.20 ([4dad72a](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/4dad72a81efc9846e0b09a91cc812a3741183db2))

## [6.1.3](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.1.2...v6.1.3) (2026-09-25)


### Dependencies

* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([a4d8593](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/a4d859373b4dae749cb73f9213877ec0a873ecf9))
* **deps:** bump keycloak.version from 26.7.3 to 26.7.4 ([94901ad](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/94901adcd2338e61f89b9915f390d7869b1c1dcb))
* **deps:** bump org.projectlombok:lombok from 1.18.46 to 1.18.48 ([c581ef0](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/c581ef0cbf7306ba26a5764e3b403271c869e3e0))
* **deps:** bump org.slf4j:slf4j-nop from 2.0.18 to 2.0.19 ([88b96fc](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/88b96fcbc9cbad989fab89c6e37a4a69c2caf00c))


### Documentation

* add contributing guidelines to README ([12a1def](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/12a1def442f05fdb1d8768199e3d2f29fcb80b8e))

## [6.1.2](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.1.1...v6.1.2) (2026-09-04)


### Dependencies

* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([0bc0cb2](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/0bc0cb245de68753857c6ece896d8fe209c39794))
* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([e68f02c](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/e68f02c8b9920ae318202e0f4948b5376ba283fc))
* **deps-dev:** bump org.apache.maven.plugins:maven-compiler-plugin ([ec51a45](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/ec51a45d1263e013b6b17a99a230590f887066a3))
* **deps:** bump keycloak.version from 26.7.0 to 26.7.1 ([54641b4](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/54641b4d3194d8b1db9f66b11ea2d56a3aed0091))
* **deps:** bump keycloak.version from 26.7.1 to 26.7.3 ([1f79373](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/1f79373134cab20626ea0cf6021c8d635732a4d6))

## [6.1.1](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.1.0...v6.1.1) (2026-08-13)


### Bug Fixes

* add reference.conf to shaded jar ([#331](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/331)) ([5dcc904](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/5dcc9042aeafcf93fcbf258ba79970a153cb944d))


### Dependencies

* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([62af8c4](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/62af8c48a2fdcc1a0866afd95624d16b9e2d0147))

## [6.1.0](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.0.1...v6.1.0) (2026-07-30)


### Features

* conditionally activate areas by realm attribute ([14204b4](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/14204b4d864696d7d1c5942deed2bbb25fedca85))


### Dependencies

* **deps-dev:** bump org.apache.maven.plugins:maven-jar-plugin ([18e54cd](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/18e54cd45e7c936881319e777020d7514556916d))

## [6.0.1](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v6.0.0...v6.0.1) (2026-07-15)


### Bug Fixes

* readme + tests ([#321](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/321)) ([1da9e9c](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/1da9e9cae3eb7b42caa7b1f9b50a522169b03017))

## [6.0.0](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.7.3...v6.0.0) (2026-07-14)


### ⚠ BREAKING CHANGES

* require Keycloak 26.7.0 with stateless and self-configure the datastore

### Features

* require Keycloak 26.7.0 with stateless and self-configure the datastore ([1c3acb6](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/1c3acb63734253b778e51666f7bbadcf8443f3c7))


### Dependencies

* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([1ed4e41](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/1ed4e412be04266eb79b5cd363f2941a122b9c65))

## [5.7.3](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.7.2...v5.7.3) (2026-07-02)


### Dependencies

* **deps:** bump keycloak.version from 26.6.3 to 26.6.4 ([93fd163](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/93fd163d8e839162758276351e0d8c132e43455e))
* **deps:** bump org.sonatype.central:central-publishing-maven-plugin ([c37864d](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/c37864db21cd827887be8f44e9ceac3e0d72474c))

## [5.7.2](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.7.1...v5.7.2) (2026-06-25)


### Bug Fixes

* downgrade to java 21, which is used by keycloak itself as well ([78ede25](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/78ede2580310ef0fb04b9af09fad02594792424d))
* update to KC 26.6.3 and update tests accordingly ([a8b2f37](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/a8b2f371df6ac8ed304c3b712ac0c9941f2adf60))


### Dependencies

* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([766008d](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/766008d1fd0bbd44c144dbf1b076394cbd368bb4))
* **deps:** bump cassandra-java-driver.version from 4.19.2 to 4.19.3 ([2e62673](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/2e6267342ce7e363714e46d81d24334410726962))
* **deps:** bump org.jacoco:jacoco-maven-plugin from 0.8.14 to 0.8.15 ([06a0c16](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/06a0c164a8e815ed2e7a63d117581550b5c4070d))

## [5.7.1](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.7.0...v5.7.1) (2026-06-15)


### Bug Fixes

* resource version must adhere to keycloak format ([f9330fc](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/f9330fc7b8236ce75e5974d7858ffc89e88a170b))


### Dependencies

* **deps-dev:** bump asm.version from 9.10 to 9.10.1 ([1bae9de](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/1bae9de786f212cb5dfb7fc9c40b382ac2eea5b4))
* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([e587ef1](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/e587ef142a61f5a3dccb581ba40be50a443f1f96))
* **deps-dev:** bump org.apache.maven.plugins:maven-surefire-plugin ([65bb33d](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/65bb33d85fe573419508e5323f3bf8aac2c3847c))

## [5.7.0](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.6.2...v5.7.0) (2026-05-27)


### Features

* migrate to new keycloak testframework ([#289](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/289)) ([2702e87](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/2702e870936033deae665f87c6bd11ec4b7eabea))

## [5.6.2](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.6.1...v5.6.2) (2026-05-26)


### Dependencies

* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([ae1e9bc](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/ae1e9bcd47cd6fa547ce28d19a6a3bae3b072a36))
* **deps:** bump keycloak.version from 26.6.1 to 26.6.2 ([487f62a](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/487f62a65ed46f7427a27e58d9fb4dfa58c37679))

## [5.6.1](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.6.0...v5.6.1) (2026-05-19)


### Dependencies

* **deps-dev:** bump asm.version from 9.9.1 to 9.10 ([57fa74e](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/57fa74ec686ad5736d448ab21c7519f48c0d48dd))
* **deps-dev:** bump com.diffplug.spotless:spotless-maven-plugin ([f22191f](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/f22191f17d03aada5ea25b74237652a4d18da3f0))
* **deps:** bump org.slf4j:slf4j-nop from 2.0.17 to 2.0.18 ([8c0c1de](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/8c0c1decffdddeb1351171fcdcbac533406850b8))

## [5.6.0](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.5.5...v5.6.0) (2026-05-08)


### Features

* **deps:** bump keycloak.version from 26.5.7 to 26.6.1 ([b0090bc](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/b0090bc42e900305506bc374fe76986339c0bdaf))

## [5.5.5](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.5.4...v5.5.5) (2026-04-24)


### Dependencies

* **deps:** bump org.projectlombok:lombok from 1.18.44 to 1.18.46 ([0c90b4e](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/0c90b4e37bf3906189c3e69058ba73aa3fa16d4f))

## [5.5.4](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.5.3...v5.5.4) (2026-04-23)


### Bug Fixes

* eventual consistency for stale search index entries ([7866155](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/7866155343d8ab2798f1596e2c72f5094dacde18))


### Dependencies

* **deps-dev:** bump org.apache.maven.plugins:maven-jar-plugin ([e84e906](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/e84e906e45b116972d187bba3e577203792a2a11))
* **deps:** bump org.sonatype.central:central-publishing-maven-plugin ([44e0b0d](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/44e0b0d36b97f2cb5a233253c5e8163556d68094))

## [5.5.3](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.5.2...v5.5.3) (2026-04-08)


### Dependencies

* **deps-dev:** bump org.apache.maven.plugins:maven-compiler-plugin ([f763e1f](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/f763e1feae680b471aa9030e9be71b5cebd878d2))
* **deps:** bump cassandra-java-driver.version from 4.19.0 to 4.19.2 ([5e4d632](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/5e4d632c929bd8d630b7b47d752835c22446d7db))

## [5.5.2](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.5.1...v5.5.2) (2026-04-07)


### Bug Fixes

* **npe:** harden null handling in role/group/realm flows ([5cbb6a7](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/5cbb6a7df0943eff970127d62aa15d52e39d101c))


### Dependencies

* **deps-dev:** bump org.apache.maven.plugins:maven-surefire-plugin ([bbf51c1](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/bbf51c16c1358a61238e6e96907a96aef608c5fa))
* **deps:** bump keycloak.version from 26.5.2 to 26.5.7 ([#239](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/239)) ([9c948c4](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/9c948c4c18ca8e805f91fa0deb2670469bf5fa21))

## [5.5.1](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.5.0...v5.5.1) (2026-03-11)


### Bug Fixes

* allow single use object upsert ([1d17d01](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/1d17d01163dd14681258fbc7854af5332a5427d6))

## [5.5.0](https://github.com/ba-itsys/keycloak-cassandra-extension/compare/v5.4.6...v5.5.0) (2026-02-02)


### Features

* **keycloak:** update to 26.5.2 ([#235](https://github.com/ba-itsys/keycloak-cassandra-extension/issues/235)) ([e2e002d](https://github.com/ba-itsys/keycloak-cassandra-extension/commit/e2e002dfc95bc479dd57a7cceac47a0bbaa31d5c))
