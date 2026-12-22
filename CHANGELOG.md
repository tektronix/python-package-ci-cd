# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com), and this
project adheres to [Semantic Versioning](https://semver.org).

Valid subsections within a version are:

- Added
- Changed
- Deprecated
- Removed
- Fixed
- Security

---

## Unreleased

Things to be included in the next release go here.

### Added

- Added an optional `use-tox-uv` input to the `_reusable-test-code.yml` and `_reusable-test-docs.yml` workflows that installs [`tox-uv`](https://github.com/tox-dev/tox-uv) alongside tox, and documented the caveat for tox configurations that override `install_command`.

### Changed

- Bumped dependency versions.

---

## v1.10.3 (2026-12-04)

### Merged Pull Requests

- chore(python-deps): update dependency packaging to v26.4 in all dependant actions ([#1362](https://github.com/tektronix/python-package-ci-cd/pull/1362))
- chore(python-deps): update dependency tomlkit to v0.15.3 in all dependant actions ([#1361](https://github.com/tektronix/python-package-ci-cd/pull/1361))
- chore(python-deps): update dependency virtualenv to v21.15.13 in all dependant actions ([#1360](https://github.com/tektronix/python-package-ci-cd/pull/1360))
- chore(python-deps): update dependency pbs-installer to v2026.11.23 in all dependant actions ([#1359](https://github.com/tektronix/python-package-ci-cd/pull/1359))
- chore(python-deps): update dependency charset-normalizer to v3.5.3 in all dependant actions ([#1356](https://github.com/tektronix/python-package-ci-cd/pull/1356))
- chore(python-deps): update dependency pbs-installer to v2026.11.10 in all dependant actions ([#1355](https://github.com/tektronix/python-package-ci-cd/pull/1355))
- chore(python-deps): update dependency certifi to v2026.11.20 in all dependant actions ([#1352](https://github.com/tektronix/python-package-ci-cd/pull/1352))
- chore(python-deps): update dependency poetry to v2.5.2 in all dependant actions ([#1351](https://github.com/tektronix/python-package-ci-cd/pull/1351))
- chore(python-deps): update dependency virtualenv to v21.15.11 in all dependant actions ([#1350](https://github.com/tektronix/python-package-ci-cd/pull/1350))
- chore(python-deps): update dependency soupsieve to v4.1.2 in all dependant actions ([#1341](https://github.com/tektronix/python-package-ci-cd/pull/1341))
- chore(python-deps): update dependency pyyaml to v6.0.4 in all dependant actions ([#1349](https://github.com/tektronix/python-package-ci-cd/pull/1349))
- chore(python-deps): update dependency platformdirs to v4.14.8 in all dependant actions ([#1347](https://github.com/tektronix/python-package-ci-cd/pull/1347))
- chore(python-deps): update dependency typer to v0.29.2 in all dependant actions ([#1342](https://github.com/tektronix/python-package-ci-cd/pull/1342))
- chore(python-deps): update dependency virtualenv to v21.15.9 in all dependant actions ([#1343](https://github.com/tektronix/python-package-ci-cd/pull/1343))
- chore(python-deps): update dependency pylint to v4.1.4 for dev ([#1330](https://github.com/tektronix/python-package-ci-cd/pull/1330))
- chore(python-deps): update pydantic dependencies in all dependant actions ([#1286](https://github.com/tektronix/python-package-ci-cd/pull/1286))
- chore(python-deps): update dependency filelock to v4.2.12 in all dependant actions ([#1340](https://github.com/tektronix/python-package-ci-cd/pull/1340))
- chore(python-deps): update dependency virtualenv to v21.15.8 in all dependant actions ([#1337](https://github.com/tektronix/python-package-ci-cd/pull/1337))
- chore(python-deps): update dependency platformdirs to v4.14.7 in all dependant actions ([#1339](https://github.com/tektronix/python-package-ci-cd/pull/1339))
- chore(python-deps): update dependency platformdirs to v4.14.6 in all dependant actions ([#1336](https://github.com/tektronix/python-package-ci-cd/pull/1336))
- chore(python-deps): update dependency filelock to v4.2.11 in all dependant actions ([#1335](https://github.com/tektronix/python-package-ci-cd/pull/1335))
- chore(python-deps): update dependency virtualenv to v21.15.7 in all dependant actions ([#1334](https://github.com/tektronix/python-package-ci-cd/pull/1334))
- chore(python-deps): update dependency toml-sort to v0.26.0 for actions/update_development_dependencies ([#1332](https://github.com/tektronix/python-package-ci-cd/pull/1332))
- chore(python-deps): update dependency soupsieve to v4.1.1 in all dependant actions ([#1331](https://github.com/tektronix/python-package-ci-cd/pull/1331))
- chore(config): migrate Renovate config ([#1326](https://github.com/tektronix/python-package-ci-cd/pull/1326))
- fix(sbom-scan): give the SBOM artifacts and release assets descriptive names ([#1328](https://github.com/tektronix/python-package-ci-cd/pull/1328))
- chore(python-deps): update dependency typer to v0.28.0 in all dependant actions ([#1319](https://github.com/tektronix/python-package-ci-cd/pull/1319))
- chore(python-deps): update dependency soupsieve to v4.1 in all dependant actions ([#1323](https://github.com/tektronix/python-package-ci-cd/pull/1323))
- chore(python-deps): update dependency markdown-it-py to v4.3.0 in all dependant actions ([#1324](https://github.com/tektronix/python-package-ci-cd/pull/1324))
- chore(python-deps): update dependency loguru to v0.8.0 in all dependant actions ([#1327](https://github.com/tektronix/python-package-ci-cd/pull/1327))
- chore(python-deps): update dependency xattr to v1.3.1 in all dependant actions ([#1325](https://github.com/tektronix/python-package-ci-cd/pull/1325))
- chore(python-deps): update dependency filelock to v4.2.10 in all dependant actions ([#1322](https://github.com/tektronix/python-package-ci-cd/pull/1322))
- chore(python-deps): update dependency click to v8.5.1 in all dependant actions ([#1320](https://github.com/tektronix/python-package-ci-cd/pull/1320))
- chore(python-deps): update dependency virtualenv to v21.15.6 in all dependant actions ([#1321](https://github.com/tektronix/python-package-ci-cd/pull/1321))
- chore(python-deps): update dependency pydantic-core to v2.50.3 in all dependant actions ([#1318](https://github.com/tektronix/python-package-ci-cd/pull/1318))
- chore(python-deps): update dependency typing-inspection to v0.4.5 in all dependant actions ([#1313](https://github.com/tektronix/python-package-ci-cd/pull/1313))
- chore(python-deps): update dependency soupsieve to v4.0.1 in all dependant actions ([#1316](https://github.com/tektronix/python-package-ci-cd/pull/1316))
- chore(python-deps): update dependency filelock to v4.2.8 in all dependant actions ([#1311](https://github.com/tektronix/python-package-ci-cd/pull/1311))
- chore(python-deps): update dependency dulwich to v1.2.21 in all dependant actions ([#1317](https://github.com/tektronix/python-package-ci-cd/pull/1317))
- chore(gh-actions-deps): update github/codeql-action action to v4.39.3 in all dependant reusable workflows ([#1315](https://github.com/tektronix/python-package-ci-cd/pull/1315))
- chore(python-deps): update dependency platformdirs to v4.14.4 in all dependant actions ([#1312](https://github.com/tektronix/python-package-ci-cd/pull/1312))
- chore(python-deps): update dependency virtualenv to v21.15.5 in all dependant actions ([#1310](https://github.com/tektronix/python-package-ci-cd/pull/1310))
- chore(python-deps): update dependency soupsieve to v4 in all dependant actions ([#1308](https://github.com/tektronix/python-package-ci-cd/pull/1308))
- chore(python-deps): update dependency virtualenv to v21.15.3 in all dependant actions ([#1309](https://github.com/tektronix/python-package-ci-cd/pull/1309))
- chore(gh-actions-deps): update github/codeql-action action to v4.39.2 in all dependant reusable workflows ([#1307](https://github.com/tektronix/python-package-ci-cd/pull/1307))
- chore(python-deps): update dependency filelock to v4.2.7 in all dependant actions ([#1306](https://github.com/tektronix/python-package-ci-cd/pull/1306))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v28 in all dependant reusable workflows ([#1302](https://github.com/tektronix/python-package-ci-cd/pull/1302))
- chore(python-deps): update dependency anyio to v4.16.0 in all dependant actions ([#1304](https://github.com/tektronix/python-package-ci-cd/pull/1304))
- chore(python-deps): update dependency fastjsonschema to v2.22.3 in all dependant actions ([#1305](https://github.com/tektronix/python-package-ci-cd/pull/1305))
- chore(python-deps): update dependency nodeenv to v1.12.0 in all dependant actions ([#1301](https://github.com/tektronix/python-package-ci-cd/pull/1301))
- chore(python-deps): update dependency platformdirs to v4.14.3 in all dependant actions ([#1303](https://github.com/tektronix/python-package-ci-cd/pull/1303))
- chore(python-deps): update dependency soupsieve to v3 in all dependant actions ([#1300](https://github.com/tektronix/python-package-ci-cd/pull/1300))
- chore(python-deps): update dependency platformdirs to v4.14.2 in all dependant actions ([#1299](https://github.com/tektronix/python-package-ci-cd/pull/1299))
- chore(python-deps): update dependency setuptools to v84.2.1 in all dependant actions ([#1293](https://github.com/tektronix/python-package-ci-cd/pull/1293))
- chore(gh-actions-deps): update actions/setup-python action to v7.1.0 in all dependant reusable workflows ([#1292](https://github.com/tektronix/python-package-ci-cd/pull/1292))
- chore(python-deps): update dependency filelock to v4.2.6 in all dependant actions ([#1298](https://github.com/tektronix/python-package-ci-cd/pull/1298))
- chore(python-deps): update dependency virtualenv to v21.15.2 in all dependant actions ([#1294](https://github.com/tektronix/python-package-ci-cd/pull/1294))
- chore(python-deps): update dependency msgpack to v1.2.4 in all dependant actions ([#1288](https://github.com/tektronix/python-package-ci-cd/pull/1288))
- chore(python-deps): update dependency win32-setctime to v1.2.1 in all dependant actions ([#1291](https://github.com/tektronix/python-package-ci-cd/pull/1291))
- chore(python-deps): update dependency pbs-installer to v2026.10.25 in all dependant actions ([#1290](https://github.com/tektronix/python-package-ci-cd/pull/1290))
- chore(python-deps): update dependency nodeenv to v1.11.1 in all dependant actions ([#1289](https://github.com/tektronix/python-package-ci-cd/pull/1289))
- chore(python-deps): update dependency filelock to v4.2.5 in all dependant actions ([#1287](https://github.com/tektronix/python-package-ci-cd/pull/1287))
- chore(python-deps): update dependency setuptools to v84.1.0 [security] ([#1274](https://github.com/tektronix/python-package-ci-cd/pull/1274))
- chore(python-deps): update dependency dulwich to v1.2.20 in all dependant actions ([#1284](https://github.com/tektronix/python-package-ci-cd/pull/1284))
- chore(gh-actions-deps): update stefanzweifel/git-auto-commit-action action to v7.2.1 in all dependant reusable workflows ([#1282](https://github.com/tektronix/python-package-ci-cd/pull/1282))
- chore(gh-actions-deps): update github/codeql-action action to v4.39.1 in all dependant reusable workflows ([#1278](https://github.com/tektronix/python-package-ci-cd/pull/1278))
- chore(gh-actions-deps): update pypa/gh-action-pypi-publish action to v1.14.3 in all dependant reusable workflows ([#1281](https://github.com/tektronix/python-package-ci-cd/pull/1281))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v3.0.2 in all dependant reusable workflows ([#1280](https://github.com/tektronix/python-package-ci-cd/pull/1280))
- chore(pre-commit): replace poetry-audit with osv-scanner and update dependencies in configuration files ([#1279](https://github.com/tektronix/python-package-ci-cd/pull/1279))

### Changed

- Bumped dependency versions.
- The SBOMs created by the `sbom-scan` reusable workflow are now uploaded as workflow artifacts and
    attached to releases as `<repository-name>-sbom.spdx.json` (full SBOM, previously
    `<repository-name>-create-and-scan-sbom.spdx.json`) and
    `<repository-name>-production-sbom.spdx.json` (production SBOM, previously
    `<repository-name>-create-and-scan-sbom-2.spdx.json`).
- Removed this repository's tox `install_command` override, which isn't needed and doesn't work in environments created by `tox-uv`.

---

## v1.10.2 (2026-11-04)

### Merged Pull Requests

- chore(python-deps): update dependency filelock to v4.2.1 [security] ([#1273](https://github.com/tektronix/python-package-ci-cd/pull/1273))
- chore(gh-actions-deps): update github/codeql-action action to v4.39.0 in all dependant reusable workflows ([#1264](https://github.com/tektronix/python-package-ci-cd/pull/1264))
- chore(python-deps): update dependency pylint to v4.1.3 for dev ([#1248](https://github.com/tektronix/python-package-ci-cd/pull/1248))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v27 in all dependant reusable workflows ([#1246](https://github.com/tektronix/python-package-ci-cd/pull/1246))
- chore(python-deps): update dependency virtualenv to v21.14.13 [security] ([#1271](https://github.com/tektronix/python-package-ci-cd/pull/1271))
- chore(python-deps): update dependency pbs-installer to v2026.10.13 in all dependant actions ([#1270](https://github.com/tektronix/python-package-ci-cd/pull/1270))
- chore(python-deps): update dependency typer to v0.27.3 in all dependant actions ([#1262](https://github.com/tektronix/python-package-ci-cd/pull/1262))
- chore(python-deps): update dependency virtualenv to v21.14.11 in all dependant actions ([#1268](https://github.com/tektronix/python-package-ci-cd/pull/1268))
- chore(python-deps): update dependency virtualenv to v21.14.10 in all dependant actions ([#1267](https://github.com/tektronix/python-package-ci-cd/pull/1267))
- chore(gh-actions-deps): update actions/setup-node action to v7.1.0 in all dependant reusable workflows ([#1263](https://github.com/tektronix/python-package-ci-cd/pull/1263))
- chore(python-deps): update dependency virtualenv to v21.14.9 [security] ([#1259](https://github.com/tektronix/python-package-ci-cd/pull/1259))
- chore(python-deps): update dependency tomlkit to v0.15.2 in all dependant actions ([#1261](https://github.com/tektronix/python-package-ci-cd/pull/1261))
- chore(python-deps): update dependency pkginfo to v1.13.3 in all dependant actions ([#1260](https://github.com/tektronix/python-package-ci-cd/pull/1260))
- chore(python-deps): update dependency cryptography to v50.0.2 in all dependant actions ([#1256](https://github.com/tektronix/python-package-ci-cd/pull/1256))
- chore(python-deps): update dependency pbs-installer to v2026.9.29 in all dependant actions ([#1247](https://github.com/tektronix/python-package-ci-cd/pull/1247))
- chore(python-deps): update dependency msgpack to v1.2.3 in all dependant actions ([#1244](https://github.com/tektronix/python-package-ci-cd/pull/1244))
- chore(python-deps): update dependency dulwich to v1.2.17 in all dependant actions ([#1258](https://github.com/tektronix/python-package-ci-cd/pull/1258))
- chore(python-deps): update dependency distlib to v0.4.4 in all dependant actions ([#1257](https://github.com/tektronix/python-package-ci-cd/pull/1257))
- chore(python-deps): update dependency pylint to v4.0.10 for dev ([#1245](https://github.com/tektronix/python-package-ci-cd/pull/1245))
- chore(gh-actions-deps): update github/codeql-action action to v4.38.3 in all dependant reusable workflows ([#1254](https://github.com/tektronix/python-package-ci-cd/pull/1254))
- chore(python-deps): update dependency charset-normalizer to v3.5.2 in all dependant actions ([#1255](https://github.com/tektronix/python-package-ci-cd/pull/1255))
- chore(python-deps): update dependency certifi to v2026.10.19 [security] ([#1253](https://github.com/tektronix/python-package-ci-cd/pull/1253))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.24.3 in all dependant reusable workflows ([#1252](https://github.com/tektronix/python-package-ci-cd/pull/1252))
- chore(gh-actions-deps): update actions/upload-artifact action to v7.0.2 in all dependant reusable workflows ([#1251](https://github.com/tektronix/python-package-ci-cd/pull/1251))
- chore(python-deps): update dependency filelock to v4.0.5 in all dependant actions ([#1241](https://github.com/tektronix/python-package-ci-cd/pull/1241))
- chore(gh-actions-deps): update actions/download-artifact action to v8.0.2 in all dependant reusable workflows ([#1250](https://github.com/tektronix/python-package-ci-cd/pull/1250))
- chore(python-deps): update dependency platformdirs to v4.12.1 in all dependant actions ([#1242](https://github.com/tektronix/python-package-ci-cd/pull/1242))
- chore(pre-commit): update args for linting to ignore CVE-2026-81726 for nltk transitive dependency ([#1249](https://github.com/tektronix/python-package-ci-cd/pull/1249))

### Changed

- Bumped dependency versions.

---

## v1.10.1 (2026-10-05)

### Merged Pull Requests

- chore(python-deps): update dependency poetry-core to v2.4.1 for actions/create_unique_testpypi_version ([#1027](https://github.com/tektronix/python-package-ci-cd/pull/1027))
- chore(python-deps): update dependency urllib3 to v2.8.0 [security] ([#1236](https://github.com/tektronix/python-package-ci-cd/pull/1236))
- chore(python-deps): update poetry dependencies in all dependant actions ([#1229](https://github.com/tektronix/python-package-ci-cd/pull/1229))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v25 in all dependant reusable workflows ([#1239](https://github.com/tektronix/python-package-ci-cd/pull/1239))
- chore(python-deps): update dependency identify to v2.6.20 in all dependant actions ([#1240](https://github.com/tektronix/python-package-ci-cd/pull/1240))
- chore(python-deps): update dependency platformdirs to v4.12.0 in all dependant actions ([#1238](https://github.com/tektronix/python-package-ci-cd/pull/1238))
- chore(python-deps): update dependency filelock to v4 in all dependant actions ([#1231](https://github.com/tektronix/python-package-ci-cd/pull/1231))
- chore(python-deps): update dependency nodeenv to v1.11.0 in all dependant actions ([#1237](https://github.com/tektronix/python-package-ci-cd/pull/1237))
- chore(python-deps): update dependency virtualenv to v21.12.1 in all dependant actions ([#1228](https://github.com/tektronix/python-package-ci-cd/pull/1228))
- chore(python-deps): update dependency pkginfo to v1.13 in all dependant actions ([#1209](https://github.com/tektronix/python-package-ci-cd/pull/1209))
- chore(python-deps): update dependency platformdirs to v4.11.15 in all dependant actions ([#1235](https://github.com/tektronix/python-package-ci-cd/pull/1235))
- chore(python-deps): update dependency platformdirs to v4.11.13 in all dependant actions ([#1234](https://github.com/tektronix/python-package-ci-cd/pull/1234))
- chore(python-deps): update dependency pbs-installer to v2026.9.24 in all dependant actions ([#1233](https://github.com/tektronix/python-package-ci-cd/pull/1233))
- chore(gh-actions-deps): update github/codeql-action action to v4.38.2 in all dependant reusable workflows ([#1232](https://github.com/tektronix/python-package-ci-cd/pull/1232))
- chore(python-deps): update dependency soupsieve to v2.10 in all dependant actions ([#1230](https://github.com/tektronix/python-package-ci-cd/pull/1230))
- chore(python-deps): update dependency pyproject-hooks to v1.3.3 in all dependant actions ([#1222](https://github.com/tektronix/python-package-ci-cd/pull/1222))
- chore(python-deps): update dependency trove-classifiers to v2026.9.21.13 in all dependant actions ([#1226](https://github.com/tektronix/python-package-ci-cd/pull/1226))
- chore(python-deps): update dependency anyio to v4.15.1 in all dependant actions ([#1219](https://github.com/tektronix/python-package-ci-cd/pull/1219))
- chore(gh-actions-deps): update codecov/codecov-action action to v7.1.1 in all dependant reusable workflows ([#1217](https://github.com/tektronix/python-package-ci-cd/pull/1217))
- chore(python-deps): update dependency pylint to v4.0.9 for dev ([#1225](https://github.com/tektronix/python-package-ci-cd/pull/1225))
- chore(gh-actions-deps): update github/codeql-action action to v4.38.1 in all dependant reusable workflows ([#1218](https://github.com/tektronix/python-package-ci-cd/pull/1218))
- chore(python-deps): update dependency platformdirs to v4.11.12 in all dependant actions ([#1224](https://github.com/tektronix/python-package-ci-cd/pull/1224))
- chore(python-deps): update dependency toml-sort to v0.25.0 for actions/update_development_dependencies ([#1223](https://github.com/tektronix/python-package-ci-cd/pull/1223))
- chore(python-deps): update dependency build to v1.6.0 in all dependant actions ([#1201](https://github.com/tektronix/python-package-ci-cd/pull/1201))
- chore(python-deps): update dependency pbs-installer to v2026.9.1 in all dependant actions ([#1221](https://github.com/tektronix/python-package-ci-cd/pull/1221))
- chore(python-deps): update dependency idna to v3.20 in all dependant actions ([#1220](https://github.com/tektronix/python-package-ci-cd/pull/1220))
- chore(python-deps): update dependency pydantic-core to v2.46.5 in all dependant actions ([#1202](https://github.com/tektronix/python-package-ci-cd/pull/1202))
- chore(python-deps): update dependency virtualenv to v21.7.7 in all dependant actions ([#1207](https://github.com/tektronix/python-package-ci-cd/pull/1207))
- chore(python-deps): update dependency typer to v0.27.2 in all dependant actions ([#1203](https://github.com/tektronix/python-package-ci-cd/pull/1203))
- chore(python-deps): update dependency rapidfuzz to v3.14.6 in all dependant actions ([#1216](https://github.com/tektronix/python-package-ci-cd/pull/1216))
- chore(gh-actions-deps): update anchore/scan-action action to v7.4.2 in all dependant reusable workflows ([#1205](https://github.com/tektronix/python-package-ci-cd/pull/1205))
- chore(python-deps): update dependency platformdirs to v4.11.11 in all dependant actions ([#1214](https://github.com/tektronix/python-package-ci-cd/pull/1214))
- chore(python-deps): update dependency filelock to v3.32.7 in all dependant actions ([#1213](https://github.com/tektronix/python-package-ci-cd/pull/1213))
- chore(python-deps): update dependency dulwich to v1.2.15 in all dependant actions ([#1212](https://github.com/tektronix/python-package-ci-cd/pull/1212))

### Changed

- Bumped dependency versions.

---

## v1.10.0 (2026-09-24)

### Merged Pull Requests

- chore(python-deps): update dependency pylint to v4.0.8 for dev ([#1208](https://github.com/tektronix/python-package-ci-cd/pull/1208))
- feat(sbom-scan): enhance SBOM scanning with production dependency groups ([#1211](https://github.com/tektronix/python-package-ci-cd/pull/1211))
- chore(python-deps): update dependency dulwich to v1.2.14 in all dependant actions ([#1206](https://github.com/tektronix/python-package-ci-cd/pull/1206))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.24.2 in all dependant reusable workflows ([#1204](https://github.com/tektronix/python-package-ci-cd/pull/1204))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.24.1 in all dependant reusable workflows ([#1198](https://github.com/tektronix/python-package-ci-cd/pull/1198))
- chore(gh-actions-deps): update anchore/scan-action action to v7.4.1 in all dependant reusable workflows ([#1199](https://github.com/tektronix/python-package-ci-cd/pull/1199))
- chore(python-deps): update dependency platformdirs to v4.11.5 in all dependant actions ([#1200](https://github.com/tektronix/python-package-ci-cd/pull/1200))
- chore(python-deps): update dependency click to v8.5.0 in all dependant actions ([#1195](https://github.com/tektronix/python-package-ci-cd/pull/1195))
- chore(gh-actions-deps): update re-actors/alls-green action to v1.3.0 in all dependant reusable workflows ([#1186](https://github.com/tektronix/python-package-ci-cd/pull/1186))
- chore(gh-actions-deps): update re-actors/alls-green action to v1.3.0 in dev workflows ([#1187](https://github.com/tektronix/python-package-ci-cd/pull/1187))
- chore(python-deps): update dependency msgpack to v1.2.2 in all dependant actions ([#1197](https://github.com/tektronix/python-package-ci-cd/pull/1197))
- chore(pre-commit-deps): pre-commit autoupdate ([#1051](https://github.com/tektronix/python-package-ci-cd/pull/1051))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.9 in all dependant reusable workflows ([#1194](https://github.com/tektronix/python-package-ci-cd/pull/1194))
- chore(python-deps): update dependency pbs-installer to v2026.8.25 in all dependant actions ([#1193](https://github.com/tektronix/python-package-ci-cd/pull/1193))
- chore(python-deps): update dependency cryptography to v50.0.1 in all dependant actions ([#1192](https://github.com/tektronix/python-package-ci-cd/pull/1192))
- chore(python-deps): update dependency virtualenv to v21.7.5 in all dependant actions ([#1191](https://github.com/tektronix/python-package-ci-cd/pull/1191))
- chore(python-deps): update dependency platformdirs to v4.11.4 in all dependant actions ([#1190](https://github.com/tektronix/python-package-ci-cd/pull/1190))
- chore(python-deps): update dependency filelock to v3.32.4 in all dependant actions ([#1188](https://github.com/tektronix/python-package-ci-cd/pull/1188))
- chore(python-deps): update dependency dulwich to v1.2.13 in all dependant actions ([#1189](https://github.com/tektronix/python-package-ci-cd/pull/1189))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v24 in all dependant reusable workflows ([#1185](https://github.com/tektronix/python-package-ci-cd/pull/1185))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.8 in all dependant reusable workflows ([#1184](https://github.com/tektronix/python-package-ci-cd/pull/1184))
- chore(python-deps): update dependency pygments to v2.21.0 in all dependant actions ([#1181](https://github.com/tektronix/python-package-ci-cd/pull/1181))
- chore(python-deps): update dependency idna to v3.19 in all dependant actions ([#1182](https://github.com/tektronix/python-package-ci-cd/pull/1182))
- chore(python-deps): update dependency fastjsonschema to v2.22.2 in all dependant actions ([#1180](https://github.com/tektronix/python-package-ci-cd/pull/1180))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v23 in all dependant reusable workflows ([#1179](https://github.com/tektronix/python-package-ci-cd/pull/1179))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v22 in all dependant reusable workflows ([#1178](https://github.com/tektronix/python-package-ci-cd/pull/1178))
- chore(python-deps): update dependency charset-normalizer to v3.5.1 in all dependant actions ([#1177](https://github.com/tektronix/python-package-ci-cd/pull/1177))
- chore(python-deps): update dependency pbs-installer to v2026.8.14 in all dependant actions ([#1176](https://github.com/tektronix/python-package-ci-cd/pull/1176))
- chore(python-deps): update dependency filelock to v3.32.3 in all dependant actions ([#1174](https://github.com/tektronix/python-package-ci-cd/pull/1174))
- chore(python-deps): update dependency platformdirs to v4.11.3 in all dependant actions ([#1175](https://github.com/tektronix/python-package-ci-cd/pull/1175))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.7 in all dependant reusable workflows ([#1173](https://github.com/tektronix/python-package-ci-cd/pull/1173))
- chore(python-deps): update dependency typing-inspection to v0.4.4 in all dependant actions ([#1170](https://github.com/tektronix/python-package-ci-cd/pull/1170))
- chore(python-deps): update dependency pre-commit to v4.6.2 for actions/update_development_dependencies and dev ([#1168](https://github.com/tektronix/python-package-ci-cd/pull/1168))
- chore(python-deps): update dependency charset-normalizer to v3.5.0 in all dependant actions ([#1171](https://github.com/tektronix/python-package-ci-cd/pull/1171))
- chore(python-deps): update dependency virtualenv to v21.7.4 in all dependant actions ([#1169](https://github.com/tektronix/python-package-ci-cd/pull/1169))
- chore(python-deps): update dependency platformdirs to v4.11.2 in all dependant actions ([#1167](https://github.com/tektronix/python-package-ci-cd/pull/1167))
- chore(python-deps): update dependency typing-inspection to v0.4.3 in all dependant actions ([#1166](https://github.com/tektronix/python-package-ci-cd/pull/1166))
- chore(python-deps): update dependency pylint to v4.0.7 for dev ([#1165](https://github.com/tektronix/python-package-ci-cd/pull/1165))
- chore(python-deps): update dependency setuptools to v84 in all dependant actions ([#1164](https://github.com/tektronix/python-package-ci-cd/pull/1164))
- chore(python-deps): update dependency virtualenv to v21.7.3 in all dependant actions ([#1163](https://github.com/tektronix/python-package-ci-cd/pull/1163))
- chore(python-deps): update dependency platformdirs to v4.11.1 in all dependant actions ([#1161](https://github.com/tektronix/python-package-ci-cd/pull/1161))
- chore(python-deps): update dependency pbs-installer to v2026.8.7 in all dependant actions ([#1160](https://github.com/tektronix/python-package-ci-cd/pull/1160))
- chore(python-deps): update dependency virtualenv to v21.7.2 in all dependant actions ([#1162](https://github.com/tektronix/python-package-ci-cd/pull/1162))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v4.2.2 in all dependant reusable workflows ([#1159](https://github.com/tektronix/python-package-ci-cd/pull/1159))
- chore(python-deps): update dependency soupsieve to v2.9.2 in all dependant actions ([#1158](https://github.com/tektronix/python-package-ci-cd/pull/1158))
- chore(python-deps): update dependency pbs-installer to v2026.8.5 in all dependant actions ([#1157](https://github.com/tektronix/python-package-ci-cd/pull/1157))
- chore(python-deps): update dependency packaging to v26.3 in all dependant actions ([#1155](https://github.com/tektronix/python-package-ci-cd/pull/1155))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.6 in all dependant reusable workflows ([#1154](https://github.com/tektronix/python-package-ci-cd/pull/1154))
- chore(python-deps): update dependency cffi to v2.1.1 in all dependant actions ([#1153](https://github.com/tektronix/python-package-ci-cd/pull/1153))
- chore(python-deps): update dependency typer to v0.27.1 in all dependant actions ([#1152](https://github.com/tektronix/python-package-ci-cd/pull/1152))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.5 in all dependant reusable workflows ([#1151](https://github.com/tektronix/python-package-ci-cd/pull/1151))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v3 in all dependant reusable workflows ([#1148](https://github.com/tektronix/python-package-ci-cd/pull/1148))
- chore(python-deps): update dependency fastjsonschema to v2.22.1 in all dependant actions ([#1142](https://github.com/tektronix/python-package-ci-cd/pull/1142))
- chore(python-deps): update dependency virtualenv to v21.7.1 in all dependant actions ([#1150](https://github.com/tektronix/python-package-ci-cd/pull/1150))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.4 in all dependant reusable workflows ([#1149](https://github.com/tektronix/python-package-ci-cd/pull/1149))
- chore(python-deps): update dependency cryptography to v50 [security] ([#1147](https://github.com/tektronix/python-package-ci-cd/pull/1147))
- chore(python-deps): update dependency annotated-types to v0.8.0 in all dependant actions ([#1141](https://github.com/tektronix/python-package-ci-cd/pull/1141))
- chore(python-deps): update dependency filelock to v3.32.2 in all dependant actions ([#1146](https://github.com/tektronix/python-package-ci-cd/pull/1146))
- chore(gh-actions-deps): update pypa/gh-action-pypi-publish action to v1.14.2 in all dependant reusable workflows ([#1145](https://github.com/tektronix/python-package-ci-cd/pull/1145))
- chore(python-deps): update dependency pbs-installer to v2026.7.28 in all dependant actions ([#1143](https://github.com/tektronix/python-package-ci-cd/pull/1143))
- chore(gh-actions-deps): update actions/setup-python action to v7 in all dependant reusable workflows ([#1128](https://github.com/tektronix/python-package-ci-cd/pull/1128))
- chore(python-deps): update dependency filelock to v3.32.0 in all dependant actions ([#1132](https://github.com/tektronix/python-package-ci-cd/pull/1132))
- chore(python-deps): update dependency platformdirs to v4.11.0 in all dependant actions ([#1133](https://github.com/tektronix/python-package-ci-cd/pull/1133))
- chore(python-deps): update dependency virtualenv to v21.7.0 in all dependant actions ([#1134](https://github.com/tektronix/python-package-ci-cd/pull/1134))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.3 in all dependant reusable workflows ([#1139](https://github.com/tektronix/python-package-ci-cd/pull/1139))
- chore(python-deps): update dependency certifi to v2026.7.22 in all dependant actions ([#1138](https://github.com/tektronix/python-package-ci-cd/pull/1138))
- chore(python-deps): update dependency pre-commit to v4.6.1 for actions/update_development_dependencies and dev ([#1137](https://github.com/tektronix/python-package-ci-cd/pull/1137))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.2 in all dependant reusable workflows ([#1135](https://github.com/tektronix/python-package-ci-cd/pull/1135))
- chore(python-deps): update dependency soupsieve to v2.9.1 in all dependant actions ([#1136](https://github.com/tektronix/python-package-ci-cd/pull/1136))
- chore(python-deps): update dependency filelock to v3.31.2 in all dependant actions ([#1131](https://github.com/tektronix/python-package-ci-cd/pull/1131))
- chore(gh-actions-deps): update actions/checkout action to v7.0.1 in dev workflows ([#1130](https://github.com/tektronix/python-package-ci-cd/pull/1130))
- chore(gh-actions-deps): update actions/checkout action to v7.0.1 in all dependant reusable workflows ([#1129](https://github.com/tektronix/python-package-ci-cd/pull/1129))
- chore(python-deps): update dependency filelock to v3.31.1 in all dependant actions ([#1127](https://github.com/tektronix/python-package-ci-cd/pull/1127))
- chore(python-deps): update dependency soupsieve to v2.9 in all dependant actions ([#1124](https://github.com/tektronix/python-package-ci-cd/pull/1124))
- chore(python-deps): update dependency dulwich to v1.2.12 in all dependant actions ([#1126](https://github.com/tektronix/python-package-ci-cd/pull/1126))
- chore(gh-actions-deps): update pypa/gh-action-pypi-publish action to v1.14.1 in all dependant reusable workflows ([#1125](https://github.com/tektronix/python-package-ci-cd/pull/1125))
- chore(python-deps): update dependency pbs-installer to v2026.7.18 in all dependant actions ([#1123](https://github.com/tektronix/python-package-ci-cd/pull/1123))
- chore(python-deps): update dependency filelock to v3.31.0 in all dependant actions ([#1122](https://github.com/tektronix/python-package-ci-cd/pull/1122))
- chore(python-deps): update dependency platformdirs to v4.10.1 in all dependant actions ([#1121](https://github.com/tektronix/python-package-ci-cd/pull/1121))
- chore(python-deps): update dependency filelock to v3.30.3 in all dependant actions ([#1120](https://github.com/tektronix/python-package-ci-cd/pull/1120))
- chore(python-deps): update dependency typer to v0.27.0 in all dependant actions ([#1114](https://github.com/tektronix/python-package-ci-cd/pull/1114))
- chore(gh-actions-deps): update actions/setup-node action to v7 in all dependant reusable workflows ([#1112](https://github.com/tektronix/python-package-ci-cd/pull/1112))
- chore(python-deps): update dependency tomlkit to v0.15.1 in all dependant actions ([#1119](https://github.com/tektronix/python-package-ci-cd/pull/1119))
- chore(python-deps): update dependency dulwich to v1.2.11 in all dependant actions ([#1117](https://github.com/tektronix/python-package-ci-cd/pull/1117))
- chore(python-deps): update dependency filelock to v3.30.2 in all dependant actions ([#1118](https://github.com/tektronix/python-package-ci-cd/pull/1118))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.1 in all dependant reusable workflows ([#1116](https://github.com/tektronix/python-package-ci-cd/pull/1116))
- chore(python-deps): update dependency filelock to v3.30.1 in all dependant actions ([#1115](https://github.com/tektronix/python-package-ci-cd/pull/1115))
- chore(python-deps): update dependency jaraco-functools to v4.6.0 in all dependant actions ([#1111](https://github.com/tektronix/python-package-ci-cd/pull/1111))
- chore(python-deps): update dependency anyio to v4.14.2 in all dependant actions ([#1109](https://github.com/tektronix/python-package-ci-cd/pull/1109))
- chore(python-deps): update dependency virtualenv to v21.6.1 in all dependant actions ([#1108](https://github.com/tektronix/python-package-ci-cd/pull/1108))
- chore(python-deps): update dependency build to v1.5.1 in all dependant actions ([#1107](https://github.com/tektronix/python-package-ci-cd/pull/1107))
- chore(python-deps): update dependency setuptools to v83 in all dependant actions ([#1095](https://github.com/tektronix/python-package-ci-cd/pull/1095))
- chore(python-deps): update dependency virtualenv to v21.6.0 in all dependant actions ([#1102](https://github.com/tektronix/python-package-ci-cd/pull/1102))
- chore(python-deps): update dependency cffi to v2.1.0 in all dependant actions ([#1101](https://github.com/tektronix/python-package-ci-cd/pull/1101))
- chore(gh-actions-deps): update github/codeql-action action to v4.37.0 in all dependant reusable workflows ([#1105](https://github.com/tektronix/python-package-ci-cd/pull/1105))
- chore(python-deps): update dependency filelock to v3.29.7 in all dependant actions ([#1104](https://github.com/tektronix/python-package-ci-cd/pull/1104))
- chore(python-deps): update dependency charset-normalizer to v3.4.9 in all dependant actions ([#1103](https://github.com/tektronix/python-package-ci-cd/pull/1103))
- chore(python-deps): update dependency dulwich to v1.2.10 in all dependant actions ([#1099](https://github.com/tektronix/python-package-ci-cd/pull/1099))
- chore(python-deps): update dependency filelock to v3.29.6 in all dependant actions ([#1100](https://github.com/tektronix/python-package-ci-cd/pull/1100))
- chore(python-deps): update dependency dulwich to v1.2.9 in all dependant actions ([#1098](https://github.com/tektronix/python-package-ci-cd/pull/1098))
- chore(python-deps): update dependency virtualenv to v21.5.2 in all dependant actions ([#1097](https://github.com/tektronix/python-package-ci-cd/pull/1097))
- chore(python-deps): update dependency dulwich to v1.2.8 in all dependant actions ([#1096](https://github.com/tektronix/python-package-ci-cd/pull/1096))
- chore(gh-actions-deps): update marocchino/sticky-pull-request-comment action to v3.0.5 in all dependant reusable workflows ([#1094](https://github.com/tektronix/python-package-ci-cd/pull/1094))
- chore(python-deps): update dependency filelock to v3.29.5 in all dependant actions ([#1092](https://github.com/tektronix/python-package-ci-cd/pull/1092))
- chore(python-deps): update dependency pymdown-extensions to v11 for docs ([#1091](https://github.com/tektronix/python-package-ci-cd/pull/1091))
- chore(python-deps): update dependency typing-extensions to v4.16.0 in all dependant actions ([#1090](https://github.com/tektronix/python-package-ci-cd/pull/1090))
- chore(python-deps): update dependency cryptography to v49 in all dependant actions ([#1071](https://github.com/tektronix/python-package-ci-cd/pull/1071))
- chore(gh-actions-deps): update actions/checkout action to v7 in all dependant reusable workflows ([#1086](https://github.com/tektronix/python-package-ci-cd/pull/1086))
- chore(gh-actions-deps): update actions/checkout action to v7 in dev workflows ([#1088](https://github.com/tektronix/python-package-ci-cd/pull/1088))
- chore(gh-actions-deps): update github/codeql-action action to v4.36.3 in all dependant reusable workflows ([#1089](https://github.com/tektronix/python-package-ci-cd/pull/1089))
- chore(python-deps): update dependency anyio to v4.14.1 in all dependant actions ([#1082](https://github.com/tektronix/python-package-ci-cd/pull/1082))
- chore(gh-actions-deps): update actions/setup-python action to v6.3.0 in all dependant reusable workflows ([#1081](https://github.com/tektronix/python-package-ci-cd/pull/1081))
- chore(gh-actions-deps): update stefanzweifel/git-auto-commit-action action to v7.2.0 in all dependant reusable workflows ([#1083](https://github.com/tektronix/python-package-ci-cd/pull/1083))
- chore(python-deps): update dependency dulwich to v1.2.7 in all dependant actions ([#1087](https://github.com/tektronix/python-package-ci-cd/pull/1087))
- chore(gh-actions-deps): update actions/cache action to v6 in all dependant reusable workflows ([#1085](https://github.com/tektronix/python-package-ci-cd/pull/1085))
- chore(python-deps): update dependency certifi to v2026.6.17 in all dependant actions ([#1084](https://github.com/tektronix/python-package-ci-cd/pull/1084))
- chore(python-deps): update dependency virtualenv to v21.5.0 in all dependant actions ([#1073](https://github.com/tektronix/python-package-ci-cd/pull/1073))
- chore(python-deps): update dependency pylint to v4.0.6 for dev ([#1074](https://github.com/tektronix/python-package-ci-cd/pull/1074))
- chore(python-deps): update dependency pyright to v1.1.411 for dev ([#1078](https://github.com/tektronix/python-package-ci-cd/pull/1078))
- chore(python-deps): update dependency filelock to v3.29.4 in all dependant actions ([#1072](https://github.com/tektronix/python-package-ci-cd/pull/1072))
- chore(python-deps): update dependency typer to v0.26.8 in all dependant actions ([#1079](https://github.com/tektronix/python-package-ci-cd/pull/1079))
- chore(python-deps): update dependency click to v8.4.2 in all dependant actions ([#1077](https://github.com/tektronix/python-package-ci-cd/pull/1077))
- chore(python-deps): update dependency distlib to v0.4.3 in all dependant actions ([#1070](https://github.com/tektronix/python-package-ci-cd/pull/1070))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v4.1.1 in all dependant reusable workflows ([#1076](https://github.com/tektronix/python-package-ci-cd/pull/1076))
- chore(python-deps): update dependency msgpack to v1.2.1 [security] ([#1075](https://github.com/tektronix/python-package-ci-cd/pull/1075))

### Added

- Opt-in `production-dependency-groups` input on the `sbom-scan` reusable workflow. When set to a
    comma-separated list of Poetry dependency groups, only vulnerabilities in those groups fail the
    build and appear in the uploaded SARIF; vulnerabilities found only in other groups are reported as
    workflow warnings. When empty (the default), every vulnerability fails the build as before.

### Changed

- Bumped dependency versions.

### Security

- Avoid script injection in the `sbom-scan` reusable workflow by passing
    `pre-install-python-packages` through an environment variable and expanding it as a quoted bash
    array when calling `pip install`.

---

## v1.9.6 (2026-07-02)

### Merged Pull Requests

- chore(python-deps): update dependency pbs-installer to v2026.6.10 in all dependant actions ([#1069](https://github.com/tektronix/python-package-ci-cd/pull/1069))
- chore(python-deps): update dependency virtualenv to v21.4.3 in all dependant actions ([#1068](https://github.com/tektronix/python-package-ci-cd/pull/1068))
- chore(python-deps): update dependency msgpack to v1.2.0 in all dependant actions ([#1067](https://github.com/tektronix/python-package-ci-cd/pull/1067))
- chore(gh-actions-deps): update codecov/codecov-action action to v7 in all dependant reusable workflows ([#1062](https://github.com/tektronix/python-package-ci-cd/pull/1062))
- chore(python-deps): update dependency beautifulsoup4 to v4.15.0 in all dependant actions ([#1063](https://github.com/tektronix/python-package-ci-cd/pull/1063))
- chore(python-deps): update dependency filelock to v3.29.3 in all dependant actions ([#1066](https://github.com/tektronix/python-package-ci-cd/pull/1066))
- chore(python-deps): update dependency cryptography to v48.0.1 in all dependant actions ([#1065](https://github.com/tektronix/python-package-ci-cd/pull/1065))
- chore(python-deps): update dependency distlib to v0.4.2 in all dependant actions ([#1064](https://github.com/tektronix/python-package-ci-cd/pull/1064))
- chore(renovate): refine dependency matching to exclude Python ([#1061](https://github.com/tektronix/python-package-ci-cd/pull/1061))
- chore(python-deps): update dependency pbs-installer to v2026.6.2 in all dependant actions ([#1059](https://github.com/tektronix/python-package-ci-cd/pull/1059))
- chore(renovate): add pbs-installer to package name matching for updates ([#1058](https://github.com/tektronix/python-package-ci-cd/pull/1058))
- chore(python-deps): update dependency idna to v3.18 in all dependant actions ([#1056](https://github.com/tektronix/python-package-ci-cd/pull/1056))
- chore(python-deps): update dependency trove-classifiers to v2026.6.1.19 in all dependant actions ([#1047](https://github.com/tektronix/python-package-ci-cd/pull/1047))
- chore(python-deps): update dependency typer to v0.26.5 in all dependant actions ([#1045](https://github.com/tektronix/python-package-ci-cd/pull/1045))
- chore(python-deps): update dependency distlib to v0.4.1 in all dependant actions ([#1049](https://github.com/tektronix/python-package-ci-cd/pull/1049))
- chore(gh-actions-deps): update github/codeql-action action to v4.36.2 in all dependant reusable workflows ([#1055](https://github.com/tektronix/python-package-ci-cd/pull/1055))
- chore(python-deps): update dependency filelock to v3.29.1 in all dependant actions ([#1054](https://github.com/tektronix/python-package-ci-cd/pull/1054))
- chore(python-deps): update dependency pyright to v1.1.410 for dev ([#1046](https://github.com/tektronix/python-package-ci-cd/pull/1046))
- chore(gh-actions-deps): update dev workflow dependencies to v6.0.3 ([#1053](https://github.com/tektronix/python-package-ci-cd/pull/1053))
- chore(gh-actions-deps): update github/codeql-action action to v4.36.1 in all dependant reusable workflows ([#1048](https://github.com/tektronix/python-package-ci-cd/pull/1048))
- chore(gh-actions-deps): update actions/checkout action to v6.0.3 in all dependant reusable workflows ([#1050](https://github.com/tektronix/python-package-ci-cd/pull/1050))
- chore(gh-actions-deps): update codecov/codecov-action action to v6.0.2 in all dependant reusable workflows ([#1052](https://github.com/tektronix/python-package-ci-cd/pull/1052))
- chore(python-deps): update dependency virtualenv to v21.4.2 in all dependant actions ([#1044](https://github.com/tektronix/python-package-ci-cd/pull/1044))
- chore(python-deps): update dependency dulwich to v1.2.6 in all dependant actions ([#1043](https://github.com/tektronix/python-package-ci-cd/pull/1043))
- chore(python-deps): update dependency typer to v0.26.4 in all dependant actions ([#1042](https://github.com/tektronix/python-package-ci-cd/pull/1042))

### Changed

- Bumped dependency versions.

---

## v1.9.5 (2026-06-04)

### Merged Pull Requests

- chore(python-deps): update dependency virtualenv to v21.4.1 in all dependant actions ([#1035](https://github.com/tektronix/python-package-ci-cd/pull/1035))
- chore(python-deps): update dependency platformdirs to v4.10.0 in all dependant actions ([#1036](https://github.com/tektronix/python-package-ci-cd/pull/1036))
- chore(python-deps): update dependency typer to v0.26.3 in all dependant actions ([#1041](https://github.com/tektronix/python-package-ci-cd/pull/1041))
- chore(python-deps): update dependency idna to v3.17 in all dependant actions ([#1037](https://github.com/tektronix/python-package-ci-cd/pull/1037))
- chore(pre-commit-deps): pre-commit autoupdate ([#982](https://github.com/tektronix/python-package-ci-cd/pull/982))
- chore(python-deps): update dependency typer to v0.26.2 in all dependant actions ([#1033](https://github.com/tektronix/python-package-ci-cd/pull/1033))
- chore(python-deps): update dependency typer to v0.26.1 in all dependant actions ([#1031](https://github.com/tektronix/python-package-ci-cd/pull/1031))
- chore(python-deps): update dependency more-itertools to v11.1.0 in all dependant actions ([#1025](https://github.com/tektronix/python-package-ci-cd/pull/1025))
- chore(python-deps): update dependency idna to v3.16 in all dependant actions ([#1021](https://github.com/tektronix/python-package-ci-cd/pull/1021))
- chore(gh-actions-deps): update github/codeql-action action to v4.36.0 in all dependant reusable workflows ([#1024](https://github.com/tektronix/python-package-ci-cd/pull/1024))
- chore(python-deps): update dependency click to v8.4.1 in all dependant actions ([#1022](https://github.com/tektronix/python-package-ci-cd/pull/1022))
- chore(python-deps): update dependency trove-classifiers to v2026.5.22.10 in all dependant actions ([#1023](https://github.com/tektronix/python-package-ci-cd/pull/1023))
- chore(python-deps): update dependency soupsieve to v2.8.4 in all dependant actions ([#1029](https://github.com/tektronix/python-package-ci-cd/pull/1029))
- fix: add safety dependency with version pin to allow all pre-commit hooks to execute properly and prevent crashes in poetry ([#1030](https://github.com/tektronix/python-package-ci-cd/pull/1030))
- chore(python-deps): update dependency trove-classifiers to v2026.5.20.19 in all dependant actions ([#1020](https://github.com/tektronix/python-package-ci-cd/pull/1020))
- chore(python-deps): update dependency trove-classifiers to v2026.5.20.13 in all dependant actions ([#1019](https://github.com/tektronix/python-package-ci-cd/pull/1019))
- chore(python-deps): update dependency certifi to v2026.5.20 in all dependant actions ([#1018](https://github.com/tektronix/python-package-ci-cd/pull/1018))
- chore(gh-actions-deps): update codecov/codecov-action action to v6.0.1 in all dependant reusable workflows ([#1017](https://github.com/tektronix/python-package-ci-cd/pull/1017))
- chore(python-deps): update dependency click to v8.4.0 in all dependant actions ([#1016](https://github.com/tektronix/python-package-ci-cd/pull/1016))
- chore(python-deps): update dependency jaraco-functools to v4.5.0 in all dependant actions ([#1015](https://github.com/tektronix/python-package-ci-cd/pull/1015))
- chore(gh-actions-deps): update github/codeql-action action to v4.35.5 in all dependant reusable workflows ([#1014](https://github.com/tektronix/python-package-ci-cd/pull/1014))
- chore(python-deps): update dependency requests to v2.34.2 in all dependant actions ([#1013](https://github.com/tektronix/python-package-ci-cd/pull/1013))
- chore(python-deps): update dependency requests to v2.34.1 in all dependant actions ([#1007](https://github.com/tektronix/python-package-ci-cd/pull/1007))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v2.18.0 in all dependant reusable workflows ([#1005](https://github.com/tektronix/python-package-ci-cd/pull/1005))
- chore(python-deps): update dependency virtualenv to v21.3.3 in all dependant actions ([#1012](https://github.com/tektronix/python-package-ci-cd/pull/1012))
- chore(python-deps): update dependency idna to v3.15 in all dependant actions ([#1010](https://github.com/tektronix/python-package-ci-cd/pull/1010))
- chore(python-deps): update dependency virtualenv to v21.3.2 in all dependant actions ([#1009](https://github.com/tektronix/python-package-ci-cd/pull/1009))
- chore(python-deps): update dependency pbs-installer to v2026.5.10 in all dependant actions ([#1008](https://github.com/tektronix/python-package-ci-cd/pull/1008))
- chore(python-deps): update dependency installer to v1.0.1 in all dependant actions ([#1006](https://github.com/tektronix/python-package-ci-cd/pull/1006))
- chore(python-deps): update dependency idna to v3.14 in all dependant actions ([#1004](https://github.com/tektronix/python-package-ci-cd/pull/1004))
- chore(python-deps): update dependency tomlkit to v0.15.0 in all dependant actions ([#1003](https://github.com/tektronix/python-package-ci-cd/pull/1003))
- chore(python-deps): update dependency poetry to v2.4.1 in all dependant actions ([#1002](https://github.com/tektronix/python-package-ci-cd/pull/1002))
- chore(gh-actions-deps): update actions/dependency-review-action action to v5 in dev workflows ([#1000](https://github.com/tektronix/python-package-ci-cd/pull/1000))
- chore(gh-actions-deps): update github/codeql-action action to v4.35.4 in all dependant reusable workflows ([#998](https://github.com/tektronix/python-package-ci-cd/pull/998))
- chore(python-deps): update dependency pbs-installer to v2026.5.8 in all dependant actions ([#1001](https://github.com/tektronix/python-package-ci-cd/pull/1001))
- chore(python-deps): update dependency trove-classifiers to v2026.5.7.17 in all dependant actions ([#999](https://github.com/tektronix/python-package-ci-cd/pull/999))
- chore(python-deps): update dependency markdown-it-py to v4.2.0 in all dependant actions ([#996](https://github.com/tektronix/python-package-ci-cd/pull/996))
- chore(python-deps): update dependency urllib3 to v2.7.0 [security] ([#994](https://github.com/tektronix/python-package-ci-cd/pull/994))
- chore(python-deps): update pydantic dependencies in all dependant actions ([#995](https://github.com/tektronix/python-package-ci-cd/pull/995))
- chore(python-deps): update dependency cryptography to v48 in all dependant actions ([#991](https://github.com/tektronix/python-package-ci-cd/pull/991))
- chore(python-deps): update dependency pbs-installer to v2026.5.4 in all dependant actions ([#993](https://github.com/tektronix/python-package-ci-cd/pull/993))
- chore(python-deps): update dependency virtualenv to v21.3.1 in all dependant actions ([#992](https://github.com/tektronix/python-package-ci-cd/pull/992))
- chore(python-deps): update poetry dependencies in all dependant actions ([#988](https://github.com/tektronix/python-package-ci-cd/pull/988))
- chore(python-deps): include findpython and installer in poetry dependencies grouping ([#989](https://github.com/tektronix/python-package-ci-cd/pull/989))
- chore(gh-actions-deps): update phoenix-actions/test-reporting action to v16 in all dependant reusable workflows ([#987](https://github.com/tektronix/python-package-ci-cd/pull/987))
- chore(python-deps): update dependency virtualenv to v21.3.0 in all dependant actions ([#979](https://github.com/tektronix/python-package-ci-cd/pull/979))
- chore(gh-actions-deps): update github/codeql-action action to v4.35.3 in all dependant reusable workflows ([#986](https://github.com/tektronix/python-package-ci-cd/pull/986))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v21 in all dependant reusable workflows ([#981](https://github.com/tektronix/python-package-ci-cd/pull/981))
- chore(python-deps): update dependency build to v1.5.0 in all dependant actions ([#983](https://github.com/tektronix/python-package-ci-cd/pull/983))
- chore(python-deps): update dependency typer to v0.25.1 in all dependant actions ([#985](https://github.com/tektronix/python-package-ci-cd/pull/985))

### Changed

- Bumped dependency versions.

---

## v1.9.4 (2026-05-04)

### Merged Pull Requests

- chore(python-deps): update dependency trove-classifiers to v2026.4.28.13 in all dependant actions ([#980](https://github.com/tektronix/python-package-ci-cd/pull/980))
- chore(python-deps): update dependency typer to v0.25.0 in all dependant actions ([#978](https://github.com/tektronix/python-package-ci-cd/pull/978))
- chore(python-deps): update dependency cryptography to v47 in all dependant actions ([#976](https://github.com/tektronix/python-package-ci-cd/pull/976))
- chore(python-deps): update dependency packaging to v26.2 in all dependant actions ([#975](https://github.com/tektronix/python-package-ci-cd/pull/975))
- fix: improve PR number resolution logic with enhanced matching criteria ([#977](https://github.com/tektronix/python-package-ci-cd/pull/977))

### Changed

- Bumped dependency versions.

---

## v1.9.3 (2026-04-28)

### Merged Pull Requests

- chore(python-deps): update dependency pydantic-core to v2.42.0 in all dependant actions ([#876](https://github.com/tektronix/python-package-ci-cd/pull/876))
- chore(python-deps): update dependency typer to v0.24.2 in all dependant actions ([#968](https://github.com/tektronix/python-package-ci-cd/pull/968))
- chore(python-deps): update dependency pre-commit to v4.6.0 for actions/update_development_dependencies and dev ([#965](https://github.com/tektronix/python-package-ci-cd/pull/965))
- chore(python-deps): update dependency idna to v3.13 in all dependant actions ([#969](https://github.com/tektronix/python-package-ci-cd/pull/969))
- chore(gh-actions-deps): update actions/setup-node action to v6.4.0 in all dependant reusable workflows ([#963](https://github.com/tektronix/python-package-ci-cd/pull/963))
- chore(python-deps): update dependency pyright to v1.1.409 for dev ([#974](https://github.com/tektronix/python-package-ci-cd/pull/974))
- chore(python-deps): update dependency click to v8.3.3 in all dependant actions ([#967](https://github.com/tektronix/python-package-ci-cd/pull/967))
- chore(python-deps): update dependency build to v1.4.4 in all dependant actions ([#971](https://github.com/tektronix/python-package-ci-cd/pull/971))
- fix: enhance PR number fetching logic with improved error handling and input validation ([#972](https://github.com/tektronix/python-package-ci-cd/pull/972))
- chore(python-deps): update dependency idna to v3.12 in all dependant actions ([#964](https://github.com/tektronix/python-package-ci-cd/pull/964))
- chore(python-deps): update dependency certifi to v2026.4.22 in all dependant actions ([#966](https://github.com/tektronix/python-package-ci-cd/pull/966))
- chore(python-deps): update dependency filelock to v3.29.0 in all dependant actions ([#962](https://github.com/tektronix/python-package-ci-cd/pull/962))
- chore(gh-actions-deps): update austenstone/job-summary action to v3 in dev workflows ([#960](https://github.com/tektronix/python-package-ci-cd/pull/960))
- chore(python-deps): update dependency filelock to v3.28.0 in all dependant actions ([#956](https://github.com/tektronix/python-package-ci-cd/pull/956))
- chore(python-deps): update dependency packaging to v26.1 in all dependant actions ([#957](https://github.com/tektronix/python-package-ci-cd/pull/957))
- chore(gh-actions-deps): update actions/cache action to v5.0.5 in all dependant reusable workflows ([#954](https://github.com/tektronix/python-package-ci-cd/pull/954))
- chore(gh-actions-deps): update github/codeql-action action to v4.35.2 in all dependant reusable workflows ([#958](https://github.com/tektronix/python-package-ci-cd/pull/958))
- chore(python-deps): update dependency identify to v2.6.19 in all dependant actions ([#961](https://github.com/tektronix/python-package-ci-cd/pull/961))
- chore(python-deps): update dependency virtualenv to v21.2.4 in all dependant actions ([#955](https://github.com/tektronix/python-package-ci-cd/pull/955))
- chore(pre-commit-deps): pre-commit autoupdate ([#932](https://github.com/tektronix/python-package-ci-cd/pull/932))
- chore(python-deps): update dependency poetry to v2.3.4 in all dependant actions ([#953](https://github.com/tektronix/python-package-ci-cd/pull/953))
- chore(python-deps): update dependency rich to v15 in all dependant actions ([#952](https://github.com/tektronix/python-package-ci-cd/pull/952))
- chore(python-deps): update dependency rich to v14.3.4 in all dependant actions ([#951](https://github.com/tektronix/python-package-ci-cd/pull/951))
- chore(gh-actions-deps): update actions/upload-artifact action to v7.0.1 in all dependant reusable workflows ([#948](https://github.com/tektronix/python-package-ci-cd/pull/948))
- chore(python-deps): update dependency build to v1.4.3 in all dependant actions ([#950](https://github.com/tektronix/python-package-ci-cd/pull/950))
- chore(gh-actions-deps): update marocchino/sticky-pull-request-comment action to v3.0.4 in all dependant reusable workflows ([#949](https://github.com/tektronix/python-package-ci-cd/pull/949))
- chore(gh-actions-deps): update actions/github-script action to v9 in dev workflows ([#947](https://github.com/tektronix/python-package-ci-cd/pull/947))
- chore(gh-actions-deps): update pypa/gh-action-pypi-publish action to v1.14.0 in all dependant reusable workflows ([#941](https://github.com/tektronix/python-package-ci-cd/pull/941))
- chore(python-deps): update dependency pbs-installer to v2026.4.7 in all dependant actions ([#944](https://github.com/tektronix/python-package-ci-cd/pull/944))
- chore(python-deps): update dependency virtualenv to v21.2.1 in all dependant actions ([#946](https://github.com/tektronix/python-package-ci-cd/pull/946))
- chore(python-deps): update dependency more-itertools to v11.0.2 in all dependant actions ([#945](https://github.com/tektronix/python-package-ci-cd/pull/945))
- chore(python-deps): update dependency platformdirs to v4.9.6 in all dependant actions ([#943](https://github.com/tektronix/python-package-ci-cd/pull/943))
- chore(gh-actions-deps): update marocchino/sticky-pull-request-comment action to v3.0.3 in all dependant reusable workflows ([#939](https://github.com/tektronix/python-package-ci-cd/pull/939))
- chore(python-deps): update dependency rapidfuzz to v3.14.5 in all dependant actions ([#940](https://github.com/tektronix/python-package-ci-cd/pull/940))
- chore(python-deps): update dependency cryptography to v46.0.7 [security] ([#938](https://github.com/tektronix/python-package-ci-cd/pull/938))
- chore(python-deps): update dependency click to v8.3.2 in all dependant actions ([#937](https://github.com/tektronix/python-package-ci-cd/pull/937))
- chore(gh-actions-deps): update andstor/file-existence-action action to v3.1.0 in all dependant reusable workflows ([#934](https://github.com/tektronix/python-package-ci-cd/pull/934))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v20 in all dependant reusable workflows ([#935](https://github.com/tektronix/python-package-ci-cd/pull/935))
- chore(python-deps): update dependency more-itertools to v11 in all dependant actions ([#936](https://github.com/tektronix/python-package-ci-cd/pull/936))
- chore(python-deps): update dependency charset-normalizer to v3.4.7 in all dependant actions ([#933](https://github.com/tektronix/python-package-ci-cd/pull/933))
- feat: make SSH signing optional for release workflow ([#931](https://github.com/tektronix/python-package-ci-cd/pull/931))

### Fixed

- Fixed the `fetch_pr_number` action to properly fetch PR numbers after recent GitHub API changes.

### Changed

- Bumped dependency versions.
- Made the signing optional for the release workflow. This enables repos to use this workflow without the need for SSH signing keys if they don't require signed commits or tags.

---

## v1.9.2 (2026-04-06)

### Merged Pull Requests

- chore(python-deps): update dependency requests to v2.33.1 in all dependant actions ([#930](https://github.com/tektronix/python-package-ci-cd/pull/930))
- chore(python-deps): update dependency attrs to v26 in all dependant actions ([#927](https://github.com/tektronix/python-package-ci-cd/pull/927))
- chore(gh-actions-deps): update codecov/codecov-action action to v6 in all dependant reusable workflows ([#925](https://github.com/tektronix/python-package-ci-cd/pull/925))
- chore(python-deps): update dependency anyio to v4.13.0 in all dependant actions ([#924](https://github.com/tektronix/python-package-ci-cd/pull/924))
- chore(gh-actions-deps): update nick-fields/retry action to v4 in all dependant reusable workflows ([#926](https://github.com/tektronix/python-package-ci-cd/pull/926))
- chore(python-deps): update dependency poetry to v2.3.3 [security] ([#923](https://github.com/tektronix/python-package-ci-cd/pull/923))
- chore(gh-actions-deps): update github/codeql-action action to v4.33.0 in all dependant reusable workflows ([#908](https://github.com/tektronix/python-package-ci-cd/pull/908))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v19 in all dependant reusable workflows ([#909](https://github.com/tektronix/python-package-ci-cd/pull/909))
- chore(gh-actions-deps): update marocchino/sticky-pull-request-comment action to v3 in all dependant reusable workflows ([#903](https://github.com/tektronix/python-package-ci-cd/pull/903))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.24.0 in all dependant reusable workflows ([#920](https://github.com/tektronix/python-package-ci-cd/pull/920))
- chore(python-deps): update dependency charset-normalizer to v3.4.6 in all dependant actions ([#906](https://github.com/tektronix/python-package-ci-cd/pull/906))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v2.17.0 in all dependant reusable workflows ([#922](https://github.com/tektronix/python-package-ci-cd/pull/922))
- chore(gh-actions-deps): update anchore/scan-action action to v7.4.0 in all dependant reusable workflows ([#921](https://github.com/tektronix/python-package-ci-cd/pull/921))
- chore(python-deps): update dependency tomli to v2.4.1 for actions/create_unique_testpypi_version and docs ([#919](https://github.com/tektronix/python-package-ci-cd/pull/919))
- chore(python-deps): update dependency toml-sort to v0.24.4 for actions/update_development_dependencies ([#918](https://github.com/tektronix/python-package-ci-cd/pull/918))
- chore(python-deps): update dependency jaraco-context to v6.1.2 in all dependant actions ([#916](https://github.com/tektronix/python-package-ci-cd/pull/916))
- chore(python-deps): update dependency build to v1.4.2 in all dependant actions ([#915](https://github.com/tektronix/python-package-ci-cd/pull/915))
- chore(python-deps): update dependency pbs-installer to v2026.3.25 in all dependant actions ([#917](https://github.com/tektronix/python-package-ci-cd/pull/917))
- chore(python-deps): update dependency identify to v2.6.18 in all dependant actions ([#907](https://github.com/tektronix/python-package-ci-cd/pull/907))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.5.4 in all dependant reusable workflows ([#905](https://github.com/tektronix/python-package-ci-cd/pull/905))
- chore(gh-actions-deps): update actions/cache action to v5.0.4 in all dependant reusable workflows ([#904](https://github.com/tektronix/python-package-ci-cd/pull/904))
- chore(python-deps): update dependency filelock to v3.25.2 in all dependant actions ([#901](https://github.com/tektronix/python-package-ci-cd/pull/901))
- Dependency updates ([#914](https://github.com/tektronix/python-package-ci-cd/pull/914))
- chore(gh-actions-deps): update vimtor/action-zip action to v1.3 in all dependant reusable workflows ([#910](https://github.com/tektronix/python-package-ci-cd/pull/910))
- chore(gh-actions-deps): update actions/download-artifact action to v8.0.1 in all dependant reusable workflows ([#899](https://github.com/tektronix/python-package-ci-cd/pull/899))
- chore(python-deps): update dependency virtualenv to v21.2.0 in all dependant actions ([#897](https://github.com/tektronix/python-package-ci-cd/pull/897))
- chore(python-deps): update dependency pbs-installer to v2026.3.10 in all dependant actions ([#898](https://github.com/tektronix/python-package-ci-cd/pull/898))
- chore(python-deps): update dependency filelock to v3.25.1 in all dependant actions ([#895](https://github.com/tektronix/python-package-ci-cd/pull/895))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.23.1 in all dependant reusable workflows ([#894](https://github.com/tektronix/python-package-ci-cd/pull/894))
- chore(python-deps): update dependency setuptools to v82.0.1 in all dependant actions ([#896](https://github.com/tektronix/python-package-ci-cd/pull/896))
- chore(python-deps): update dependency jaraco-context to v6.1.1 in all dependant actions ([#893](https://github.com/tektronix/python-package-ci-cd/pull/893))
- chore(python-deps): update dependency charset-normalizer to v3.4.5 in all dependant actions ([#892](https://github.com/tektronix/python-package-ci-cd/pull/892))
- chore(python-deps): update dependency platformdirs to v4.9.4 in all dependant actions ([#891](https://github.com/tektronix/python-package-ci-cd/pull/891))
- chore(gh-actions-deps): update github/codeql-action action to v4.32.6 in all dependant reusable workflows ([#890](https://github.com/tektronix/python-package-ci-cd/pull/890))
- chore(pre-commit-deps): pre-commit autoupdate ([#889](https://github.com/tektronix/python-package-ci-cd/pull/889))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.9.0 in dev workflows ([#887](https://github.com/tektronix/python-package-ci-cd/pull/887))
- chore(gh-actions-deps): update crazy-max/ghaction-import-gpg action to v7 in all dependant reusable workflows ([#885](https://github.com/tektronix/python-package-ci-cd/pull/885))
- chore(gh-actions-deps): update actions/setup-node action to v6.3.0 in all dependant reusable workflows ([#886](https://github.com/tektronix/python-package-ci-cd/pull/886))
- chore(python-deps): update dependency pbs-installer to v2026.3.3 in all dependant actions ([#888](https://github.com/tektronix/python-package-ci-cd/pull/888))
- chore(gh-actions-deps): update github/codeql-action action to v4.32.5 in all dependant reusable workflows ([#884](https://github.com/tektronix/python-package-ci-cd/pull/884))
- chore(python-deps): update dependency identify to v2.6.17 in all dependant actions ([#883](https://github.com/tektronix/python-package-ci-cd/pull/883))
- chore(python-deps): update dependency filelock to v3.25.0 in all dependant actions ([#882](https://github.com/tektronix/python-package-ci-cd/pull/882))
- chore(python-deps): update dependency virtualenv to v21 in all dependant actions ([#880](https://github.com/tektronix/python-package-ci-cd/pull/880))
- chore(python-deps): update dependency virtualenv to v20.39.1 in all dependant actions ([#870](https://github.com/tektronix/python-package-ci-cd/pull/870))
- chore(python-deps): update dependency typer to v0.24.1 in all dependant actions ([#867](https://github.com/tektronix/python-package-ci-cd/pull/867))
- chore(python-deps): update dependency filelock to v3.21.2 in all dependant actions ([#861](https://github.com/tektronix/python-package-ci-cd/pull/861))
- chore(python-deps): update dependency platformdirs to v4.7.0 in all dependant actions ([#863](https://github.com/tektronix/python-package-ci-cd/pull/863))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.23.0 in all dependant reusable workflows ([#875](https://github.com/tektronix/python-package-ci-cd/pull/875))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v16 in all dependant reusable workflows ([#879](https://github.com/tektronix/python-package-ci-cd/pull/879))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v4 in all dependant reusable workflows ([#881](https://github.com/tektronix/python-package-ci-cd/pull/881))
- chore(gh-actions-deps): update github artifact actions in all dependant reusable workflows ([#877](https://github.com/tektronix/python-package-ci-cd/pull/877))

### Changed

- Bumped dependency versions.

---

## v1.9.1 (2026-03-04)

### Merged Pull Requests

- chore(pre-commit-deps): pre-commit autoupdate ([#858](https://github.com/tektronix/python-package-ci-cd/pull/858))
- chore(python-deps): update dependency certifi to v2026.2.25 in all dependant actions ([#878](https://github.com/tektronix/python-package-ci-cd/pull/878))
- chore(gh-actions-deps): update github/codeql-action action to v4.32.4 in all dependant reusable workflows ([#874](https://github.com/tektronix/python-package-ci-cd/pull/874))
- chore(python-deps): update dependency pylint to v4.0.5 for dev ([#873](https://github.com/tektronix/python-package-ci-cd/pull/873))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.8.3 in dev workflows ([#872](https://github.com/tektronix/python-package-ci-cd/pull/872))
- chore(python-deps): update dependency typer to v0.23.2 in all dependant actions ([#866](https://github.com/tektronix/python-package-ci-cd/pull/866))
- chore(python-deps): update dependency rich to v14.3.3 in all dependant actions ([#871](https://github.com/tektronix/python-package-ci-cd/pull/871))
- chore(gh-actions-deps): update github/codeql-action action to v4.32.3 in all dependant reusable workflows ([#865](https://github.com/tektronix/python-package-ci-cd/pull/865))
- chore(python-deps): update dependency typer to v0.23.1 in all dependant actions ([#864](https://github.com/tektronix/python-package-ci-cd/pull/864))
- chore(python-deps): update dependency pbs-installer to v2026.2.11 in all dependant actions ([#862](https://github.com/tektronix/python-package-ci-cd/pull/862))
- chore(python-deps): update dependency filelock to v3.20.4 in all dependant actions ([#860](https://github.com/tektronix/python-package-ci-cd/pull/860))
- chore(python-deps): update dependency platformdirs to v4.6.0 in all dependant actions ([#859](https://github.com/tektronix/python-package-ci-cd/pull/859))
- chore(python-deps): update dependency typer to v0.23.0 in all dependant actions ([#857](https://github.com/tektronix/python-package-ci-cd/pull/857))
- chore(python-deps): update dependency typer to v0.21.2 in all dependant actions ([#856](https://github.com/tektronix/python-package-ci-cd/pull/856))
- chore(python-deps): update dependency setuptools to v82 in all dependant actions ([#855](https://github.com/tektronix/python-package-ci-cd/pull/855))
- chore(python-deps): update dependency setuptools to v81 in all dependant actions ([#854](https://github.com/tektronix/python-package-ci-cd/pull/854))

### Changed

- Bumped dependency versions.

---

## v1.9.0 (2026-02-11)

### Merged Pull Requests

- chore: update SBOM workflow to enable pre-installing user-specified python packages ([#853](https://github.com/tektronix/python-package-ci-cd/pull/853))
- chore(python-deps): update dependency cryptography to v46.0.5 [security] ([#852](https://github.com/tektronix/python-package-ci-cd/pull/852))
- chore(gh-actions-deps): update github/codeql-action action to v4.32.2 in all dependant reusable workflows ([#851](https://github.com/tektronix/python-package-ci-cd/pull/851))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v14 in all dependant reusable workflows ([#845](https://github.com/tektronix/python-package-ci-cd/pull/845))
- chore(python-deps): update dependency pbs-installer to v2026.2.3 in all dependant actions ([#850](https://github.com/tektronix/python-package-ci-cd/pull/850))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.22.2 in all dependant reusable workflows ([#847](https://github.com/tektronix/python-package-ci-cd/pull/847))
- chore(gh-actions-deps): update github/codeql-action action to v4.32.1 in all dependant reusable workflows ([#846](https://github.com/tektronix/python-package-ci-cd/pull/846))
- chore(gh-actions-deps): update anchore/scan-action action to v7.3.2 in all dependant reusable workflows ([#848](https://github.com/tektronix/python-package-ci-cd/pull/848))
- chore(python-deps): update poetry dependencies in all dependant actions ([#844](https://github.com/tektronix/python-package-ci-cd/pull/844))
- chore(python-deps): update dependency rich to v14.3.2 in all dependant actions ([#843](https://github.com/tektronix/python-package-ci-cd/pull/843))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v13 in all dependant reusable workflows ([#842](https://github.com/tektronix/python-package-ci-cd/pull/842))
- chore(gh-actions-deps): update actions/cache action to v5.0.3 in all dependant reusable workflows ([#840](https://github.com/tektronix/python-package-ci-cd/pull/840))
- chore(python-deps): update dependency pip to v26 for dev ([#841](https://github.com/tektronix/python-package-ci-cd/pull/841))
- chore(python-deps): update dependency pbs-installer to v2026.1.27 in all dependant actions ([#839](https://github.com/tektronix/python-package-ci-cd/pull/839))
- chore(python-deps): update dependency cryptography to v46.0.4 in all dependant actions ([#837](https://github.com/tektronix/python-package-ci-cd/pull/837))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.22.1 in all dependant reusable workflows ([#835](https://github.com/tektronix/python-package-ci-cd/pull/835))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v3.2.0 in all dependant reusable workflows ([#833](https://github.com/tektronix/python-package-ci-cd/pull/833))
- chore(gh-actions-deps): update github/codeql-action action to v4.32.0 in all dependant reusable workflows ([#834](https://github.com/tektronix/python-package-ci-cd/pull/834))
- chore(gh-actions-deps): update anchore/scan-action action to v7.3.1 in all dependant reusable workflows ([#836](https://github.com/tektronix/python-package-ci-cd/pull/836))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.11 in all dependant reusable workflows ([#832](https://github.com/tektronix/python-package-ci-cd/pull/832))

### Changed

- Bumped dependency versions.
- Updated the `sbom-scan` workflow to enable users to specify specific Python packages to install when setting up the environment via the new `pre-install-python-packages` input parameter.

---

## v1.8.5 (2026-01-27)

### Merged Pull Requests

- chore(gh-actions-deps): update actions/setup-python action to v6.2.0 in all dependant reusable workflows ([#831](https://github.com/tektronix/python-package-ci-cd/pull/831))
- chore(pre-commit-deps): pre-commit autoupdate ([#800](https://github.com/tektronix/python-package-ci-cd/pull/800))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.22.0 in all dependant reusable workflows ([#828](https://github.com/tektronix/python-package-ci-cd/pull/828))
- chore(gh-actions-deps): update anchore/scan-action action to v7.3.0 in all dependant reusable workflows ([#829](https://github.com/tektronix/python-package-ci-cd/pull/829))
- Update poetry and dependencies to use Poetry v2 ([#827](https://github.com/tektronix/python-package-ci-cd/pull/827))
- chore(python-deps): update dependency soupsieve to v2.8.3 in all dependant actions ([#824](https://github.com/tektronix/python-package-ci-cd/pull/824))
- chore(python-deps): update dependency trove-classifiers to v2026 in all dependant actions ([#814](https://github.com/tektronix/python-package-ci-cd/pull/814))
- chore(python-deps): update dependency soupsieve to v2.8.2 in all dependant actions ([#823](https://github.com/tektronix/python-package-ci-cd/pull/823))
- chore(gh-actions-deps): update actions/setup-node action to v6.2.0 in all dependant reusable workflows ([#818](https://github.com/tektronix/python-package-ci-cd/pull/818))
- chore(python-deps): update dependency tomlkit to v0.14.0 in all dependant actions ([#816](https://github.com/tektronix/python-package-ci-cd/pull/816))
- chore(gh-actions-deps): update actions/checkout action to v6.0.2 in all dependant reusable workflows ([#820](https://github.com/tektronix/python-package-ci-cd/pull/820))
- chore(gh-actions-deps): update actions/checkout action to v6.0.2 in dev workflows ([#821](https://github.com/tektronix/python-package-ci-cd/pull/821))
- chore(gh-actions-deps): update actions/cache action to v5.0.2 in all dependant reusable workflows ([#819](https://github.com/tektronix/python-package-ci-cd/pull/819))
- chore(python-deps): update dependency identify to v2.6.16 in all dependant actions ([#815](https://github.com/tektronix/python-package-ci-cd/pull/815))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.10 in all dependant reusable workflows ([#813](https://github.com/tektronix/python-package-ci-cd/pull/813))
- chore(python-deps): update dependency tomli to v2.4.0 for actions/create_unique_testpypi_version and docs ([#812](https://github.com/tektronix/python-package-ci-cd/pull/812))
- chore(python-deps): update dependency virtualenv to v20.36.1 [security] ([#811](https://github.com/tektronix/python-package-ci-cd/pull/811))
- chore(python-deps): update dependency filelock to v3.20.3 [security] ([#810](https://github.com/tektronix/python-package-ci-cd/pull/810))
- chore(python-deps): update dependency build to v1.4.0 in all dependant actions ([#809](https://github.com/tektronix/python-package-ci-cd/pull/809))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.21.1 in all dependant reusable workflows ([#807](https://github.com/tektronix/python-package-ci-cd/pull/807))
- chore(gh-actions-deps): update anchore/scan-action action to v7.2.3 in all dependant reusable workflows ([#808](https://github.com/tektronix/python-package-ci-cd/pull/808))
- chore(python-deps): update dependency pyright to v1.1.408 for dev ([#806](https://github.com/tektronix/python-package-ci-cd/pull/806))
- chore(python-deps): update dependency virtualenv to v20.36.0 in all dependant actions ([#804](https://github.com/tektronix/python-package-ci-cd/pull/804))
- chore(python-deps): update dependency certifi to v2026 in all dependant actions ([#803](https://github.com/tektronix/python-package-ci-cd/pull/803))
- chore(python-deps): update dependency urllib3 to v2.6.3 [security] ([#802](https://github.com/tektronix/python-package-ci-cd/pull/802))
- chore(python-deps): update dependency filelock to v3.20.2 in all dependant actions ([#801](https://github.com/tektronix/python-package-ci-cd/pull/801))

### Changed

- Bumped dependency versions.

---

## v1.8.4 (2026-01-05)

### Merged Pull Requests

- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v12 in all dependant reusable workflows ([#799](https://github.com/tektronix/python-package-ci-cd/pull/799))
- chore(pre-commit-deps): pre-commit autoupdate ([#776](https://github.com/tektronix/python-package-ci-cd/pull/776))
- chore(python-deps): update dependency nodeenv to v1.10.0 in all dependant actions ([#796](https://github.com/tektronix/python-package-ci-cd/pull/796))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v3.1.0 in all dependant reusable workflows ([#795](https://github.com/tektronix/python-package-ci-cd/pull/795))
- chore(gh-actions-deps): update stefanzweifel/git-auto-commit-action action to v7.1.0 in all dependant reusable workflows ([#792](https://github.com/tektronix/python-package-ci-cd/pull/792))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.21.0 in all dependant reusable workflows ([#797](https://github.com/tektronix/python-package-ci-cd/pull/797))
- chore(python-deps): update dependency soupsieve to v2.8.1 in all dependant actions ([#793](https://github.com/tektronix/python-package-ci-cd/pull/793))
- chore(python-deps): update dependency yamlfix to v1.19.1 for actions/update_development_dependencies ([#794](https://github.com/tektronix/python-package-ci-cd/pull/794))
- chore(python-deps): update dependency pre-commit to v4.5.1 for actions/update_development_dependencies and dev ([#790](https://github.com/tektronix/python-package-ci-cd/pull/790))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.9 in all dependant reusable workflows ([#789](https://github.com/tektronix/python-package-ci-cd/pull/789))
- chore(gh-actions-deps): update github artifact actions in all dependant reusable workflows ([#788](https://github.com/tektronix/python-package-ci-cd/pull/788))
- chore(gh-actions-deps): update actions/cache action to v5.0.1 in all dependant reusable workflows ([#787](https://github.com/tektronix/python-package-ci-cd/pull/787))
- chore(gh-actions-deps): update actions/cache action to v5 in all dependant reusable workflows ([#785](https://github.com/tektronix/python-package-ci-cd/pull/785))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.8 in all dependant reusable workflows ([#786](https://github.com/tektronix/python-package-ci-cd/pull/786))
- chore(python-deps): update dependency filelock to v3.20.1 [security] ([#784](https://github.com/tektronix/python-package-ci-cd/pull/784))
- chore(python-deps): update dependency urllib3 to v2.6.2 in all dependant actions ([#783](https://github.com/tektronix/python-package-ci-cd/pull/783))
- chore(gh-actions-deps): update anchore/scan-action action to v7.2.2 in all dependant reusable workflows ([#781](https://github.com/tektronix/python-package-ci-cd/pull/781))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.11 in all dependant reusable workflows ([#780](https://github.com/tektronix/python-package-ci-cd/pull/780))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.5.2 in all dependant reusable workflows ([#779](https://github.com/tektronix/python-package-ci-cd/pull/779))
- chore(python-deps): update dependency urllib3 to v2.6.1 in all dependant actions ([#778](https://github.com/tektronix/python-package-ci-cd/pull/778))
- chore(python-deps): update dependency platformdirs to v4.5.1 in all dependant actions ([#777](https://github.com/tektronix/python-package-ci-cd/pull/777))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.7 in all dependant reusable workflows ([#775](https://github.com/tektronix/python-package-ci-cd/pull/775))
- chore(gh-actions-deps): update actions/setup-node action to v6.1.0 in all dependant reusable workflows ([#774](https://github.com/tektronix/python-package-ci-cd/pull/774))
- chore(gh-actions-deps): update actions/checkout action to v6.0.1 in dev workflows ([#773](https://github.com/tektronix/python-package-ci-cd/pull/773))
- chore(gh-actions-deps): update actions/checkout action to v6.0.1 in all dependant reusable workflows ([#772](https://github.com/tektronix/python-package-ci-cd/pull/772))
- chore(python-deps): update dependency trove-classifiers to v2025.12.1.14 in all dependant actions ([#771](https://github.com/tektronix/python-package-ci-cd/pull/771))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.6 in all dependant reusable workflows ([#770](https://github.com/tektronix/python-package-ci-cd/pull/770))
- chore(python-deps): update dependency urllib3 to v2.6.0 [security] ([#769](https://github.com/tektronix/python-package-ci-cd/pull/769))
- chore(python-deps): update dependency pylint to v4.0.4 for dev ([#768](https://github.com/tektronix/python-package-ci-cd/pull/768))
- chore(python-deps): update dependency beautifulsoup4 to v4.14.3 in all dependant actions ([#767](https://github.com/tektronix/python-package-ci-cd/pull/767))

### Changed

- Bumped dependency versions.

---

## v1.8.3 (2025-12-04)

### Merged Pull Requests

- chore(python-deps): update dependency mailbits to v0.2.3 in all dependant actions ([#766](https://github.com/tektronix/python-package-ci-cd/pull/766))
- chore(pre-commit-deps): pre-commit autoupdate ([#753](https://github.com/tektronix/python-package-ci-cd/pull/753))
- test: Add flaky marker to documentation link check test ([#763](https://github.com/tektronix/python-package-ci-cd/pull/763))
- chore(python-deps): update dependency pydantic to v2.12.5 in all dependant actions ([#762](https://github.com/tektronix/python-package-ci-cd/pull/762))
- chore(python-deps): update dependency secretstorage to v3.5.0 in all dependant actions ([#758](https://github.com/tektronix/python-package-ci-cd/pull/758))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.5 in all dependant reusable workflows ([#759](https://github.com/tektronix/python-package-ci-cd/pull/759))
- chore(python-deps): update dependency pre-commit to v4.5.0 for actions/update_development_dependencies and dev ([#757](https://github.com/tektronix/python-package-ci-cd/pull/757))
- chore(gh-actions-deps): update anchore/scan-action action to v7.2.1 in all dependant reusable workflows ([#760](https://github.com/tektronix/python-package-ci-cd/pull/760))
- chore(gh-actions-deps): update actions/setup-python action to v6.1.0 in all dependant reusable workflows ([#761](https://github.com/tektronix/python-package-ci-cd/pull/761))
- chore(gh-actions-deps): update actions/checkout action to v6 in all dependant reusable workflows ([#755](https://github.com/tektronix/python-package-ci-cd/pull/755))
- chore(gh-actions-deps): update anchore/scan-action action to v7.2.0 in all dependant reusable workflows ([#751](https://github.com/tektronix/python-package-ci-cd/pull/751))
- chore(python-deps): update dependency cfgv to v3.5.0 in all dependant actions ([#754](https://github.com/tektronix/python-package-ci-cd/pull/754))
- chore(gh-actions-deps): update actions/checkout action to v6 in dev workflows ([#756](https://github.com/tektronix/python-package-ci-cd/pull/756))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.4 in all dependant reusable workflows ([#752](https://github.com/tektronix/python-package-ci-cd/pull/752))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.10 in all dependant reusable workflows ([#750](https://github.com/tektronix/python-package-ci-cd/pull/750))
- chore(python-deps): update dependency click to v8.3.1 in all dependant actions ([#749](https://github.com/tektronix/python-package-ci-cd/pull/749))
- chore(python-deps): update dependency pytest to v9 for tests ([#737](https://github.com/tektronix/python-package-ci-cd/pull/737))
- chore(python-deps): update dependency trove-classifiers to v2025.11.14.15 in all dependant actions ([#748](https://github.com/tektronix/python-package-ci-cd/pull/748))
- chore(python-deps): update dependency cachecontrol to v0.14.4 in all dependant actions ([#747](https://github.com/tektronix/python-package-ci-cd/pull/747))
- chore(gh-actions-deps): update actions/checkout action to v5.0.1 in all dependant reusable workflows ([#744](https://github.com/tektronix/python-package-ci-cd/pull/744))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.3 in all dependant reusable workflows ([#746](https://github.com/tektronix/python-package-ci-cd/pull/746))
- chore(gh-actions-deps): update actions/checkout action to v5.0.1 in dev workflows ([#745](https://github.com/tektronix/python-package-ci-cd/pull/745))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.8.2 in dev workflows ([#739](https://github.com/tektronix/python-package-ci-cd/pull/739))
- chore(python-deps): update dependency pylint to v4.0.3 for dev ([#743](https://github.com/tektronix/python-package-ci-cd/pull/743))
- chore(python-deps): update dependency secretstorage to v3.4.1 in all dependant actions ([#740](https://github.com/tektronix/python-package-ci-cd/pull/740))
- chore(python-deps): update dependency certifi to v2025.11.12 in all dependant actions ([#741](https://github.com/tektronix/python-package-ci-cd/pull/741))
- chore(python-deps): update dependency pre-commit to v4.4.0 for actions/update_development_dependencies and dev ([#738](https://github.com/tektronix/python-package-ci-cd/pull/738))
- chore(python-deps): update pydantic dependencies in all dependant actions ([#736](https://github.com/tektronix/python-package-ci-cd/pull/736))
- chore(python-deps): update dependency rapidfuzz to v3.14.3 in all dependant actions ([#735](https://github.com/tektronix/python-package-ci-cd/pull/735))
- chore(python-deps): update dependency rapidfuzz to v3.14.2 in all dependant actions ([#734](https://github.com/tektronix/python-package-ci-cd/pull/734))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.2 in all dependant reusable workflows ([#733](https://github.com/tektronix/python-package-ci-cd/pull/733))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.1 in all dependant reusable workflows ([#732](https://github.com/tektronix/python-package-ci-cd/pull/732))

### Changed

- Bumped dependency versions.

---

## v1.8.2 (2025-11-03)

### Merged Pull Requests

- chore(python-deps): update dependency virtualenv to v20.35.4 in all dependant actions ([#731](https://github.com/tektronix/python-package-ci-cd/pull/731))
- chore(python-deps): update dependency pyright to v1.1.407 for dev ([#728](https://github.com/tektronix/python-package-ci-cd/pull/728))
- chore(gh-actions-deps): update github artifact actions in all dependant reusable workflows ([#730](https://github.com/tektronix/python-package-ci-cd/pull/730))
- chore(gh-actions-deps): update github/codeql-action action to v4.31.0 in all dependant reusable workflows ([#729](https://github.com/tektronix/python-package-ci-cd/pull/729))
- chore(gh-actions-deps): update anchore/scan-action action to v7.1.0 in all dependant reusable workflows ([#727](https://github.com/tektronix/python-package-ci-cd/pull/727))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.9 in all dependant reusable workflows ([#726](https://github.com/tektronix/python-package-ci-cd/pull/726))
- chore(python-deps): update dependency pylint to v4.0.2 for dev ([#725](https://github.com/tektronix/python-package-ci-cd/pull/725))
- chore(gh-actions-deps): update github/codeql-action action to v4.30.9 in all dependant reusable workflows ([#723](https://github.com/tektronix/python-package-ci-cd/pull/723))
- chore(python-deps): update dependency pydantic to v2.12.3 in all dependant actions ([#724](https://github.com/tektronix/python-package-ci-cd/pull/724))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.8 in all dependant reusable workflows ([#721](https://github.com/tektronix/python-package-ci-cd/pull/721))
- chore(gh-actions-deps): update anchore/scan-action action to v7.0.2 in all dependant reusable workflows ([#722](https://github.com/tektronix/python-package-ci-cd/pull/722))
- chore(python-deps): update dependency cryptography to v46.0.3 in all dependant actions ([#720](https://github.com/tektronix/python-package-ci-cd/pull/720))
- chore(gh-actions-deps): update anchore/scan-action action to v7.0.1 in all dependant reusable workflows ([#718](https://github.com/tektronix/python-package-ci-cd/pull/718))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.7 in all dependant reusable workflows ([#717](https://github.com/tektronix/python-package-ci-cd/pull/717))
- chore(python-deps): update dependency pylint to v4.0.1 for dev ([#716](https://github.com/tektronix/python-package-ci-cd/pull/716))
- chore(gh-actions-deps): update actions/setup-node action to v6 in all dependant reusable workflows ([#715](https://github.com/tektronix/python-package-ci-cd/pull/715))
- chore(python-deps): update dependency charset-normalizer to v3.4.4 in all dependant actions ([#714](https://github.com/tektronix/python-package-ci-cd/pull/714))
- chore(python-deps): update dependency xattr to v1.3.0 in all dependant actions ([#713](https://github.com/tektronix/python-package-ci-cd/pull/713))
- chore(python-deps): update dependency pylint to v4 for dev ([#711](https://github.com/tektronix/python-package-ci-cd/pull/711))
- chore(python-deps): update dependency yamlfix to v1.19.0 for actions/update_development_dependencies ([#712](https://github.com/tektronix/python-package-ci-cd/pull/712))
- chore(gh-actions-deps): update stefanzweifel/git-auto-commit-action action to v7 in all dependant reusable workflows ([#710](https://github.com/tektronix/python-package-ci-cd/pull/710))
- chore(python-deps): update dependency idna to v3.11 in all dependant actions ([#709](https://github.com/tektronix/python-package-ci-cd/pull/709))
- chore(python-deps): update pydantic dependencies in all dependant actions ([#676](https://github.com/tektronix/python-package-ci-cd/pull/676))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v2.14.0 in all dependant reusable workflows ([#708](https://github.com/tektronix/python-package-ci-cd/pull/708))
- chore(gh-actions-deps): update github/codeql-action action to v4 in all dependant reusable workflows ([#706](https://github.com/tektronix/python-package-ci-cd/pull/706))
- chore(python-deps): update dependency attrs to v25.4.0 in all dependant actions ([#699](https://github.com/tektronix/python-package-ci-cd/pull/699))
- chore(python-deps): update dependency tomli to v2.3.0 for actions/create_unique_testpypi_version and docs ([#703](https://github.com/tektronix/python-package-ci-cd/pull/703))
- chore(python-deps): update dependency virtualenv to v20.35.3 in all dependant actions ([#704](https://github.com/tektronix/python-package-ci-cd/pull/704))
- chore(python-deps): update dependency filelock to v3.20.0 in all dependant actions ([#701](https://github.com/tektronix/python-package-ci-cd/pull/701))
- chore(python-deps): update dependency beautifulsoup4 to v4.14.0 in all dependant actions ([#691](https://github.com/tektronix/python-package-ci-cd/pull/691))
- chore(python-deps): update dependency platformdirs to v4.5.0 in all dependant actions ([#702](https://github.com/tektronix/python-package-ci-cd/pull/702))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.8.0 in dev workflows ([#689](https://github.com/tektronix/python-package-ci-cd/pull/689))
- chore(python-deps): update dependency certifi to v2025.10.5 in all dependant actions ([#700](https://github.com/tektronix/python-package-ci-cd/pull/700))
- chore(python-deps): update dependency msgpack to v1.1.2 in all dependant actions ([#697](https://github.com/tektronix/python-package-ci-cd/pull/697))
- chore(python-deps): update dependency pyright to v1.1.406 for dev ([#694](https://github.com/tektronix/python-package-ci-cd/pull/694))
- chore(python-deps): update dependency pylint to v3.3.9 for dev ([#698](https://github.com/tektronix/python-package-ci-cd/pull/698))
- chore(gh-actions-deps): update github/codeql-action action to v3.30.8 in all dependant reusable workflows ([#688](https://github.com/tektronix/python-package-ci-cd/pull/688))
- chore(python-deps): update dependency maison to v2.0.2 in all dependant actions ([#696](https://github.com/tektronix/python-package-ci-cd/pull/696))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.7.4 in dev workflows ([#687](https://github.com/tektronix/python-package-ci-cd/pull/687))
- chore(python-deps): update dependency identify to v2.6.15 in all dependant actions ([#695](https://github.com/tektronix/python-package-ci-cd/pull/695))
- chore(python-deps): update dependency cryptography to v46.0.2 in all dependant actions ([#692](https://github.com/tektronix/python-package-ci-cd/pull/692))
- chore(pre-commit-deps): pre-commit autoupdate ([#678](https://github.com/tektronix/python-package-ci-cd/pull/678))
- chore(python-deps): update dependency pyyaml to v6.0.3 in all dependant actions ([#685](https://github.com/tektronix/python-package-ci-cd/pull/685))
- chore(python-version): update python:3.13-slim docker digest to 3a6ead7 in all dependant actions ([#684](https://github.com/tektronix/python-package-ci-cd/pull/684))
- chore(gh-actions-deps): update github/codeql-action action to v3.30.4 in all dependant reusable workflows ([#683](https://github.com/tektronix/python-package-ci-cd/pull/683))
- chore(python-version): update python:3.13-slim docker digest to 6cbc435 in all dependant actions ([#682](https://github.com/tektronix/python-package-ci-cd/pull/682))
- chore(gh-actions-deps): update actions/cache action to v4.3.0 in all dependant reusable workflows ([#680](https://github.com/tektronix/python-package-ci-cd/pull/680))
- chore(python-deps): update dependency click to v8.3.0 in all dependant actions ([#679](https://github.com/tektronix/python-package-ci-cd/pull/679))
- chore(gh-actions-deps): update anchore/scan-action action to v7 in all dependant reusable workflows ([#677](https://github.com/tektronix/python-package-ci-cd/pull/677))
- chore(gh-actions-deps): update dev workflow dependencies ([#626](https://github.com/tektronix/python-package-ci-cd/pull/626))
- chore: Add grouping for GitHub runners updates in Renovate configuration ([#671](https://github.com/tektronix/python-package-ci-cd/pull/671))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.6 in all dependant reusable workflows ([#670](https://github.com/tektronix/python-package-ci-cd/pull/670))

### Changed

- Bumped dependency versions.

---

## v1.8.1 (2025-09-17)

### Merged Pull Requests

- chore(gh-actions-deps): update pypa/gh-action-pypi-publish action to v1.13.0 in all dependant reusable workflows ([#668](https://github.com/tektronix/python-package-ci-cd/pull/668))
- chore(python-deps): update dependency cryptography to v46 in all dependant actions ([#667](https://github.com/tektronix/python-package-ci-cd/pull/667))
- chore(python-deps): update dependency pytest-cov to v7 for tests ([#665](https://github.com/tektronix/python-package-ci-cd/pull/665))
- chore(python-deps): update dependency cffi to v2 in all dependant actions ([#661](https://github.com/tektronix/python-package-ci-cd/pull/661))
- chore(python-deps): update dependency trove-classifiers to v2025.9.11.17 in all dependant actions ([#666](https://github.com/tektronix/python-package-ci-cd/pull/666))
- chore(python-deps): update dependency secretstorage to v3.4.0 in all dependant actions ([#660](https://github.com/tektronix/python-package-ci-cd/pull/660))
- chore(python-deps): update dependency pycparser to v2.23 in all dependant actions ([#659](https://github.com/tektronix/python-package-ci-cd/pull/659))
- chore(pre-commit-deps): pre-commit autoupdate ([#618](https://github.com/tektronix/python-package-ci-cd/pull/618))
- chore(gh-actions-deps): update github/codeql-action action to v3.30.3 in all dependant reusable workflows ([#664](https://github.com/tektronix/python-package-ci-cd/pull/664))
- chore(python-deps): update dependency yamlfix to v1.18.0 for actions/update_development_dependencies ([#654](https://github.com/tektronix/python-package-ci-cd/pull/654))
- chore(python-deps): update dependency toml-sort to v0.24.3 for actions/update_development_dependencies ([#662](https://github.com/tektronix/python-package-ci-cd/pull/662))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.5.1 in all dependant reusable workflows ([#652](https://github.com/tektronix/python-package-ci-cd/pull/652))
- chore(python-version): update python:3.13-slim docker digest to 58c30f5 in all dependant actions ([#651](https://github.com/tektronix/python-package-ci-cd/pull/651))
- chore(gh-actions-deps): update github/codeql-action action to v3.30.2 in all dependant reusable workflows ([#658](https://github.com/tektronix/python-package-ci-cd/pull/658))
- chore(python-deps): update dependency trove-classifiers to v2025.9.9.12 in all dependant actions ([#657](https://github.com/tektronix/python-package-ci-cd/pull/657))
- chore(python-deps): update dependency rapidfuzz to v3.14.1 in all dependant actions ([#656](https://github.com/tektronix/python-package-ci-cd/pull/656))
- chore(gh-actions-deps): update github/codeql-action action to v3.30.1 in all dependant reusable workflows ([#653](https://github.com/tektronix/python-package-ci-cd/pull/653))
- chore(python-deps): update dependency identify to v2.6.14 in all dependant actions ([#655](https://github.com/tektronix/python-package-ci-cd/pull/655))
- chore(gh-actions-deps): update actions/setup-python action to v6 in all dependant reusable workflows ([#648](https://github.com/tektronix/python-package-ci-cd/pull/648))
- chore(python-deps): update dependency pyright to v1.1.405 for dev ([#650](https://github.com/tektronix/python-package-ci-cd/pull/650))
- chore(python-version): update python:3.13-slim docker digest to 8ebd0ea in all dependant actions ([#649](https://github.com/tektronix/python-package-ci-cd/pull/649))
- chore(python-version): update python:3.13-slim docker digest to f71edd7 in all dependant actions ([#646](https://github.com/tektronix/python-package-ci-cd/pull/646))
- chore(gh-actions-deps): update actions/setup-node action to v5 in all dependant reusable workflows ([#644](https://github.com/tektronix/python-package-ci-cd/pull/644))
- chore(gh-actions-deps): update dev workflow dependencies ([#639](https://github.com/tektronix/python-package-ci-cd/pull/639))
- chore(python-deps): update dependency pypi-simple to v1.8.0 for actions/create_unique_testpypi_version and actions/update_development_dependencies ([#643](https://github.com/tektronix/python-package-ci-cd/pull/643))
- chore(python-deps): update dependency more-itertools to v10.8.0 in all dependant actions ([#642](https://github.com/tektronix/python-package-ci-cd/pull/642))
- chore(gh-actions-deps): update github/codeql-action action to v3.30.0 in all dependant reusable workflows ([#641](https://github.com/tektronix/python-package-ci-cd/pull/641))
- chore(python-deps): update dependency cryptography to v45.0.7 in all dependant actions ([#640](https://github.com/tektronix/python-package-ci-cd/pull/640))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v3 in all dependant reusable workflows ([#638](https://github.com/tektronix/python-package-ci-cd/pull/638))
- chore(python-deps): update dependency rapidfuzz to v3.14.0 in all dependant actions ([#636](https://github.com/tektronix/python-package-ci-cd/pull/636))
- chore(python-deps): update dependency soupsieve to v2.8 in all dependant actions ([#637](https://github.com/tektronix/python-package-ci-cd/pull/637))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.7.3 in dev workflows ([#634](https://github.com/tektronix/python-package-ci-cd/pull/634))
- chore(python-deps): update dependency typing-extensions to v4.15.0 in all dependant actions ([#631](https://github.com/tektronix/python-package-ci-cd/pull/631))
- chore(python-deps): update dependency platformdirs to v4.4.0 in all dependant actions ([#633](https://github.com/tektronix/python-package-ci-cd/pull/633))
- chore(python-deps): update dependency trove-classifiers to v2025.8.26.11 in all dependant actions ([#632](https://github.com/tektronix/python-package-ci-cd/pull/632))
- chore(python-deps): update dependency beautifulsoup4 to v4.13.5 in all dependant actions ([#630](https://github.com/tektronix/python-package-ci-cd/pull/630))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.11 in all dependant reusable workflows ([#629](https://github.com/tektronix/python-package-ci-cd/pull/629))
- chore(python-deps): update dependency pyright to v1.1.404 for dev ([#628](https://github.com/tektronix/python-package-ci-cd/pull/628))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.5.0 in all dependant reusable workflows ([#625](https://github.com/tektronix/python-package-ci-cd/pull/625))
- chore(python-deps): update dependency requests to v2.32.5 in all dependant actions ([#624](https://github.com/tektronix/python-package-ci-cd/pull/624))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.7.2 in dev workflows ([#623](https://github.com/tektronix/python-package-ci-cd/pull/623))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.10 in all dependant reusable workflows ([#622](https://github.com/tektronix/python-package-ci-cd/pull/622))
- chore(python-deps): update dependency filelock to v3.19.1 in all dependant actions ([#621](https://github.com/tektronix/python-package-ci-cd/pull/621))
- chore(python-deps): update dependency fastjsonschema to v2.21.2 in all dependant actions ([#620](https://github.com/tektronix/python-package-ci-cd/pull/620))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.5 in all dependant reusable workflows ([#619](https://github.com/tektronix/python-package-ci-cd/pull/619))

### Changed

- Bumped dependency versions.

---

## v1.8.0 (2025-08-18)

### Merged Pull Requests

- chore(python-version): update python version in all dependant actions ([#617](https://github.com/tektronix/python-package-ci-cd/pull/617))
- fix: Convert the development dependency updater action away from an apline docker image to allow rust-based dependencies to be installed properly ([#616](https://github.com/tektronix/python-package-ci-cd/pull/616))
- chore(python-deps): update dependency pre-commit to v4.3.0 for actions/update_development_dependencies and dev ([#607](https://github.com/tektronix/python-package-ci-cd/pull/607))
- chore(gh-actions-deps): update actions/checkout action to v5 in all dependant reusable workflows ([#612](https://github.com/tektronix/python-package-ci-cd/pull/612))
- chore(python-deps): update dependency virtualenv to v20.34.0 in all dependant actions ([#615](https://github.com/tektronix/python-package-ci-cd/pull/615))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.9 in all dependant reusable workflows ([#614](https://github.com/tektronix/python-package-ci-cd/pull/614))
- chore(python-version): update python:3.13-alpine docker digest to a70b35b in all dependant actions ([#609](https://github.com/tektronix/python-package-ci-cd/pull/609))
- chore(python-version): update python:3.13-alpine docker digest to 8e4890b in all dependant actions ([#608](https://github.com/tektronix/python-package-ci-cd/pull/608))
- chore(python-deps): update dependency identify to v2.6.13 in all dependant actions ([#606](https://github.com/tektronix/python-package-ci-cd/pull/606))
- chore(python-deps): update dependency pylint to v3.3.8 for dev ([#605](https://github.com/tektronix/python-package-ci-cd/pull/605))
- chore(python-deps): update dependency charset-normalizer to v3.4.3 in all dependant actions ([#604](https://github.com/tektronix/python-package-ci-cd/pull/604))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.8 in all dependant reusable workflows ([#603](https://github.com/tektronix/python-package-ci-cd/pull/603))
- chore(python-version): update python:3.13-alpine docker digest to af1fd7a in all dependant actions ([#602](https://github.com/tektronix/python-package-ci-cd/pull/602))
- chore(python-version): update python:3.13-alpine docker digest to 97990f8 in all dependant actions ([#601](https://github.com/tektronix/python-package-ci-cd/pull/601))
- chore(python-version): update python:3.13-alpine docker digest to c28add7 in all dependant actions ([#600](https://github.com/tektronix/python-package-ci-cd/pull/600))
- chore(python-version): update python:3.13-alpine docker digest to f66b117 in all dependant actions ([#599](https://github.com/tektronix/python-package-ci-cd/pull/599))
- chore(gh-actions-deps): update actions/download-artifact action to v5 in all dependant reusable workflows ([#594](https://github.com/tektronix/python-package-ci-cd/pull/594))
- chore(gh-actions-deps): update actions/cache action to v4.2.4 in all dependant reusable workflows ([#598](https://github.com/tektronix/python-package-ci-cd/pull/598))
- chore(python-deps): update dependency trove-classifiers to v2025.8.6.13 in all dependant actions ([#596](https://github.com/tektronix/python-package-ci-cd/pull/596))
- chore(python-deps): update dependency cryptography to v45.0.6 in all dependant actions ([#595](https://github.com/tektronix/python-package-ci-cd/pull/595))
- chore(python-deps): update dependency virtualenv to v20.33.1 in all dependant actions ([#593](https://github.com/tektronix/python-package-ci-cd/pull/593))
- chore(gh-actions-deps): update anchore/scan-action action to v6.5.1 in all dependant reusable workflows ([#592](https://github.com/tektronix/python-package-ci-cd/pull/592))
- chore(python-deps): update dependency virtualenv to v20.33.0 in all dependant actions ([#591](https://github.com/tektronix/python-package-ci-cd/pull/591))
- chore(python-deps): update dependency certifi to v2025.8.3 in all dependant actions ([#590](https://github.com/tektronix/python-package-ci-cd/pull/590))
- chore(python-version): update python:3.13-alpine docker digest to f196fd2 in all dependant actions ([#589](https://github.com/tektronix/python-package-ci-cd/pull/589))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.7 in all dependant reusable workflows ([#588](https://github.com/tektronix/python-package-ci-cd/pull/588))
- chore(python-version): update python:3.13-alpine docker digest to 38042d4 in all dependant actions ([#587](https://github.com/tektronix/python-package-ci-cd/pull/587))
- chore(python-deps): update dependency build to v1.3.0 in all dependant actions ([#586](https://github.com/tektronix/python-package-ci-cd/pull/586))
- chore(pre-commit-deps): pre-commit autoupdate ([#585](https://github.com/tektronix/python-package-ci-cd/pull/585))

### Changed

- Bumped dependency versions.

---

## v1.7.7 (2025-08-04)

### Merged Pull Requests

- chore(gh-actions-deps): update github/codeql-action action to v3.29.5 in all dependant reusable workflows ([#584](https://github.com/tektronix/python-package-ci-cd/pull/584))
- chore(python-deps): update dependency pypi-simple to v1.7.0 for actions/create_unique_testpypi_version and actions/update_development_dependencies ([#583](https://github.com/tektronix/python-package-ci-cd/pull/583))
- chore(pre-commit-deps): pre-commit autoupdate ([#567](https://github.com/tektronix/python-package-ci-cd/pull/567))
- chore(python-deps): update dependency virtualenv to v20.32.0 in all dependant actions ([#577](https://github.com/tektronix/python-package-ci-cd/pull/577))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.4 in all dependant reusable workflows ([#581](https://github.com/tektronix/python-package-ci-cd/pull/581))
- chore(gh-actions-deps): update anchore/scan-action action to v6.5.0 in all dependant reusable workflows ([#580](https://github.com/tektronix/python-package-ci-cd/pull/580))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.4 in all dependant reusable workflows ([#579](https://github.com/tektronix/python-package-ci-cd/pull/579))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.3 in all dependant reusable workflows ([#578](https://github.com/tektronix/python-package-ci-cd/pull/578))
- chore(python-deps): update dependency distlib to v0.4.0 in all dependant actions ([#576](https://github.com/tektronix/python-package-ci-cd/pull/576))
- chore(gh-actions-deps): update marocchino/sticky-pull-request-comment action to v2.9.4 in all dependant reusable workflows ([#575](https://github.com/tektronix/python-package-ci-cd/pull/575))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.3 in all dependant reusable workflows ([#574](https://github.com/tektronix/python-package-ci-cd/pull/574))
- chore(python-deps): update dependency xattr to v1.2.0 in all dependant actions ([#572](https://github.com/tektronix/python-package-ci-cd/pull/572))
- chore(python-deps): update dependency certifi to v2025.7.14 in all dependant actions ([#571](https://github.com/tektronix/python-package-ci-cd/pull/571))
- chore(python-version): update python:3.13-alpine docker digest to 37b14db in all dependant actions ([#570](https://github.com/tektronix/python-package-ci-cd/pull/570))
- chore(python-version): update python:3.13-alpine docker digest to 610020b in all dependant actions ([#569](https://github.com/tektronix/python-package-ci-cd/pull/569))
- chore(python-version): update python:3.13-alpine docker digest to e088746 in all dependant actions ([#568](https://github.com/tektronix/python-package-ci-cd/pull/568))
- chore(python-deps): update dependency pyright to v1.1.403 for dev ([#566](https://github.com/tektronix/python-package-ci-cd/pull/566))
- chore(python-deps): update dependency certifi to v2025.7.9 in all dependant actions ([#565](https://github.com/tektronix/python-package-ci-cd/pull/565))
- chore(python-deps): update dependency typing-extensions to v4.14.1 in all dependant actions ([#564](https://github.com/tektronix/python-package-ci-cd/pull/564))
- chore(gh-actions-deps): update anchore/scan-action action to v6.4.0 in all dependant reusable workflows ([#562](https://github.com/tektronix/python-package-ci-cd/pull/562))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.2 in all dependant reusable workflows ([#560](https://github.com/tektronix/python-package-ci-cd/pull/560))
- chore(python-deps): update dependency cryptography to v45.0.5 in all dependant actions ([#561](https://github.com/tektronix/python-package-ci-cd/pull/561))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.2 in all dependant reusable workflows ([#559](https://github.com/tektronix/python-package-ci-cd/pull/559))

### Changed

- Bumped dependency versions.

---

## v1.7.6 (2025-07-04)

### Merged Pull Requests

- chore(pre-commit-deps): pre-commit autoupdate ([#545](https://github.com/tektronix/python-package-ci-cd/pull/545))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.1 in all dependant reusable workflows ([#557](https://github.com/tektronix/python-package-ci-cd/pull/557))
- chore(gh-actions-deps): update marocchino/sticky-pull-request-comment action to v2.9.3 in all dependant reusable workflows ([#556](https://github.com/tektronix/python-package-ci-cd/pull/556))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v11 in all dependant reusable workflows ([#552](https://github.com/tektronix/python-package-ci-cd/pull/552))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v2.13.0 in all dependant reusable workflows ([#554](https://github.com/tektronix/python-package-ci-cd/pull/554))
- chore(python-deps): update dependency certifi to v2025.6.15 in all dependant actions ([#553](https://github.com/tektronix/python-package-ci-cd/pull/553))
- chore(gh-actions-deps): update anchore/scan-action action to v6.3.0 in all dependant reusable workflows ([#550](https://github.com/tektronix/python-package-ci-cd/pull/550))
- chore(python-deps): update dependency urllib3 to v2.5.0 [security] ([#551](https://github.com/tektronix/python-package-ci-cd/pull/551))
- chore(python-deps): update dependency msgpack to v1.1.1 in all dependant actions ([#549](https://github.com/tektronix/python-package-ci-cd/pull/549))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.1 in all dependant reusable workflows ([#548](https://github.com/tektronix/python-package-ci-cd/pull/548))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v2.4.0 in all dependant reusable workflows ([#546](https://github.com/tektronix/python-package-ci-cd/pull/546))
- chore(gh-actions-deps): update github/codeql-action action to v3.29.0 in all dependant reusable workflows ([#547](https://github.com/tektronix/python-package-ci-cd/pull/547))
- chore(gh-actions-deps): update stefanzweifel/git-auto-commit-action action to v6 in all dependant reusable workflows ([#543](https://github.com/tektronix/python-package-ci-cd/pull/543))
- chore(python-deps): update dependency pyright to v1.1.402 for dev ([#544](https://github.com/tektronix/python-package-ci-cd/pull/544))
- chore(python-deps): update dependency cryptography to v45.0.4 in all dependant actions ([#542](https://github.com/tektronix/python-package-ci-cd/pull/542))
- chore(python-version): update python:3.13-alpine docker digest to 9b4929a in all dependant actions ([#541](https://github.com/tektronix/python-package-ci-cd/pull/541))
- chore(python-version): update python:3.13-alpine docker digest to bd8f7ae in all dependant actions ([#540](https://github.com/tektronix/python-package-ci-cd/pull/540))
- chore(python-deps): update dependency tomlkit to v0.13.3 in all dependant actions ([#539](https://github.com/tektronix/python-package-ci-cd/pull/539))
- chore(python-deps): update dependency typing-extensions to v4.14.0 in all dependant actions ([#535](https://github.com/tektronix/python-package-ci-cd/pull/535))
- chore(python-deps): update dependency requests to v2.32.4 [security] ([#538](https://github.com/tektronix/python-package-ci-cd/pull/538))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.19 in all dependant reusable workflows ([#536](https://github.com/tektronix/python-package-ci-cd/pull/536))
- chore(python-version): update python:3.13-alpine docker digest to b4d2993 in all dependant actions ([#534](https://github.com/tektronix/python-package-ci-cd/pull/534))

### Changed

- Bumped dependency versions.

---

## v1.7.5 (2025-06-04)

### Merged Pull Requests

- chore(pre-commit-deps): pre-commit autoupdate ([#524](https://github.com/tektronix/python-package-ci-cd/pull/524))
- chore(python-deps): update dependency setuptools to v80.9.0 in all dependant actions ([#531](https://github.com/tektronix/python-package-ci-cd/pull/531))
- chore(python-version): update python:3.13-alpine docker digest to a94caf6 in all dependant actions ([#530](https://github.com/tektronix/python-package-ci-cd/pull/530))
- chore(python-version): update python:3.13-alpine docker digest to a9bceef in all dependant actions ([#529](https://github.com/tektronix/python-package-ci-cd/pull/529))
- chore(python-deps): update dependency cryptography to v45.0.3 in all dependant actions ([#527](https://github.com/tektronix/python-package-ci-cd/pull/527))
- chore(python-deps): update dependency identify to v2.6.12 in all dependant actions ([#526](https://github.com/tektronix/python-package-ci-cd/pull/526))
- chore(python-deps): update dependency setuptools to v80.8.0 in all dependant actions ([#521](https://github.com/tektronix/python-package-ci-cd/pull/521))
- chore(python-deps): update dependency click to v8.2.1 in all dependant actions ([#522](https://github.com/tektronix/python-package-ci-cd/pull/522))
- chore(python-deps): update dependency pyright to v1.1.401 for dev ([#523](https://github.com/tektronix/python-package-ci-cd/pull/523))
- docs: Update links to new URLs to make builds pass ([#525](https://github.com/tektronix/python-package-ci-cd/pull/525))
- chore(python-deps): update dependency cryptography to v45 in all dependant actions ([#520](https://github.com/tektronix/python-package-ci-cd/pull/520))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.4.3 in all dependant reusable workflows ([#519](https://github.com/tektronix/python-package-ci-cd/pull/519))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.18 in all dependant reusable workflows ([#518](https://github.com/tektronix/python-package-ci-cd/pull/518))
- chore(python-deps): update dependency setuptools to v80.7.1 in all dependant actions ([#517](https://github.com/tektronix/python-package-ci-cd/pull/517))
- chore(python-deps): update dependency setuptools to v80.6.0 in all dependant actions ([#516](https://github.com/tektronix/python-package-ci-cd/pull/516))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.20.0 in all dependant reusable workflows ([#515](https://github.com/tektronix/python-package-ci-cd/pull/515))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.7.1 in dev workflows ([#513](https://github.com/tektronix/python-package-ci-cd/pull/513))
- chore(python-deps): update dependency click to v8.2.0 in all dependant actions ([#512](https://github.com/tektronix/python-package-ci-cd/pull/512))
- chore(python-deps): update dependency setuptools to v80.4.0 in all dependant actions ([#511](https://github.com/tektronix/python-package-ci-cd/pull/511))
- chore(python-deps): update dependency trove-classifiers to v2025.5.9.12 in all dependant actions ([#510](https://github.com/tektronix/python-package-ci-cd/pull/510))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.7.0 in dev workflows ([#509](https://github.com/tektronix/python-package-ci-cd/pull/509))
- chore(python-deps): update dependency virtualenv to v20.31.2 in all dependant actions ([#508](https://github.com/tektronix/python-package-ci-cd/pull/508))
- chore(python-deps): update dependency trove-classifiers to v2025.5.8.15 in all dependant actions ([#507](https://github.com/tektronix/python-package-ci-cd/pull/507))
- chore(python-deps): update dependency platformdirs to v4.3.8 in all dependant actions ([#506](https://github.com/tektronix/python-package-ci-cd/pull/506))
- chore(python-deps): update dependency trove-classifiers to v2025.5.7.19 in all dependant actions ([#505](https://github.com/tektronix/python-package-ci-cd/pull/505))
- chore(python-version): update python:3.13-alpine docker digest to 452682e in all dependant actions ([#503](https://github.com/tektronix/python-package-ci-cd/pull/503))
- chore(python-version): update python:3.13-alpine docker digest to f80206d in all dependant actions ([#501](https://github.com/tektronix/python-package-ci-cd/pull/501))
- chore(python-version): update python:3.13-alpine docker digest to f50e1ca in all dependant actions ([#500](https://github.com/tektronix/python-package-ci-cd/pull/500))
- chore(python-deps): update dependency setuptools to v80.3.1 in all dependant actions ([#498](https://github.com/tektronix/python-package-ci-cd/pull/498))
- chore(python-deps): update dependency charset-normalizer to v3.4.2 in all dependant actions ([#497](https://github.com/tektronix/python-package-ci-cd/pull/497))
- chore(python-deps): update dependency virtualenv to v20.31.1 in all dependant actions ([#496](https://github.com/tektronix/python-package-ci-cd/pull/496))
- chore(python-deps): update dependency setuptools to v80.1.0 in all dependant actions ([#494](https://github.com/tektronix/python-package-ci-cd/pull/494))
- chore(python-deps): update dependency cachecontrol to v0.14.3 in all dependant actions ([#492](https://github.com/tektronix/python-package-ci-cd/pull/492))
- chore(python-deps): update dependency pylint to v3.3.7 for dev ([#493](https://github.com/tektronix/python-package-ci-cd/pull/493))

### Changed

- Bumped dependency versions.

---

## v1.7.4 (2025-05-05)

### Merged Pull Requests

- chore(gh-actions-deps): update actions/attest-build-provenance action to v2.3.0 in all dependant reusable workflows ([#490](https://github.com/tektronix/python-package-ci-cd/pull/490))
- chore(gh-actions-deps): update anchore/scan-action action to v6.2.0 in all dependant reusable workflows ([#491](https://github.com/tektronix/python-package-ci-cd/pull/491))
- chore(python-deps): update dependency cryptography to v44.0.3 in all dependant actions ([#489](https://github.com/tektronix/python-package-ci-cd/pull/489))
- chore(python-deps): update dependency setuptools to v80.0.1 in all dependant actions ([#488](https://github.com/tektronix/python-package-ci-cd/pull/488))
- chore(python-deps): update dependency trove-classifiers to v2025.5.1.12 in all dependant actions ([#487](https://github.com/tektronix/python-package-ci-cd/pull/487))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.17 in all dependant reusable workflows ([#486](https://github.com/tektronix/python-package-ci-cd/pull/486))
- chore(python-deps): update dependency setuptools to v80 in all dependant actions ([#485](https://github.com/tektronix/python-package-ci-cd/pull/485))
- chore(gh-actions-deps): update actions/download-artifact action to v4.3.0 in all dependant reusable workflows ([#480](https://github.com/tektronix/python-package-ci-cd/pull/480))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.19.0 in all dependant reusable workflows ([#481](https://github.com/tektronix/python-package-ci-cd/pull/481))
- test: Update test to properly check for expected pull request number ([#484](https://github.com/tektronix/python-package-ci-cd/pull/484))
- chore(python-deps): update dependency pyright to v1.1.400 for dev ([#479](https://github.com/tektronix/python-package-ci-cd/pull/479))
- chore(python-deps): update dependency certifi to v2025.4.26 in all dependant actions ([#482](https://github.com/tektronix/python-package-ci-cd/pull/482))
- chore(gh-actions-deps): update actions/setup-python action to v5.6.0 in all dependant reusable workflows ([#478](https://github.com/tektronix/python-package-ci-cd/pull/478))
- chore(python-deps): update dependency setuptools to v79.0.1 in all dependant actions ([#477](https://github.com/tektronix/python-package-ci-cd/pull/477))
- chore(pre-commit-deps): pre-commit autoupdate ([#453](https://github.com/tektronix/python-package-ci-cd/pull/453))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.16 in all dependant reusable workflows ([#475](https://github.com/tektronix/python-package-ci-cd/pull/475))
- chore(python-deps): update dependency more-itertools to v10.7.0 in all dependant actions ([#474](https://github.com/tektronix/python-package-ci-cd/pull/474))
- chore(python-deps): update dependency soupsieve to v2.7 in all dependant actions ([#473](https://github.com/tektronix/python-package-ci-cd/pull/473))
- chore(python-deps): update dependency setuptools to v79 in all dependant actions ([#472](https://github.com/tektronix/python-package-ci-cd/pull/472))
- chore(python-deps): update dependency packaging to v25 in all dependant actions ([#470](https://github.com/tektronix/python-package-ci-cd/pull/470))
- chore(gh-actions-deps): update stefanzweifel/git-auto-commit-action action to v5.2.0 in all dependant reusable workflows ([#468](https://github.com/tektronix/python-package-ci-cd/pull/468))
- chore(python-deps): update dependency setuptools to v78.1.1 in all dependant actions ([#471](https://github.com/tektronix/python-package-ci-cd/pull/471))
- chore(python-deps): update dependency identify to v2.6.10 in all dependant actions ([#469](https://github.com/tektronix/python-package-ci-cd/pull/469))
- chore(python-deps): update dependency beautifulsoup4 to v4.13.4 in all dependant actions ([#466](https://github.com/tektronix/python-package-ci-cd/pull/466))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.4.2 in all dependant reusable workflows ([#465](https://github.com/tektronix/python-package-ci-cd/pull/465))
- chore(python-deps): update dependency urllib3 to v2.4.0 in all dependant actions ([#463](https://github.com/tektronix/python-package-ci-cd/pull/463))
- chore(python-deps): update dependency trove-classifiers to v2025.4.11.15 in all dependant actions ([#464](https://github.com/tektronix/python-package-ci-cd/pull/464))
- chore(python-deps): update dependency typing-extensions to v4.13.2 in all dependant actions ([#462](https://github.com/tektronix/python-package-ci-cd/pull/462))
- chore(gh-actions-deps): update actions/setup-node action to v4.4.0 in all dependant reusable workflows ([#460](https://github.com/tektronix/python-package-ci-cd/pull/460))
- chore(python-deps): update dependency pyright to v1.1.399 for dev ([#459](https://github.com/tektronix/python-package-ci-cd/pull/459))
- Increase Codefactor score ([#458](https://github.com/tektronix/python-package-ci-cd/pull/458))
- chore(gh-actions-deps): update marocchino/sticky-pull-request-comment action to v2.9.2 in all dependant reusable workflows ([#457](https://github.com/tektronix/python-package-ci-cd/pull/457))
- chore(python-version): update python:3.13-alpine docker digest to 18159b2 in all dependant actions ([#456](https://github.com/tektronix/python-package-ci-cd/pull/456))
- chore(python-version): update python:3.13-alpine docker digest to 5b55b49 in all dependant actions ([#455](https://github.com/tektronix/python-package-ci-cd/pull/455))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.15 in all dependant reusable workflows ([#454](https://github.com/tektronix/python-package-ci-cd/pull/454))
- chore(python-deps): update dependency virtualenv to v20.30.0 in all dependant actions ([#451](https://github.com/tektronix/python-package-ci-cd/pull/451))
- chore(python-deps): update dependency rapidfuzz to v3.13.0 in all dependant actions ([#450](https://github.com/tektronix/python-package-ci-cd/pull/450))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.14 in all dependant reusable workflows ([#452](https://github.com/tektronix/python-package-ci-cd/pull/452))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.6.0 in dev workflows ([#449](https://github.com/tektronix/python-package-ci-cd/pull/449))
- chore(python-deps): update dependency typing-extensions to v4.13.1 in all dependant actions ([#448](https://github.com/tektronix/python-package-ci-cd/pull/448))
- chore(gh-actions-deps): update crazy-max/ghaction-import-gpg action to v6.3.0 in all dependant reusable workflows ([#447](https://github.com/tektronix/python-package-ci-cd/pull/447))

### Changed

- Bumped dependency versions.

---

## v1.7.3 (2025-04-04)

### Merged Pull Requests

- chore(python-deps): update dependency setuptools to v78 in all dependant actions ([#443](https://github.com/tektronix/python-package-ci-cd/pull/443))
- chore(pre-commit-deps): pre-commit autoupdate ([#440](https://github.com/tektronix/python-package-ci-cd/pull/440))
- chore(python-deps): update dependency typing-extensions to v4.13.0 in all dependant actions ([#445](https://github.com/tektronix/python-package-ci-cd/pull/445))
- chore(gh-actions-deps): update actions/setup-python action to v5.5.0 in all dependant reusable workflows ([#444](https://github.com/tektronix/python-package-ci-cd/pull/444))
- chore(python-deps): update dependency pyright to v1.1.398 for dev ([#442](https://github.com/tektronix/python-package-ci-cd/pull/442))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.13 in all dependant reusable workflows ([#441](https://github.com/tektronix/python-package-ci-cd/pull/441))

### Changed

- Bumped dependency versions.

---

## v1.7.2 (2025-03-21)

### Merged Pull Requests

- chore(python-deps): update dependency setuptools to v77 in all dependant actions ([#439](https://github.com/tektronix/python-package-ci-cd/pull/439))
- chore(python-deps): update dependency pre-commit to v4.2.0 for actions/update_development_dependencies and dev ([#438](https://github.com/tektronix/python-package-ci-cd/pull/438))
- chore(python-deps): update dependency pyright to v1.1.397 for dev ([#437](https://github.com/tektronix/python-package-ci-cd/pull/437))
- chore(python-deps): update dependency pylint to v3.3.6 for dev ([#436](https://github.com/tektronix/python-package-ci-cd/pull/436))
- chore(python-deps): update dependency platformdirs to v4.3.7 in all dependant actions ([#435](https://github.com/tektronix/python-package-ci-cd/pull/435))
- chore(python-deps): update dependency trove-classifiers to v2025.3.19.19 in all dependant actions ([#434](https://github.com/tektronix/python-package-ci-cd/pull/434))
- chore(gh-actions-deps): update actions/download-artifact action to v4.2.1 in all dependant reusable workflows ([#433](https://github.com/tektronix/python-package-ci-cd/pull/433))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.12 in all dependant reusable workflows ([#432](https://github.com/tektronix/python-package-ci-cd/pull/432))
- chore(gh-actions-deps): update actions/upload-artifact action to v4.6.2 in all dependant reusable workflows ([#431](https://github.com/tektronix/python-package-ci-cd/pull/431))
- chore(gh-actions-deps): update actions/cache action to v4.2.3 in all dependant reusable workflows ([#430](https://github.com/tektronix/python-package-ci-cd/pull/430))

### Changed

- Bumped dependency versions.

---

## v1.7.1 (2025-03-19)

### Merged Pull Requests

- chore(python-deps): update dependency filelock to v3.18.0 in all dependant actions ([#429](https://github.com/tektronix/python-package-ci-cd/pull/429))
- refactor: Increase retry wait time during the `test-code` reusable workflow from 30 seconds to two minutes ([#428](https://github.com/tektronix/python-package-ci-cd/pull/428))
- chore(gh-actions-deps): update actions/setup-node action to v4.3.0 in all dependant reusable workflows ([#427](https://github.com/tektronix/python-package-ci-cd/pull/427))
- fix: Add missing packages to the dependency updater action ([#425](https://github.com/tektronix/python-package-ci-cd/pull/425))
- chore(pre-commit-deps): pre-commit autoupdate ([#416](https://github.com/tektronix/python-package-ci-cd/pull/416))
- chore(python-deps): update dependency setuptools to v76 in all dependant actions ([#424](https://github.com/tektronix/python-package-ci-cd/pull/424))
- chore(python-deps): update dependency trove-classifiers to v2025.3.13.13 in all dependant actions ([#423](https://github.com/tektronix/python-package-ci-cd/pull/423))
- chore(python-deps): update dependency attrs to v25.3.0 in all dependant actions ([#422](https://github.com/tektronix/python-package-ci-cd/pull/422))
- chore(python-deps): update dependency identify to v2.6.9 in all dependant actions ([#421](https://github.com/tektronix/python-package-ci-cd/pull/421))
- chore(python-deps): update dependency setuptools to v75.9.1 in all dependant actions ([#420](https://github.com/tektronix/python-package-ci-cd/pull/420))
- chore(python-deps): update dependency virtualenv to v20.29.3 in all dependant actions ([#419](https://github.com/tektronix/python-package-ci-cd/pull/419))
- chore(python-deps): update dependency pylint to v3.3.5 for dev ([#417](https://github.com/tektronix/python-package-ci-cd/pull/417))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.11 in all dependant reusable workflows ([#418](https://github.com/tektronix/python-package-ci-cd/pull/418))

### Fixed

- Added rust and cargo to the Docker image used for the update dependencies action.

### Changed

- Bumped dependency versions.
- Increased the retry wait time during the `_reusable-test-code.yml` reusable workflow from 30 seconds to two minutes

---

## v1.7.0 (2025-03-06)

### Merged Pull Requests

- docs: Update changelog and documentation for new feature ([#414](https://github.com/tektronix/python-package-ci-cd/pull/414))
- chore(python-deps): update dependency pyright to v1.1.396 for dev ([#413](https://github.com/tektronix/python-package-ci-cd/pull/413))
- chore(python-deps): update dependency trove-classifiers to v2025.3.3.18 in all dependant actions ([#412](https://github.com/tektronix/python-package-ci-cd/pull/412))
- chore(python-deps): update dependency rapidfuzz to v3.12.2 in all dependant actions ([#411](https://github.com/tektronix/python-package-ci-cd/pull/411))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v2.2.3 in all dependant reusable workflows ([#410](https://github.com/tektronix/python-package-ci-cd/pull/410))
- chore(python-deps): update dependency cryptography to v44.0.2 in all dependant actions ([#409](https://github.com/tektronix/python-package-ci-cd/pull/409))
- chore(python-deps): update dependency mkdocs-ezglossary-plugin to v2 for docs ([#379](https://github.com/tektronix/python-package-ci-cd/pull/379))
- chore(python-deps): update dependency jeepney to v0.9.0 in all dependant actions ([#408](https://github.com/tektronix/python-package-ci-cd/pull/408))
- feat: Add the ability to allow retries to work around flaky OS's ([#407](https://github.com/tektronix/python-package-ci-cd/pull/407))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v2.2.2 in all dependant reusable workflows ([#405](https://github.com/tektronix/python-package-ci-cd/pull/405))
- chore(gh-actions-deps): update actions/cache action to v4.2.2 in all dependant reusable workflows ([#406](https://github.com/tektronix/python-package-ci-cd/pull/406))

### Added

- Added a new feature to the `_reusable-test-code.yml` workflow that allows certain OS's to use retries to work around false failures if desired. See [#407](https://github.com/tektronix/python-package-ci-cd/pull/407).

### Changed

- Bumped dependency versions.

---

## v1.6.3 (2025-03-04)

### Merged Pull Requests

- chore(python-deps): update dependency pyright to v1.1.395 for dev ([#404](https://github.com/tektronix/python-package-ci-cd/pull/404))
- chore(python-deps): update dependency setuptools to v75.8.2 in all dependant actions ([#402](https://github.com/tektronix/python-package-ci-cd/pull/402))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.4.0 in all dependant reusable workflows ([#403](https://github.com/tektronix/python-package-ci-cd/pull/403))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v2.2.1 in all dependant reusable workflows ([#401](https://github.com/tektronix/python-package-ci-cd/pull/401))
- chore(pre-commit-deps): pre-commit autoupdate ([#371](https://github.com/tektronix/python-package-ci-cd/pull/371))
- chore(gh-actions-deps): update actions/download-artifact action to v4.1.9 in all dependant reusable workflows ([#399](https://github.com/tektronix/python-package-ci-cd/pull/399))
- chore(python-deps): update dependency setuptools to v75.8.1 in all dependant actions ([#398](https://github.com/tektronix/python-package-ci-cd/pull/398))
- chore(gh-actions-deps): update nick-fields/retry action to v3.0.2 in all dependant reusable workflows ([#397](https://github.com/tektronix/python-package-ci-cd/pull/397))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v9 in all dependant reusable workflows ([#394](https://github.com/tektronix/python-package-ci-cd/pull/394))
- chore(python-deps): update dependency identify to v2.6.8 in all dependant actions ([#395](https://github.com/tektronix/python-package-ci-cd/pull/395))
- chore(gh-actions-deps): update actions/upload-artifact action to v4.6.1 in all dependant reusable workflows ([#393](https://github.com/tektronix/python-package-ci-cd/pull/393))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.10 in all dependant reusable workflows ([#392](https://github.com/tektronix/python-package-ci-cd/pull/392))
- chore(python-deps): update dependency pkginfo to v1.12.1.2 in all dependant actions ([#390](https://github.com/tektronix/python-package-ci-cd/pull/390))
- chore(python-deps): update dependency pkginfo to v1.12.1.1 in all dependant actions ([#389](https://github.com/tektronix/python-package-ci-cd/pull/389))
- chore(python-deps): update dependency trove-classifiers to v2025.2.18.16 in all dependant actions ([#388](https://github.com/tektronix/python-package-ci-cd/pull/388))
- chore(gh-actions-deps): update actions/cache action to v4.2.1 in all dependant reusable workflows ([#387](https://github.com/tektronix/python-package-ci-cd/pull/387))
- chore(gh-actions-deps): update nick-fields/retry action to v3.0.1 in all dependant reusable workflows ([#386](https://github.com/tektronix/python-package-ci-cd/pull/386))
- chore(python-version): update python:3.13-alpine docker digest to 323a717 in all dependant actions ([#384](https://github.com/tektronix/python-package-ci-cd/pull/384))
- chore: Set final digest updates to automerge ([#383](https://github.com/tektronix/python-package-ci-cd/pull/383))
- chore: Update renovate config to properly set commit/PR descriptions and messages for Python digest updates in the Dockerfiles ([#382](https://github.com/tektronix/python-package-ci-cd/pull/382))
- chore(python-deps): update dependency pyright to v1.1.394 for dev ([#380](https://github.com/tektronix/python-package-ci-cd/pull/380))
- chore(python-deps): update dependency cryptography to v44.0.1 [security] ([#375](https://github.com/tektronix/python-package-ci-cd/pull/375))
- chore(python-deps): update dependency virtualenv to v20.29.2 in all dependant actions ([#373](https://github.com/tektronix/python-package-ci-cd/pull/373))
- ci: Update renovate commit messages for python updates ([#370](https://github.com/tektronix/python-package-ci-cd/pull/370))
- chore(python-version): update python:3.13-alpine docker digest to bb2c06f in all dependant actions ([#369](https://github.com/tektronix/python-package-ci-cd/pull/369))
- chore(python-version): update python version to v3.13 in all dependant actions (minor) ([#229](https://github.com/tektronix/python-package-ci-cd/pull/229))
- chore(python-deps): update dependency identify to v2.6.7 in all dependant actions ([#368](https://github.com/tektronix/python-package-ci-cd/pull/368))
- ci: Preserve the semver ranges of the dev dependencies to reduce update noise ([#367](https://github.com/tektronix/python-package-ci-cd/pull/367))
- chore(python-deps): update dependency pip to v25 for dev ([#365](https://github.com/tektronix/python-package-ci-cd/pull/365))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.9 in all dependant reusable workflows ([#363](https://github.com/tektronix/python-package-ci-cd/pull/363))
- chore(python-deps): update dependency certifi to v2025 in all dependant actions ([#362](https://github.com/tektronix/python-package-ci-cd/pull/362))
- chore(python-deps): update dependency beautifulsoup4 to v4.13.3 in all dependant actions ([#361](https://github.com/tektronix/python-package-ci-cd/pull/361))

### Changed

- Bumped dependency versions.

---

## v1.6.2 (2025-02-04)

### Merged Pull Requests

- chore(pre-commit-deps): pre-commit autoupdate ([#308](https://github.com/tektronix/python-package-ci-cd/pull/308))
- chore(python-deps): update dependency beautifulsoup4 to v4.13.1 in all dependant actions ([#358](https://github.com/tektronix/python-package-ci-cd/pull/358))
- chore(gh-actions-deps): update actions/setup-python action to v5.4.0 in all dependant reusable workflows ([#357](https://github.com/tektronix/python-package-ci-cd/pull/357))
- chore(python-deps): update dependency rapidfuzz to v3.12.1 in all dependant actions ([#356](https://github.com/tektronix/python-package-ci-cd/pull/356))
- chore(python-deps): update dependency attrs to v25 in all dependant actions ([#352](https://github.com/tektronix/python-package-ci-cd/pull/352))
- chore(python-deps): update dependency pyright to v1.1.393 for dev ([#351](https://github.com/tektronix/python-package-ci-cd/pull/351))
- chore(python-deps): update dependency pylint to v3.3.4 for dev ([#350](https://github.com/tektronix/python-package-ci-cd/pull/350))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.8 in all dependant reusable workflows ([#349](https://github.com/tektronix/python-package-ci-cd/pull/349))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.3.0 in all dependant reusable workflows ([#346](https://github.com/tektronix/python-package-ci-cd/pull/346))
- chore(gh-actions-deps): update anchore/scan-action action to v6.1.0 in all dependant reusable workflows ([#345](https://github.com/tektronix/python-package-ci-cd/pull/345))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.18.0 in all dependant reusable workflows ([#344](https://github.com/tektronix/python-package-ci-cd/pull/344))
- chore(python-deps): update dependency pydantic to v2.10.6 in all dependant actions ([#347](https://github.com/tektronix/python-package-ci-cd/pull/347))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v2.12.0 in all dependant reusable workflows ([#340](https://github.com/tektronix/python-package-ci-cd/pull/340))
- chore(gh-actions-deps): update actions/setup-node action to v4.2.0 in all dependant reusable workflows ([#342](https://github.com/tektronix/python-package-ci-cd/pull/342))
- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v8 in all dependant reusable workflows ([#341](https://github.com/tektronix/python-package-ci-cd/pull/341))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.5 in all dependant reusable workflows ([#339](https://github.com/tektronix/python-package-ci-cd/pull/339))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.4 in all dependant reusable workflows ([#338](https://github.com/tektronix/python-package-ci-cd/pull/338))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.2.0 in all dependant reusable workflows ([#337](https://github.com/tektronix/python-package-ci-cd/pull/337))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v2.2.0 in all dependant reusable workflows ([#336](https://github.com/tektronix/python-package-ci-cd/pull/336))
- chore(python-deps): update dependency pre-commit to v4.1.0 for actions/update_development_dependencies and dev ([#335](https://github.com/tektronix/python-package-ci-cd/pull/335))
- chore(python-deps): update dependency filelock to v3.17.0 in all dependant actions ([#334](https://github.com/tektronix/python-package-ci-cd/pull/334))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.2 in all dependant reusable workflows ([#333](https://github.com/tektronix/python-package-ci-cd/pull/333))
- chore(python-deps): update dependency identify to v2.6.6 in all dependant actions ([#332](https://github.com/tektronix/python-package-ci-cd/pull/332))
- chore(python-deps): update dependency virtualenv to v20.29.1 in all dependant actions ([#331](https://github.com/tektronix/python-package-ci-cd/pull/331))
- chore(python-deps): update dependency virtualenv to v20.29.0 in all dependant actions ([#329](https://github.com/tektronix/python-package-ci-cd/pull/329))
- chore(python-deps): update dependency pyright to v1.1.392.post0 for dev ([#328](https://github.com/tektronix/python-package-ci-cd/pull/328))
- chore(python-deps): update dependency tomli-w to v1.2.0 for actions/create_unique_testpypi_version ([#327](https://github.com/tektronix/python-package-ci-cd/pull/327))
- chore(python-deps): update dependency pyright to v1.1.392 for dev ([#326](https://github.com/tektronix/python-package-ci-cd/pull/326))
- chore(python-deps): update dependency more-itertools to v10.6.0 in all dependant actions ([#325](https://github.com/tektronix/python-package-ci-cd/pull/325))
- chore(gh-actions-deps): update marocchino/sticky-pull-request-comment action to v2.9.1 in all dependant reusable workflows ([#324](https://github.com/tektronix/python-package-ci-cd/pull/324))
- chore(python-deps): update dependency trove-classifiers to v2025.1.15.22 in all dependant actions ([#321](https://github.com/tektronix/python-package-ci-cd/pull/321))
- chore(gh-actions-deps): update stefanzweifel/git-auto-commit-action action to v5.1.0 in all dependant reusable workflows ([#319](https://github.com/tektronix/python-package-ci-cd/pull/319))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.1 in all dependant reusable workflows ([#317](https://github.com/tektronix/python-package-ci-cd/pull/317))
- chore(python-deps): update dependency trove-classifiers to v2025.1.10.15 in all dependant actions ([#318](https://github.com/tektronix/python-package-ci-cd/pull/318))
- chore(gh-actions-deps): update actions/upload-artifact action to v4.6.0 in all dependant reusable workflows ([#316](https://github.com/tektronix/python-package-ci-cd/pull/316))
- chore(python-deps): update dependency pydantic to v2.10.5 in all dependant actions ([#315](https://github.com/tektronix/python-package-ci-cd/pull/315))
- chore(python-deps): update dependency setuptools to v75.8.0 in all dependant actions ([#313](https://github.com/tektronix/python-package-ci-cd/pull/313))
- chore(python-deps): update dependency trove-classifiers to v2025 in all dependant actions ([#311](https://github.com/tektronix/python-package-ci-cd/pull/311))
- chore(python-deps): update dependency cachecontrol to v0.14.2 in all dependant actions ([#312](https://github.com/tektronix/python-package-ci-cd/pull/312))
- chore(python-deps): update dependency setuptools to v75.7.0 in all dependant actions ([#310](https://github.com/tektronix/python-package-ci-cd/pull/310))
- chore(python-deps): update dependency xattr to v1.1.4 in all dependant actions ([#309](https://github.com/tektronix/python-package-ci-cd/pull/309))
- chore(python-deps): update dependency virtualenv to v20.28.1 in all dependant actions ([#304](https://github.com/tektronix/python-package-ci-cd/pull/304))
- chore(python-deps): update dependency identify to v2.6.5 in all dependant actions ([#305](https://github.com/tektronix/python-package-ci-cd/pull/305))

### Changed

- Bumped dependency versions.

---

## v1.6.1 (2025-01-04)

### Merged Pull Requests

- docs: Removed a section from the changelog that shouldn't be there for this release ([#303](https://github.com/tektronix/python-package-ci-cd/pull/303))
- fix: Update the action that checks for unreleased changelog items to always create the template files necessary for semantic-release ([#302](https://github.com/tektronix/python-package-ci-cd/pull/302))

### Fixed

- Fixed the `package-release` workflow to no longer have issues with the `semantic-release --noop` command.

---

## v1.6.0 (2025-01-03)

### Merged Pull Requests

- Update `_reusable-package-release.yml` to perform a `semantic-release --noop` ([#301](https://github.com/tektronix/python-package-ci-cd/pull/301))
- chore(python-deps): update dependency identify to v2.6.4 in all dependant actions ([#300](https://github.com/tektronix/python-package-ci-cd/pull/300))
- feat: Update the `package-release` reusable workflow to not fail if there are no unreleased items in the changelog, but to skip the rest of the workflow instead. ([#299](https://github.com/tektronix/python-package-ci-cd/pull/299))
- feat: Add GitHub annotations for breaking changes to a package's API ([#298](https://github.com/tektronix/python-package-ci-cd/pull/298))
- chore(pre-commit-deps): pre-commit autoupdate ([#271](https://github.com/tektronix/python-package-ci-cd/pull/271))
- chore(python-deps): update dependency charset-normalizer to v3.4.1 in all dependant actions ([#296](https://github.com/tektronix/python-package-ci-cd/pull/296))
- chore(python-deps): update dependency urllib3 to v2.3.0 in all dependant actions ([#295](https://github.com/tektronix/python-package-ci-cd/pull/295))
- chore(gh-actions-deps): update github/codeql-action action to v3.28.0 in all dependant reusable workflows ([#294](https://github.com/tektronix/python-package-ci-cd/pull/294))
- chore(python-deps): update dependency pylint to v3.3.3 for dev ([#293](https://github.com/tektronix/python-package-ci-cd/pull/293))
- chore(python-deps): update dependency click to v8.1.8 in all dependant actions ([#290](https://github.com/tektronix/python-package-ci-cd/pull/290))
- chore(python-deps): update dependency attrs to v24.3.0 in all dependant actions ([#287](https://github.com/tektronix/python-package-ci-cd/pull/287))
- chore(gh-actions-deps): update actions/upload-artifact action to v4.5.0 in all dependant reusable workflows ([#289](https://github.com/tektronix/python-package-ci-cd/pull/289))
- chore(python-deps): update dependency rapidfuzz to v3.11.0 in all dependant actions ([#288](https://github.com/tektronix/python-package-ci-cd/pull/288))
- chore(python-deps): update pydantic dependencies in all dependant actions ([#285](https://github.com/tektronix/python-package-ci-cd/pull/285))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v2.11.0 in all dependant reusable workflows ([#284](https://github.com/tektronix/python-package-ci-cd/pull/284))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.1.2 in all dependant reusable workflows ([#283](https://github.com/tektronix/python-package-ci-cd/pull/283))
- chore(python-deps): update dependency pyright to v1.1.391 for dev ([#282](https://github.com/tektronix/python-package-ci-cd/pull/282))
- chore(gh-actions-deps): update anchore/scan-action action to v6 in all dependant reusable workflows ([#280](https://github.com/tektronix/python-package-ci-cd/pull/280))
- chore(python-deps): update dependency certifi to v2024.12.14 in all dependant actions ([#281](https://github.com/tektronix/python-package-ci-cd/pull/281))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.17.9 in all dependant reusable workflows ([#279](https://github.com/tektronix/python-package-ci-cd/pull/279))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.9 in all dependant reusable workflows ([#278](https://github.com/tektronix/python-package-ci-cd/pull/278))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.8 in all dependant reusable workflows ([#277](https://github.com/tektronix/python-package-ci-cd/pull/277))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v2.1.0 in all dependant reusable workflows ([#275](https://github.com/tektronix/python-package-ci-cd/pull/275))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.7 in all dependant reusable workflows ([#273](https://github.com/tektronix/python-package-ci-cd/pull/273))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v2.0.1 in all dependant reusable workflows ([#272](https://github.com/tektronix/python-package-ci-cd/pull/272))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v2 in all dependant reusable workflows ([#270](https://github.com/tektronix/python-package-ci-cd/pull/270))
- chore(gh-actions-deps): update actions/cache action to v4.2.0 in all dependant reusable workflows ([#269](https://github.com/tektronix/python-package-ci-cd/pull/269))
- chore(python-deps): update dependency pydantic to v2.10.3 in all dependant actions ([#267](https://github.com/tektronix/python-package-ci-cd/pull/267))
- chore(python-deps): update dependency poetry to v1.8.5 in all dependant actions ([#268](https://github.com/tektronix/python-package-ci-cd/pull/268))
- chore(python-deps): update dependency pkginfo to v1.12.0 in all dependant actions ([#266](https://github.com/tektronix/python-package-ci-cd/pull/266))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.1.1 in all dependant reusable workflows ([#264](https://github.com/tektronix/python-package-ci-cd/pull/264))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.6 in all dependant reusable workflows ([#263](https://github.com/tektronix/python-package-ci-cd/pull/263))
- chore(python-deps): update dependency pkginfo to v1.11.3 in all dependant actions ([#262](https://github.com/tektronix/python-package-ci-cd/pull/262))
- chore(python-deps): update dependency pylint to v3.3.2 for dev ([#261](https://github.com/tektronix/python-package-ci-cd/pull/261))
- chore(python-deps): update dependency pyright to v1.1.390 for dev ([#260](https://github.com/tektronix/python-package-ci-cd/pull/260))

### Changed

- Bumped dependency versions.

### Added

- Added GitHub annotations to the `check-api-for-breaking-changes` workflow to enable better visibility into any breaking changes detected. (see [#223](https://github.com/tektronix/python-package-ci-cd/issues/223))
- Updated the `package-release` workflow to not fail if there are no unreleased items, but instead to skip the release process. (see [#107](https://github.com/tektronix/python-package-ci-cd/issues/107))
- Updated the `package-release` workflow to perform a `semantic-release --noop` operation to check and see what would happen if the release process continued. (see [#91](https://github.com/tektronix/python-package-ci-cd/issues/91))

---

## v1.5.3 (2024-12-04)

### Merged Pull Requests

- chore(gh-actions-deps): update dawidd6/action-download-artifact action to v7 in all dependant reusable workflows ([#259](https://github.com/tektronix/python-package-ci-cd/pull/259))
- chore(python-deps): update dependency mailbits to v0.2.2 in all dependant actions ([#258](https://github.com/tektronix/python-package-ci-cd/pull/258))
- chore(python-deps): update dependency fastjsonschema to v2.21.1 in all dependant actions ([#257](https://github.com/tektronix/python-package-ci-cd/pull/257))
- chore(python-deps): update dependency cryptography to v44 in all dependant actions ([#251](https://github.com/tektronix/python-package-ci-cd/pull/251))
- chore(python-deps): update dependency fastjsonschema to v2.21.0 in all dependant actions ([#252](https://github.com/tektronix/python-package-ci-cd/pull/252))
- chore(python-deps): update dependency tomli to v2.2.1 for actions/create_unique_testpypi_version and docs ([#254](https://github.com/tektronix/python-package-ci-cd/pull/254))
- docs: Remove section of contribution guide that duplicates a later section ([#256](https://github.com/tektronix/python-package-ci-cd/pull/256))
- chore(pre-commit-deps): pre-commit autoupdate ([#231](https://github.com/tektronix/python-package-ci-cd/pull/231))
- chore(python-deps): update dependency virtualenv to v20.28.0 in all dependant actions ([#249](https://github.com/tektronix/python-package-ci-cd/pull/249))
- chore(python-deps): update dependency pydantic to v2.10.2 in all dependant actions ([#250](https://github.com/tektronix/python-package-ci-cd/pull/250))
- chore(gh-actions-deps): update anchore/scan-action action to v5.3.0 in all dependant reusable workflows ([#247](https://github.com/tektronix/python-package-ci-cd/pull/247))
- chore(python-deps): update pydantic dependencies in all dependant actions ([#120](https://github.com/tektronix/python-package-ci-cd/pull/120))
- chore(python-deps): update dependency identify to v2.6.3 in all dependant actions ([#245](https://github.com/tektronix/python-package-ci-cd/pull/245))
- chore(python-deps): update dependency setuptools to v75.6.0 in all dependant actions ([#244](https://github.com/tektronix/python-package-ci-cd/pull/244))
- chore(gh-actions-deps): update actions/dependency-review-action action to v4.5.0 in dev workflows ([#242](https://github.com/tektronix/python-package-ci-cd/pull/242))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.17.8 in all dependant reusable workflows ([#241](https://github.com/tektronix/python-package-ci-cd/pull/241))
- chore(python-deps): update dependency toml-sort to v0.24.2 for actions/update_development_dependencies ([#240](https://github.com/tektronix/python-package-ci-cd/pull/240))
- chore(python-deps): update dependency toml-sort to v0.24.1 for actions/update_development_dependencies ([#239](https://github.com/tektronix/python-package-ci-cd/pull/239))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.0.7 in all dependant reusable workflows ([#238](https://github.com/tektronix/python-package-ci-cd/pull/238))
- chore(python-deps): update dependency toml-sort to v0.24.0 for actions/update_development_dependencies ([#237](https://github.com/tektronix/python-package-ci-cd/pull/237))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.5 in all dependant reusable workflows ([#236](https://github.com/tektronix/python-package-ci-cd/pull/236))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.0.2 in all dependant reusable workflows ([#235](https://github.com/tektronix/python-package-ci-cd/pull/235))
- chore(gh-actions-deps): update codecov/codecov-action action to v5.0.1 in all dependant reusable workflows ([#234](https://github.com/tektronix/python-package-ci-cd/pull/234))
- chore(gh-actions-deps): update codecov/codecov-action action to v5 in all dependant reusable workflows ([#233](https://github.com/tektronix/python-package-ci-cd/pull/233))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.4 in all dependant reusable workflows ([#232](https://github.com/tektronix/python-package-ci-cd/pull/232))
- chore(python-deps): update dependency pyright to v1.1.389 for dev ([#230](https://github.com/tektronix/python-package-ci-cd/pull/230))
- chore(python-deps): update dependency setuptools to v75.4.0 in all dependant actions ([#226](https://github.com/tektronix/python-package-ci-cd/pull/226))
- chore(python-deps): update dependency tomli to v2.1.0 for actions/create_unique_testpypi_version and docs ([#227](https://github.com/tektronix/python-package-ci-cd/pull/227))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.3 in all dependant reusable workflows ([#228](https://github.com/tektronix/python-package-ci-cd/pull/228))
- chore(python-deps): update dependency identify to v2.6.2 in all dependant actions ([#222](https://github.com/tektronix/python-package-ci-cd/pull/222))

### Changed

- Bumped dependency versions.

---

## v1.5.2 (2024-11-13)

### Merged Pull Requests

- chore: Update renovate config to include the new version of Python in the commit and Pull Request title ([#217](https://github.com/tektronix/python-package-ci-cd/pull/217))
- chore(python-deps): update dependency packaging to v24.2 in all dependant actions ([#211](https://github.com/tektronix/python-package-ci-cd/pull/211))
- Allow caller workflows to use pyproject.toml files as the source of the Python version ([#216](https://github.com/tektronix/python-package-ci-cd/pull/216))
- chore(python-deps): update dependency pyright to v1.1.388 for dev ([#214](https://github.com/tektronix/python-package-ci-cd/pull/214))
- Group Python version updates for Dockerfiles and pyproject.toml together ([#213](https://github.com/tektronix/python-package-ci-cd/pull/213))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.1 in all dependant reusable workflows ([#212](https://github.com/tektronix/python-package-ci-cd/pull/212))
- chore(docker-deps): update python:3.12-alpine docker digest to 5049c05 in all dependant actions ([#210](https://github.com/tektronix/python-package-ci-cd/pull/210))
- chore(docker-deps): update python:3.12-alpine docker digest to 72d7e22 in all dependant actions ([#209](https://github.com/tektronix/python-package-ci-cd/pull/209))
- chore(docker-deps): update python:3.12-alpine docker digest to 45447e9 in all dependant actions ([#208](https://github.com/tektronix/python-package-ci-cd/pull/208))
- chore(docker-deps): update python:3.12-alpine docker digest to 18e32de in all dependant actions ([#207](https://github.com/tektronix/python-package-ci-cd/pull/207))
- chore(docker-deps): update python:3.12-alpine docker digest to edd1d85 in all dependant actions ([#206](https://github.com/tektronix/python-package-ci-cd/pull/206))
- chore(pre-commit-deps): pre-commit autoupdate ([#195](https://github.com/tektronix/python-package-ci-cd/pull/195))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v1.4.4 in all dependant reusable workflows ([#200](https://github.com/tektronix/python-package-ci-cd/pull/200))
- chore(python-deps): update dependency cachecontrol to v0.14.1 in all dependant actions ([#199](https://github.com/tektronix/python-package-ci-cd/pull/199))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.17.7 in all dependant reusable workflows ([#197](https://github.com/tektronix/python-package-ci-cd/pull/197))
- chore(gh-actions-deps): update anchore/scan-action action to v5.2.1 in all dependant reusable workflows ([#198](https://github.com/tektronix/python-package-ci-cd/pull/198))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v2.10.0 in all dependant reusable workflows ([#196](https://github.com/tektronix/python-package-ci-cd/pull/196))
- chore(python-deps): update dependency pyright to v1.1.387 for dev ([#183](https://github.com/tektronix/python-package-ci-cd/pull/183))

### Added

- Added the ability for caller workflows for the `_reusable-test-docs.yml` and `_reusable-test-code.yml` workflows to specify to use the `pyproject.toml` file as the source of the Python version instead of always requiring a hard-coded Python version.

### Changed

- Bumped dependency versions.

---

## v1.5.1 (2024-11-04)

### Merged Pull Requests

- chore(gh-actions-deps): update actions/dependency-review-action action to v4.4.0 in dev workflows ([#191](https://github.com/tektronix/python-package-ci-cd/pull/191))
- chore(python-deps): update dependency pytest-cov to v6 for tests ([#194](https://github.com/tektronix/python-package-ci-cd/pull/194))
- chore(python-deps): update dependency setuptools to v75.3.0 in all dependant actions ([#192](https://github.com/tektronix/python-package-ci-cd/pull/192))
- chore(gh-actions-deps): update anchore/scan-action action to v5.2.0 in all dependant reusable workflows ([#193](https://github.com/tektronix/python-package-ci-cd/pull/193))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.17.6 in all dependant reusable workflows ([#190](https://github.com/tektronix/python-package-ci-cd/pull/190))
- chore(python-deps): update dependency virtualenv to v20.27.1 in all dependant actions ([#189](https://github.com/tektronix/python-package-ci-cd/pull/189))
- chore(gh-actions-deps): update crazy-max/ghaction-import-gpg action to v6.2.0 in all dependant reusable workflows ([#188](https://github.com/tektronix/python-package-ci-cd/pull/188))
- chore(gh-actions-deps): update actions/setup-python action to v5.3.0 in all dependant reusable workflows ([#187](https://github.com/tektronix/python-package-ci-cd/pull/187))
- chore(python-deps): update dependency rapidfuzz to v3.10.1 in all dependant actions ([#186](https://github.com/tektronix/python-package-ci-cd/pull/186))
- chore(gh-actions-deps): update actions/setup-node action to v4.1.0 in all dependant reusable workflows ([#185](https://github.com/tektronix/python-package-ci-cd/pull/185))
- chore(pre-commit-deps): pre-commit autoupdate ([#184](https://github.com/tektronix/python-package-ci-cd/pull/184))
- chore(gh-actions-deps): update github/codeql-action action to v3.27.0 in all dependant reusable workflows ([#182](https://github.com/tektronix/python-package-ci-cd/pull/182))
- chore(gh-actions-deps): update anchore/scan-action action to v5.1.0 in all dependant reusable workflows ([#181](https://github.com/tektronix/python-package-ci-cd/pull/181))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.17.5 in all dependant reusable workflows ([#179](https://github.com/tektronix/python-package-ci-cd/pull/179))
- chore(python-deps): update dependency pypi-simple to v1.6.1 for actions/create_unique_testpypi_version and actions/update_development_dependencies ([#178](https://github.com/tektronix/python-package-ci-cd/pull/178))
- chore(gh-actions-deps): update actions/cache action to v4.1.2 in all dependant reusable workflows ([#177](https://github.com/tektronix/python-package-ci-cd/pull/177))
- chore(gh-actions-deps): update actions/checkout action to v4.2.2 in all dependant reusable workflows ([#176](https://github.com/tektronix/python-package-ci-cd/pull/176))
- chore(python-deps): update dependency trove-classifiers to v2024.10.21.16 in all dependant actions ([#175](https://github.com/tektronix/python-package-ci-cd/pull/175))
- chore(python-deps): update dependency cryptography to v43.0.3 in all dependant actions ([#174](https://github.com/tektronix/python-package-ci-cd/pull/174))
- chore(gh-actions-deps): update dev workflow dependencies ([#173](https://github.com/tektronix/python-package-ci-cd/pull/173))

### Changed

- Bumped dependency versions.

---

## v1.5.0 (2024-10-23)

### Merged Pull Requests

- chore(python-deps): update dependency pre-commit to v4 for actions/update_development_dependencies and dev ([#145](https://github.com/tektronix/python-package-ci-cd/pull/145))
- chore(gh-actions-deps): update anchore/scan-action action to v5 in all dependant reusable workflows ([#169](https://github.com/tektronix/python-package-ci-cd/pull/169))
- chore(python-deps): update dependency virtualenv to v20.27.0 in all dependant actions ([#172](https://github.com/tektronix/python-package-ci-cd/pull/172))
- chore(python-deps): update dependency setuptools to v75.2.0 in all dependant actions ([#165](https://github.com/tektronix/python-package-ci-cd/pull/165))
- chore(python-deps): update dependency tomli-w to v1.1.0 for actions/create_unique_testpypi_version ([#166](https://github.com/tektronix/python-package-ci-cd/pull/166))
- chore(python-deps): update poetry dependencies in all dependant actions ([#171](https://github.com/tektronix/python-package-ci-cd/pull/171))
- chore(python-deps): update dependency charset-normalizer to v3.4.0 in all dependant actions ([#164](https://github.com/tektronix/python-package-ci-cd/pull/164))
- chore(python-deps): update dependency trove-classifiers to v2024.10.16 in all dependant actions ([#167](https://github.com/tektronix/python-package-ci-cd/pull/167))
- chore: Group all poetry dependencies together when updating dependencies ([#170](https://github.com/tektronix/python-package-ci-cd/pull/170))
- chore(python-deps): update dependency pyright to v1.1.385 for dev ([#162](https://github.com/tektronix/python-package-ci-cd/pull/162))
- chore(python-deps): update dependency build to v1.2.2.post1 in all dependant actions ([#146](https://github.com/tektronix/python-package-ci-cd/pull/146))
- chore(gh-actions-deps): update anchore/sbom-action action to v0.17.4 in all dependant reusable workflows ([#155](https://github.com/tektronix/python-package-ci-cd/pull/155))
- Enable skipping pre-commit hook repos during development dependency update workflow and action ([#158](https://github.com/tektronix/python-package-ci-cd/pull/158))
- chore(python-deps): update dependency distlib to v0.3.9 in all dependant actions ([#157](https://github.com/tektronix/python-package-ci-cd/pull/157))
- chore(gh-actions-deps): update actions/upload-artifact action to v4.4.3 in all dependant reusable workflows ([#149](https://github.com/tektronix/python-package-ci-cd/pull/149))
- chore(python-deps): update dependency pkginfo to v1.11.2 in all dependant actions ([#159](https://github.com/tektronix/python-package-ci-cd/pull/159))
- chore(gh-actions-deps): update actions/checkout action to v4.2.1 in dev workflows ([#148](https://github.com/tektronix/python-package-ci-cd/pull/148))
- chore(docker-deps): update python:3.12-alpine docker digest to 38e179a in all dependant actions ([#153](https://github.com/tektronix/python-package-ci-cd/pull/153))
- chore(gh-actions-deps): update actions/cache action to v4.1.1 in all dependant reusable workflows ([#154](https://github.com/tektronix/python-package-ci-cd/pull/154))
- chore(gh-actions-deps): update actions/checkout action to v4.2.1 in all dependant reusable workflows ([#147](https://github.com/tektronix/python-package-ci-cd/pull/147))
- chore(gh-actions-deps): update github/codeql-action action to v3.26.13 in all dependant reusable workflows ([#150](https://github.com/tektronix/python-package-ci-cd/pull/150))
- Install LTS node during reusable testing workflow ([#152](https://github.com/tektronix/python-package-ci-cd/pull/152))
- chore(gh-actions-deps): update actions/cache action to v4.1.0 in all dependant reusable workflows ([#144](https://github.com/tektronix/python-package-ci-cd/pull/144))
- chore(gh-actions-deps): update github/codeql-action action to v3.26.11 in all dependant reusable workflows ([#143](https://github.com/tektronix/python-package-ci-cd/pull/143))
- chore(pre-commit-deps): pre-commit autoupdate ([#142](https://github.com/tektronix/python-package-ci-cd/pull/142))
- chore(python-deps): update dependency tomli to v2.0.2 for actions/create_unique_testpypi_version and docs ([#140](https://github.com/tektronix/python-package-ci-cd/pull/140))
- chore(gh-actions-deps): update codecov/codecov-action action to v4.6.0 in all dependant reusable workflows ([#139](https://github.com/tektronix/python-package-ci-cd/pull/139))
- chore(gh-actions-deps): update github/codeql-action action to v3.26.10 in all dependant reusable workflows ([#138](https://github.com/tektronix/python-package-ci-cd/pull/138))
- docs: Update changelog to address mdformat issues ([#137](https://github.com/tektronix/python-package-ci-cd/pull/137))

### Added

- Added a new `pre-commit-repo-update-skip-list` input parameter to the `update_development_dependencies` action and the `_reusable-update-python-and-pre-commit-dependencies.yml` workflow to allow users to skip updating specific `pre-commit` hooks.

### Changed

- Bumped dependency versions.

---

## v1.4.1 (2024-10-04)

### Merged Pull Requests

- chore(python-deps): update dependency pyproject-hooks to v1.2.0 in all dependant actions ([#136](https://github.com/tektronix/python-package-ci-cd/pull/136))
- chore(python-deps): update dependency pyright to v1.1.383 for dev ([#135](https://github.com/tektronix/python-package-ci-cd/pull/135))
- chore(gh-actions-deps): update python-semantic-release/python-semantic-release action to v9.9.0 in all dependant reusable workflows ([#134](https://github.com/tektronix/python-package-ci-cd/pull/134))
- chore(gh-actions-deps): update python-semantic-release/python-semantic-release action to v9.8.9 in all dependant reusable workflows ([#131](https://github.com/tektronix/python-package-ci-cd/pull/131))
- chore(gh-actions-deps): update actions/checkout action to v4.2.0 in all dependant reusable workflows ([#126](https://github.com/tektronix/python-package-ci-cd/pull/126))
- chore(python-deps): update dependency virtualenv to v20.26.6 in all dependant actions ([#133](https://github.com/tektronix/python-package-ci-cd/pull/133))
- chore(gh-actions-deps): update actions/checkout action to v4.2.0 in dev workflows ([#127](https://github.com/tektronix/python-package-ci-cd/pull/127))
- chore(python-deps): update dependency pyright to v1.1.382.post1 for dev ([#132](https://github.com/tektronix/python-package-ci-cd/pull/132))
- chore(docker-deps): update python:3.12-alpine docker digest to e75de17 in all dependant actions ([#130](https://github.com/tektronix/python-package-ci-cd/pull/130))
- chore(docker-deps): update python:3.12-alpine docker digest to 6666ea3 in all dependant actions ([#129](https://github.com/tektronix/python-package-ci-cd/pull/129))
- chore(pre-commit-deps): pre-commit autoupdate ([#117](https://github.com/tektronix/python-package-ci-cd/pull/117))
- chore(python-deps): update dependency pyright to v1.1.382.post0 for dev ([#125](https://github.com/tektronix/python-package-ci-cd/pull/125))
- chore(python-deps): update dependency pyright to v1.1.382 for dev ([#124](https://github.com/tektronix/python-package-ci-cd/pull/124))
- chore(gh-actions-deps): update github/codeql-action action to v3.26.9 in all dependant reusable workflows ([#123](https://github.com/tektronix/python-package-ci-cd/pull/123))
- chore(python-deps): update dependency rapidfuzz to v3.10.0 in all dependant actions ([#122](https://github.com/tektronix/python-package-ci-cd/pull/122))
- Update automerge of pre-commit to use the squash strategy ([#121](https://github.com/tektronix/python-package-ci-cd/pull/121))
- chore(gh-actions-deps): update actions/setup-node action to v4.0.4 in all dependant reusable workflows ([#119](https://github.com/tektronix/python-package-ci-cd/pull/119))
- chore(gh-actions-deps): update github/codeql-action action to v3.26.8 in all dependant reusable workflows ([#118](https://github.com/tektronix/python-package-ci-cd/pull/118))
- chore(python-deps): update dependency pyright to v1.1.381 for dev ([#116](https://github.com/tektronix/python-package-ci-cd/pull/116))
- chore(python-deps): update dependency virtualenv to v20.26.5 in all dependant actions ([#115](https://github.com/tektronix/python-package-ci-cd/pull/115))
- chore(python-deps): update dependency platformdirs to v4.3.6 in all dependant actions ([#113](https://github.com/tektronix/python-package-ci-cd/pull/113))
- chore(python-deps): update dependency filelock to v3.16.1 in all dependant actions ([#114](https://github.com/tektronix/python-package-ci-cd/pull/114))
- chore(python-deps): update pydantic dependencies in all dependant actions ([#112](https://github.com/tektronix/python-package-ci-cd/pull/112))
- chore(python-deps): update dependency setuptools to v75 in all dependant actions ([#111](https://github.com/tektronix/python-package-ci-cd/pull/111))
- chore(python-deps): update dependency idna to v3.10 in all dependant actions ([#110](https://github.com/tektronix/python-package-ci-cd/pull/110))
- chore(python-deps): update dependency setuptools to v74.1.3 in all dependant actions ([#108](https://github.com/tektronix/python-package-ci-cd/pull/108))
- chore(python-deps): update dependency identify to v2.6.1 in all dependant actions ([#106](https://github.com/tektronix/python-package-ci-cd/pull/106))
- chore(python-deps): update dependency idna to v3.9 in all dependant actions ([#104](https://github.com/tektronix/python-package-ci-cd/pull/104))
- chore(python-deps): update dependency trove-classifiers to v2024.9.12 in all dependant actions ([#105](https://github.com/tektronix/python-package-ci-cd/pull/105))
- Enable automerge for pre commit hook updates ([#102](https://github.com/tektronix/python-package-ci-cd/pull/102))
- chore(python-deps): update dependency platformdirs to v4.3.3 in all dependant actions ([#103](https://github.com/tektronix/python-package-ci-cd/pull/103))
- chore(gh-actions-deps): update github/codeql-action action to v3.26.7 in all dependant reusable workflows ([#101](https://github.com/tektronix/python-package-ci-cd/pull/101))
- chore(python-deps): update dependency urllib3 to v2.2.3 in all dependant actions ([#98](https://github.com/tektronix/python-package-ci-cd/pull/98))
- chore(python-deps): update dependency pyright to v1.1.380 for dev ([#96](https://github.com/tektronix/python-package-ci-cd/pull/96))
- chore(python-deps): update dependency msgpack to v1.1.0 in all dependant actions ([#95](https://github.com/tektronix/python-package-ci-cd/pull/95))
- chore(docker-deps): update python:3.12-alpine docker digest to 7130f75 in all dependant actions ([#94](https://github.com/tektronix/python-package-ci-cd/pull/94))

### Changed

- Bumped dependency versions.

---

## v1.4.0 (2024-09-11)

### Merged Pull Requests

- feat: Enable importing the built package during the `package-build` workflow ([#93](https://github.com/tektronix/python-package-ci-cd/pull/93))
- ci: Update the automated release schedule to trigger a patch release on the 4th of every month ([#90](https://github.com/tektronix/python-package-ci-cd/pull/90))
- chore(docker-deps): update python:3.12-alpine docker digest to e0e4d3d in all dependant actions ([#89](https://github.com/tektronix/python-package-ci-cd/pull/89))
- ci: Allow automatic merging of digest updates ([#88](https://github.com/tektronix/python-package-ci-cd/pull/88))
- ci: Automatically approve pre-commit-ci autoupdate PRs ([#86](https://github.com/tektronix/python-package-ci-cd/pull/86))

### Added

- Updated the `_reusable-package-build.yml` file to include a step that will test importing the built package to check for any missing dependencies.
    - IMPORTANT: This workflow now requires the `package-name` input be the python-importable name of the package to be built, e.g. `python -c "import package_name"`.

### Changed

- Bumped dependency versions.

---

## v1.3.0 (2024-09-09)

### Merged Pull Requests

- Enhance find_unreleased_changelog_items action to check for merged PRs ([#74](https://github.com/tektronix/python-package-ci-cd/pull/74))
- Update package-release workflow to prevent marking the workflow as failed if the deployment is rejected ([#84](https://github.com/tektronix/python-package-ci-cd/pull/84))
- chore(gh-actions-deps): update hynek/build-and-inspect-python-package action to v2.9.0 in all dependant reusable workflows ([#83](https://github.com/tektronix/python-package-ci-cd/pull/83))
- chore(python-deps): update pydantic dependencies in all dependant actions ([#70](https://github.com/tektronix/python-package-ci-cd/pull/70))
- chore(python-deps): update dependency platformdirs to v4.3.2 in all dependant actions ([#82](https://github.com/tektronix/python-package-ci-cd/pull/82))
- chore(python-deps): update dependency more-itertools to v10.5.0 in all dependant actions ([#66](https://github.com/tektronix/python-package-ci-cd/pull/66))
- chore(python-deps): update dependency platformdirs to v4.3.1 in all dependant actions ([#80](https://github.com/tektronix/python-package-ci-cd/pull/80))
- chore(python-deps): update dependency virtualenv to v20.26.4 in all dependant actions ([#81](https://github.com/tektronix/python-package-ci-cd/pull/81))
- chore(python-deps): update dependency filelock to v3.16.0 in all dependant actions ([#79](https://github.com/tektronix/python-package-ci-cd/pull/79))
- chore(docker-deps): update python:3.12-alpine docker digest to bb5d0ac in all dependant actions ([#77](https://github.com/tektronix/python-package-ci-cd/pull/77))
- chore(python-deps): update dependency build to v1.2.2 in all dependant actions ([#76](https://github.com/tektronix/python-package-ci-cd/pull/76))
- test: Properly test the find_unreleased_changelog_items action ([#73](https://github.com/tektronix/python-package-ci-cd/pull/73))
- chore(gh-actions-deps): update actions/attest-build-provenance action to v1.4.3 in all dependant reusable workflows ([#72](https://github.com/tektronix/python-package-ci-cd/pull/72))
- ci: Add workflow to automatically approve renovate PRs that can be automerged to enable automatic updates of dependencies ([#71](https://github.com/tektronix/python-package-ci-cd/pull/71))
- Automate the release process trigger weekly ([#68](https://github.com/tektronix/python-package-ci-cd/pull/68))
- chore(gh-actions-deps): update python-semantic-release dependencies to v9.8.8 in all dependant reusable workflows ([#38](https://github.com/tektronix/python-package-ci-cd/pull/38))
- chore(python-deps): update dependency setuptools to v74.1.2 in all dependant actions ([#64](https://github.com/tektronix/python-package-ci-cd/pull/64))
- chore(python-deps): update dependency pypi-simple to v1.6.0 for actions/create_unique_testpypi_version and actions/update_development_dependencies ([#45](https://github.com/tektronix/python-package-ci-cd/pull/45))
- chore(python-deps): update dependency codespell to v2 for docs ([#57](https://github.com/tektronix/python-package-ci-cd/pull/57))
- chore(python-deps): update dependency poetry-plugin-export to v1.8.0 for actions/update_development_dependencies and dev ([#44](https://github.com/tektronix/python-package-ci-cd/pull/44))
- chore(python-deps): update dependency certifi to v2024.8.30 in all dependant actions ([#59](https://github.com/tektronix/python-package-ci-cd/pull/59))
- chore(docker-deps): update python:3.12-alpine docker digest to aeff643 in all dependant actions ([#50](https://github.com/tektronix/python-package-ci-cd/pull/50))
- chore(python-deps): update dependency rapidfuzz to v3.9.7 in all dependant actions ([#56](https://github.com/tektronix/python-package-ci-cd/pull/56))
- test: Test against macOS as well to catch any bugs when updating dependencies ([#58](https://github.com/tektronix/python-package-ci-cd/pull/58))
- chore(python-deps): update dependency cffi to v1.17.1 in all dependant actions ([#55](https://github.com/tektronix/python-package-ci-cd/pull/55))
- chore(gh-actions-deps): update actions/checkout action to v4.1.7 in all dependant reusable workflows ([#52](https://github.com/tektronix/python-package-ci-cd/pull/52))
- chore(python-deps): update dependency pyright to v1.1.379 for dev ([#49](https://github.com/tektronix/python-package-ci-cd/pull/49))
- chore(gh-actions-deps): update anchore/scan-action action to v4.1.2 in all dependant reusable workflows ([#53](https://github.com/tektronix/python-package-ci-cd/pull/53))
- chore(gh-actions-deps): update dev workflow dependencies ([#54](https://github.com/tektronix/python-package-ci-cd/pull/54))
- Update Renovate config ([#51](https://github.com/tektronix/python-package-ci-cd/pull/51))
- chore(docker-deps): pin python docker tag to c2f41e6 ([#37](https://github.com/tektronix/python-package-ci-cd/pull/37))
- chore(python-deps): update dependency tomli to v2.0.1 for the create_unique_testpypi_version group(s) ([#39](https://github.com/tektronix/python-package-ci-cd/pull/39))
- chore(config): migrate renovate config ([#42](https://github.com/tektronix/python-package-ci-cd/pull/42))
- chore: Configure Renovate ([#36](https://github.com/tektronix/python-package-ci-cd/pull/36))
- gh-actions(deps): Bump the gh-actions-dependencies group across 2 directories with 2 updates ([#33](https://github.com/tektronix/python-package-ci-cd/pull/33))
- fix: Check out the repo before trying to run local actions ([#34](https://github.com/tektronix/python-package-ci-cd/pull/34))
- Add comments with version numbers to the pinned versions of GitHub Actions in the reusable workflows ([#31](https://github.com/tektronix/python-package-ci-cd/pull/31))

### Added

- Added the ability for the `update_development_dependencies` action to accept a comma-separated, multiline string
- Added all PRs merged since the last release to the job summary for the release workflow

### Changed

- Bumped dependency versions.
- Changed the `_reusable-update-python-and-pre-commit-dependencies.yml` workflow to no longer only work on PRs from Dependabot, users will now need to apply any conditional login in the calling workflow.
- Updated the `_reusable-update-python-and-pre-commit-dependencies.yml` workflow to allow using [`renovate`](https://docs.renovatebot.com/) instead of Dependabot to update dependencies.
- Updated the `_reusable-package-release.yml` workflow to not show as failed if the `bump-release` deployment is rejected by a reviewer.
- Updated the `find_unreleased_changelog_items` action to check for merged PRs since the last release and fail if none are found.

---

## v1.2.0 (2024-08-30)

### Merged Pull Requests

- feat: Add an action that can be used to fetch a PR number ([#32](https://github.com/tektronix/python-package-ci-cd/pull/32))
- gh-actions(deps): Bump github/codeql-action ([#30](https://github.com/tektronix/python-package-ci-cd/pull/30))
- Build a documentation site with mkdocs to allow testing more reusable workflows ([#28](https://github.com/tektronix/python-package-ci-cd/pull/28))

### Added

- Added an action that can be used to fetch a PR number based on the `head_sha`.

### Changed

- Converted all references to third-party Actions used in Reusable Workflows from tags to SHAs to ensure that the workflows are stable and do not change unexpectedly.

---

## v1.1.1 (2024-08-28)

### Merged Pull Requests

- fix: Add a checkout step to make sure the python version can be determined from the pyproject.toml file ([#27](https://github.com/tektronix/python-package-ci-cd/pull/27))

### Fixed

- Fixed a bug in the `_reusable-package-testpypi.yml` workflow that prevented the package
    installation job from running properly by first performing a checkout of the repository
    before trying to read the `pyproject.toml` file in the repo to determine the correct Python version to use.

---

## v1.1.0 (2024-08-28)

### Merged Pull Requests

- fix: Allow the PyPI publishing workflows to be used as reusable workflows by requiring a token for uploading the package ([#26](https://github.com/tektronix/python-package-ci-cd/pull/26))
- ci: Update pre-commit hook to run properly without needing docker installed ([#25](https://github.com/tektronix/python-package-ci-cd/pull/25))
- docs: Fix changelog formatting ([#24](https://github.com/tektronix/python-package-ci-cd/pull/24))

### Changed

- Updated the `_reusable-package-testpypi.yml` and `_reusable-package-release.yml` workflows to use a token for uploading Python packages to TestPyPI and PyPI.

---

## v1.0.3 (2024-08-28)

### Merged Pull Requests

- fix: Removed duplicate step ID from reusable-package-testpypi.yml ([#23](https://github.com/tektronix/python-package-ci-cd/pull/23))
- docs: Fix URLs to point to the correct repository ([#22](https://github.com/tektronix/python-package-ci-cd/pull/22))

### Fixed

- Fixed the `_reusable-package-testpypi.yml` workflow by removing a duplicate step ID that caused the workflow to be unusable

---

## v1.0.2 (2024-08-27)

### Merged Pull Requests

- Update build script to properly add changed files to git during the release process ([#21](https://github.com/tektronix/python-package-ci-cd/pull/21))

### Fixed

- Actually fixed the issue with the semantic-release configuration preventing updated files with each new release version from being properly updated in the repo as a part of the release.

---

## v1.0.1 (2024-08-27)

### Merged Pull Requests

- docs: Update changelog with incoming change notes on python-semantic-release config updates ([#20](https://github.com/tektronix/python-package-ci-cd/pull/20))
- chore: Update all pinned versions of python-package-ci-cd to v1.0.0 ([#19](https://github.com/tektronix/python-package-ci-cd/pull/19))

### Fixed

- Fixed an issue with the semantic-release configuration preventing updated files with each new release version from being properly updated in the repo as a part of the release.

---

## v1.0.0 (2024-08-27)

### Added

- Added a reusable workflow to check the Python API for breaking changes: [`check-api-for-breaking-changes.yml`](./workflows/check-api-for-breaking-changes.md)
- Added a reusable workflow to perform CodeQL analysis: [`codeql-analysis.yml`](./workflows/codeql-analysis.md)
- Added a reusable workflow to enforce Open-Source community standards: [`enforce-community-standards.yml`](./workflows/enforce-community-standards.md)
- Added a reusable workflow to build a Python package: [`package-build.yml`](./workflows/package-build.md)
- Added a reusable workflow to upload a Python package to TestPyPI: [`package-testpypi.yml`](./workflows/package-testpypi.md)
- Added a reusable workflow to publish API comparison results as a Pull Request comment: [`publish-api-comparison.yml`](./workflows/publish-api-comparison.md)
- Added a reusable workflow to publish test results as a Pull Request comment: [`publish-test-results.yml`](./workflows/publish-test-results.md)
- Added a reusable workflow to create a Software Bill of Materials (SBOM) and scan it: [`sbom-scan.yml`](./workflows/sbom-scan.md)
- Added a reusable workflow to run tests and linting against Python package code: [`test-code.yml`](./workflows/test-code.md)
- Added a reusable workflow to run documentation builds and tests for a Python package: [`test-docs.yml`](./workflows/test-docs.md)
- Added a reusable workflow to update Python and `pre-commit` dependencies: [`update-python-and-pre-commit-dependencies.yml`](./workflows/update-python-and-pre-commit-dependencies.md)
