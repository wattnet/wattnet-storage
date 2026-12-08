# Changelog

## [1.2.0](https://github.com/wattnet/wattnet-storage/compare/v1.1.0...v1.2.0) (2026-12-08)


### Features

* let a client that only reads skip the schema bootstrap with CLICKHOUSE_BOOTSTRAP=false ([#81](https://github.com/wattnet/wattnet-storage/issues/81)) ([5906dbd](https://github.com/wattnet/wattnet-storage/commit/5906dbd1689f45ba4c8ac6c4f8ce8809ede05798))
* read a series averaged by ClickHouse with resolution_minutes ([#85](https://github.com/wattnet/wattnet-storage/issues/85)) ([892c351](https://github.com/wattnet/wattnet-storage/commit/892c351f0acbd72b9ef2b2d1892346960e6f5565))
* support replicated ClickHouse and metrics declared by the services that write them ([#77](https://github.com/wattnet/wattnet-storage/issues/77)) ([9c84975](https://github.com/wattnet/wattnet-storage/commit/9c84975e7cce8f8d5703cef428b6b94dc5875b5a))
* tell where a series stops with latest_timestamp ([#91](https://github.com/wattnet/wattnet-storage/issues/91)) ([65633d9](https://github.com/wattnet/wattnet-storage/commit/65633d9aff16e0716d161d4b83023b7f51db1a40))


### Bug Fixes

* **deps:** bump urllib3 and virtualenv to resolve Dependabot alerts ([8544d9d](https://github.com/wattnet/wattnet-storage/commit/8544d9d5edf44d09625908f0964488436c4c5427))
* **deps:** bump urllib3 to 2.8.0 and virtualenv to 21.14.7 ([5e4814a](https://github.com/wattnet/wattnet-storage/commit/5e4814a1b6718d647f6c167f19cca697cd01a3c4))
* **deps:** update certifi, filelock and virtualenv in the lock to versions without known vulnerabilities ([#76](https://github.com/wattnet/wattnet-storage/issues/76)) ([0a1c069](https://github.com/wattnet/wattnet-storage/commit/0a1c06950809196347278f3a9163be3d24a1038f))
* keep the rows of a failed flush in the buffer and retry them instead of losing them ([#75](https://github.com/wattnet/wattnet-storage/issues/75)) ([145cd3c](https://github.com/wattnet/wattnet-storage/commit/145cd3c43fbe48aece4473da741c88abb693be82))
* rename the table zone_mix_generation to zone_mix ([#69](https://github.com/wattnet/wattnet-storage/issues/69)) ([3d0e5a1](https://github.com/wattnet/wattnet-storage/commit/3d0e5a19be17ea84debce8dccd878611454c2b2b))
* report the rows that ClickHouse did not confirm at shutdown ([#90](https://github.com/wattnet/wattnet-storage/issues/90)) ([3c5df09](https://github.com/wattnet/wattnet-storage/commit/3c5df097414863435e99cff209df0b4598b3e259))
* return the value as it is stored instead of rounding it to two decimals ([#78](https://github.com/wattnet/wattnet-storage/issues/78)) ([7350590](https://github.com/wattnet/wattnet-storage/commit/7350590b2bf36acba334e51ba1dd556ad8d0336f))


### Performance Improvements

* read a year of data with less than half the memory ([#79](https://github.com/wattnet/wattnet-storage/issues/79)) ([f96e5df](https://github.com/wattnet/wattnet-storage/commit/f96e5df16bda748a040d9ac44b7a913a6923778c))


### Documentation

* align community files with the repository reference ([18dbfdf](https://github.com/wattnet/wattnet-storage/commit/18dbfdf416021f1b25026ccbc4806a3fb38590e1))
* align README funding section with other wattnet repos ([c2c708b](https://github.com/wattnet/wattnet-storage/commit/c2c708b154033d2e6ff97a0dcdf649b1d6b5f963))
* align README funding section with other wattnet repos ([e3da375](https://github.com/wattnet/wattnet-storage/commit/e3da375f078f41a84102ba7b8de80d4964489817))
* document Conventional Commits and add the badge ([1c4cb9a](https://github.com/wattnet/wattnet-storage/commit/1c4cb9a6d3e0faa39d1940952d1bc077c8a23370))
* point to the renamed wattnet-software-architecture repository ([2c9820d](https://github.com/wattnet/wattnet-storage/commit/2c9820d06d67225ada7bfbf3ef9e1ff23a785383))
* point to the renamed wattnet-software-architecture repository ([2bb9353](https://github.com/wattnet/wattnet-storage/commit/2bb93539492bccd99e88ea45058a195db5080943))
* refresh the README badge table ([591f08f](https://github.com/wattnet/wattnet-storage/commit/591f08f839e33a267c742f2665c18c23e0970ce4))


### Build System

* **deps:** bump clickhouse-connect from 1.1.1 to 1.10.0 ([026f71c](https://github.com/wattnet/wattnet-storage/commit/026f71c0c95db577759fb36c3b56ac55911a7ef2))
* **deps:** bump clickhouse-connect from 1.1.1 to 1.10.0 ([4ba6cbf](https://github.com/wattnet/wattnet-storage/commit/4ba6cbfa460eda6851355096061878e71f0b3214))
* **deps:** bump clickhouse-connect from 1.10.0 to 1.11.0 ([25ce98a](https://github.com/wattnet/wattnet-storage/commit/25ce98afac20077388b0c2f19d47233df56e88ca))
* **deps:** bump clickhouse-connect from 1.10.0 to 1.11.0 ([5bf69e3](https://github.com/wattnet/wattnet-storage/commit/5bf69e34f57c9110cc92e7dc8300912650a13a05))
* **deps:** bump clickhouse-connect from 1.11.0 to 1.12.0 ([#72](https://github.com/wattnet/wattnet-storage/issues/72)) ([9afa28e](https://github.com/wattnet/wattnet-storage/commit/9afa28e122707ea7c82768aab0165ff624f1f315))
* **deps:** bump clickhouse-connect from 1.12.0 to 1.13.0 ([#89](https://github.com/wattnet/wattnet-storage/issues/89)) ([1a41879](https://github.com/wattnet/wattnet-storage/commit/1a41879542fc94a5ba43e76da42b7e5e9a86ee55))
* **deps:** bump clickhouse-connect from 1.13.0 to 1.14.0 ([#94](https://github.com/wattnet/wattnet-storage/issues/94)) ([74d5e59](https://github.com/wattnet/wattnet-storage/commit/74d5e59896f423072026db794317e515eac8b441))
* **deps:** bump cryptography from 48.0.0 to 50.0.0 ([c58cabc](https://github.com/wattnet/wattnet-storage/commit/c58cabc1320f863fa6575063a6c985d1c0210616))
* **deps:** bump cryptography from 48.0.0 to 50.0.0 ([5a92ce2](https://github.com/wattnet/wattnet-storage/commit/5a92ce2176d43da365b1d9b68606b56b9a335519))
* **deps:** bump pydantic from 2.13.4 to 2.13.5 ([550fa4d](https://github.com/wattnet/wattnet-storage/commit/550fa4d0029a06b31ededb29d75b45ce524c8bb5))
* **deps:** bump pydantic from 2.13.4 to 2.13.5 ([3da02f5](https://github.com/wattnet/wattnet-storage/commit/3da02f5dcfa596c8f204a0306b3559a6d00f49f7))
* **deps:** bump pydantic from 2.13.5 to 2.14.1 ([81c11a8](https://github.com/wattnet/wattnet-storage/commit/81c11a8fd06c92f6fc158442bbb64829cf8105ba))
* **deps:** bump pydantic from 2.13.5 to 2.14.1 ([b511013](https://github.com/wattnet/wattnet-storage/commit/b511013b286b221ff3d6f56e587b0fe27aabbbf1))
* **deps:** bump pydantic from 2.14.1 to 2.14.3 ([#73](https://github.com/wattnet/wattnet-storage/issues/73)) ([94d3388](https://github.com/wattnet/wattnet-storage/commit/94d338893208bd15527afa6b20122b1b901a1827))
* **deps:** bump pydantic from 2.14.3 to 2.14.4 ([#88](https://github.com/wattnet/wattnet-storage/issues/88)) ([7a9920d](https://github.com/wattnet/wattnet-storage/commit/7a9920dd611f0073accdf900e16bf6876f3b1605))
* **deps:** bump pydantic-settings from 2.14.1 to 2.15.0 ([22ea335](https://github.com/wattnet/wattnet-storage/commit/22ea335d318c230f173dcc33b86070adffd111dd))
* **deps:** bump pydantic-settings from 2.14.1 to 2.15.0 ([b475fed](https://github.com/wattnet/wattnet-storage/commit/b475fed95d188341e3b997ab29b808389c53f040))
* **deps:** bump pydantic-settings from 2.15.0 to 2.16.3 ([#84](https://github.com/wattnet/wattnet-storage/issues/84)) ([3ed22f1](https://github.com/wattnet/wattnet-storage/commit/3ed22f100a47ed693df1b630510f467b680d93ec))
* **deps:** bump pydantic-settings from 2.16.3 to 2.16.4 ([#93](https://github.com/wattnet/wattnet-storage/issues/93)) ([8913dcf](https://github.com/wattnet/wattnet-storage/commit/8913dcfa8e864a7420b9b0aef1b42129bd900dce))
* **deps:** bump stevedore from 5.8.0 to 5.10.0 ([#83](https://github.com/wattnet/wattnet-storage/issues/83)) ([22da842](https://github.com/wattnet/wattnet-storage/commit/22da842074529b32f8685bb32ed7bced3769c7cb))
* **deps:** bump the dev-dependencies group across 1 directory with 3 updates ([#74](https://github.com/wattnet/wattnet-storage/issues/74)) ([2b053ee](https://github.com/wattnet/wattnet-storage/commit/2b053ee593c11d2a2f26244a206ec87b60a50482))
* **deps:** bump the dev-dependencies group across 1 directory with 6 updates ([f5dd1f6](https://github.com/wattnet/wattnet-storage/commit/f5dd1f66c4b8ebda91029b6d7410dcb05b02466b))
* **deps:** bump the dev-dependencies group across 1 directory with 6 updates ([78097df](https://github.com/wattnet/wattnet-storage/commit/78097df9cfbc0fbce8cc64ad4c02f6fefba40942))
* **deps:** bump the dev-dependencies group across 1 directory with 6 updates ([4a1dfaa](https://github.com/wattnet/wattnet-storage/commit/4a1dfaa8df968d47eed6cd546f0da3fbd2947c31))
* **deps:** bump the dev-dependencies group across 1 directory with 6 updates ([9814d68](https://github.com/wattnet/wattnet-storage/commit/9814d68b67f8896ed211b4e868eb9bdf252afb08))
* **deps:** bump the dev-dependencies group with 3 updates ([#82](https://github.com/wattnet/wattnet-storage/issues/82)) ([8ed1a49](https://github.com/wattnet/wattnet-storage/commit/8ed1a49c7e489fb19830dcdc41136cde60fa702b))
* **deps:** bump the dev-dependencies group with 3 updates ([#87](https://github.com/wattnet/wattnet-storage/issues/87)) ([33e9275](https://github.com/wattnet/wattnet-storage/commit/33e9275c32f537870ef6727b2ffa8bca45713c80))
* **deps:** bump tox ([#92](https://github.com/wattnet/wattnet-storage/issues/92)) ([1aa46ba](https://github.com/wattnet/wattnet-storage/commit/1aa46baa542732113de39e76751441405bd0bdd7))
* drop support for Python 3.10 and update filelock and virtualenv in the lock ([#80](https://github.com/wattnet/wattnet-storage/issues/80)) ([ceaa85a](https://github.com/wattnet/wattnet-storage/commit/ceaa85a55056de598d7fd282c1ecf8a4a1432f36))
* migrate linting and formatting to Ruff ([13339d0](https://github.com/wattnet/wattnet-storage/commit/13339d06be117502152b163b3b4995165d6968d1))
* migrate to Ruff and refresh README badges ([3c9d1d3](https://github.com/wattnet/wattnet-storage/commit/3c9d1d3cf513ca4822e667e8aa5b442dd73b933a))

## [1.1.0](https://github.com/wattnet/wattnet-storage/compare/v1.0.0...v1.1.0) (2026-06-11)


### Features

* add ClickHouse logs configuration to manage log retention and disable unnecessary logs ([8831278](https://github.com/wattnet/wattnet-storage/commit/8831278f9a652f0da298d3efad2fdc5cc5fdf995))
* add ClickHouse logs configuration to manage log retention and disable unnecessary logs ([d67e339](https://github.com/wattnet/wattnet-storage/commit/d67e339e3462f7ef3c0634f4021b65731de1934f))
* add CONTRIBUTING, SECURITY, and CODE OF CONDUCT documents; create issue templates for bug reports and feature requests ([148a7ca](https://github.com/wattnet/wattnet-storage/commit/148a7ca3e17d878ce54d8ab5ea1547124f4497c2))
* add LICENSE file with Apache License 2.0 details ([4347059](https://github.com/wattnet/wattnet-storage/commit/434705904c42ecbfecbbe1cce936cc7c1d0d39b7))
* add listen_host configuration to enforce IPv4 only ([8c04946](https://github.com/wattnet/wattnet-storage/commit/8c04946f8aecb76547697d0da9ba26306ba3370f))
* add listen_host configuration to enforce IPv4 only ([81411b1](https://github.com/wattnet/wattnet-storage/commit/81411b1741805ac3228edf09a71941d85defa747))
* add new metric types and update ClickHouse table schemas for zone load and impact metrics ([97aeeca](https://github.com/wattnet/wattnet-storage/commit/97aeeca7ef6a97238f528c81aaf259cc36cdb5d1))
* add zone_mix_generation schema and dashboard for generation and mix data ([018c825](https://github.com/wattnet/wattnet-storage/commit/018c82582051dd0f8962427f5ba24c9c201b870a))
* enhance ClickHouseClient with buffered writes and schema bootstrap ([49bc904](https://github.com/wattnet/wattnet-storage/commit/49bc904f56daf71540f447a48790daa6a4312634))
* enhance ClickHouseClient with buffered writes and schema bootstrap ([663385a](https://github.com/wattnet/wattnet-storage/commit/663385a911d066180d466b3946838fcdbdd49cf4))
* grafana dashboards with clickhouse database ([0b290bc](https://github.com/wattnet/wattnet-storage/commit/0b290bc4d0625cffb8dfc443d025032165b6860c))
* grafana dashboards with clickhouse database ([598ebe4](https://github.com/wattnet/wattnet-storage/commit/598ebe46d9b5c24c6b38a7f46421cd281ddd7b21))
* implement thread-local client storage in ClickHouseClient for concurrent queries ([2142355](https://github.com/wattnet/wattnet-storage/commit/2142355cf059c87831e8efe3dc470e34c71ffa8e))
* implement thread-local client storage in ClickHouseClient for concurrent queries ([279cc13](https://github.com/wattnet/wattnet-storage/commit/279cc13dd020bc63d5659cd00f3341048e9a6a94))
* implement time range resolution and refactor query building in ClickHouseClient ([ce4c0c4](https://github.com/wattnet/wattnet-storage/commit/ce4c0c4ba004cb4256da9a2634f291a66e90844c))
* Initialize wattnet-storage project with base structure and VictoriaMetrics client ([1dae3fd](https://github.com/wattnet/wattnet-storage/commit/1dae3fde25bc0995cab82813403ef67d10dadc5b))
* replace env-driven settings singleton with explicit StorageConfig ([a73ccb0](https://github.com/wattnet/wattnet-storage/commit/a73ccb0994020aeec23574eb5a9769d80ec76ff9))
* replace env-driven settings singleton with explicit StorageConfig ([a73ccb0](https://github.com/wattnet/wattnet-storage/commit/a73ccb0994020aeec23574eb5a9769d80ec76ff9))
* replace settings singleton with explicit StorageConfig dataclass ([3ab5bd0](https://github.com/wattnet/wattnet-storage/commit/3ab5bd0a8dc0921a9e1d653a4d0f155fee0948e2))
* Replace VictoriaMetrics with ClickHouse as the storage backend … ([83c7339](https://github.com/wattnet/wattnet-storage/commit/83c73398fc696411eeb501db4b7a3824f471b964))
* Replace VictoriaMetrics with ClickHouse as the storage backend and update related configurations ([6378d0e](https://github.com/wattnet/wattnet-storage/commit/6378d0efe1e28cbcee210f15a58cfeb53c803fc7))
* update ClickHouse table schemas to use Float32 for value columns ([a7e9bc8](https://github.com/wattnet/wattnet-storage/commit/a7e9bc8264d269373c712f6f052d960a946cf766))
* update README with detailed storage backend and client library information; reorganize integration test docker-compose file ([e7cd4bd](https://github.com/wattnet/wattnet-storage/commit/e7cd4bdf9f4192b770ec88310604fd47d8348498))


### Bug Fixes

* Add timezone information to timestamp in ClickHouseClient ([5437dc4](https://github.com/wattnet/wattnet-storage/commit/5437dc4df18418978cd0b6d90bbc7a21143efb09))
* Add timezone information to timestamp in ClickHouseClient ([c9a4acb](https://github.com/wattnet/wattnet-storage/commit/c9a4acb0d0d4817904ee3c98411339448946437c))
* change lineInterpolation from linear to smooth in wattnet footprints dashboard ([c4eba99](https://github.com/wattnet/wattnet-storage/commit/c4eba99f50baaeaff088c8a2ccfde4e0224a6ad1))
* change lineInterpolation from linear to smooth in wattnet footprints dashboard ([32e796b](https://github.com/wattnet/wattnet-storage/commit/32e796b0e7437f25433a2be4bb63986bb93bd6e5))
* improve time range determination logic in ClickHouseClient ([7b23b5d](https://github.com/wattnet/wattnet-storage/commit/7b23b5d4b7bef76224513686df96469aa450364e))
* remove score_type column from local and global score table schemas ([c7ef06e](https://github.com/wattnet/wattnet-storage/commit/c7ef06e74f08e5688fe46ff680e101d22865d813))
* remove score_type column from local and global score table schemas ([123a691](https://github.com/wattnet/wattnet-storage/commit/123a69137587bc82c12c7faccd83879ca78ad93d))
* round metric values to two decimal places for consistency ([de33f92](https://github.com/wattnet/wattnet-storage/commit/de33f92764a05ec59598d331506ec276a8ad0bf5))
* update ClickHouse test service configuration for environment variables and volume path ([4d44819](https://github.com/wattnet/wattnet-storage/commit/4d44819d3b17056ee17ab068ffeccf37b26eb9f1))
* update Grafana dashboard IDs and plugin versions, and adjust SQL queries for final results ([c0d5e31](https://github.com/wattnet/wattnet-storage/commit/c0d5e311742358207ead1f8c3d731688b782cb12))
* update Grafana dashboard IDs and plugin versions, and adjust SQL queries for final results ([2d9b0c3](https://github.com/wattnet/wattnet-storage/commit/2d9b0c37b6e0b19361435d884ba61eab2ef4a838))
* update insertNulls value to 900000 in multiple Grafana dashboard JSON files (Disconnect values &gt; 15m) ([9456507](https://github.com/wattnet/wattnet-storage/commit/9456507bbf8970c21d8b08d20212d300cd006ef1))
* update insertNulls value to 900000 in multiple Grafana dashboard JSON files (Disconnect values &gt; 15m) ([88cfa3d](https://github.com/wattnet/wattnet-storage/commit/88cfa3d5a72b6cab1ae8b7551fc36e01fa264029))
* update project description for clarity and accuracy ([986ea4a](https://github.com/wattnet/wattnet-storage/commit/986ea4aa535f48d34bfc88572cd29ab92de27c33))
* update zone status options and queries in multiple Grafana dashboard JSON files ([523ce8c](https://github.com/wattnet/wattnet-storage/commit/523ce8cf60e8a19f58a9784a426beae7e30860d4))


### Documentation

* correct badge alignment in README ([11d212d](https://github.com/wattnet/wattnet-storage/commit/11d212d1015943f40ace953cbba8f360ce146045))
* improve clarity in related projects section of README ([0b23ec0](https://github.com/wattnet/wattnet-storage/commit/0b23ec07c5e758be3c8f7f86d1b079aff2ddac1d))
* update README and CONTRIBUTING for StorageConfig API ([b13e6ef](https://github.com/wattnet/wattnet-storage/commit/b13e6ef001b35006f7f68c67fbea0f5682b63f8a))
* update README to include wattnet-forecast in ClickHouseConfig usage ([2aa3bd8](https://github.com/wattnet/wattnet-storage/commit/2aa3bd870e464c07c0a604eb84959902f355a055))


### Build System

* add pydantic as direct dependency, remove Dockerfile ([c08b0a0](https://github.com/wattnet/wattnet-storage/commit/c08b0a0162778848311b024184b20640de28579d))
