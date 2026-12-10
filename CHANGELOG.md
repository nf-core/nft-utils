# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- [#144](https://github.com/nf-core/nft-utils/pull/144) `nfcoreUnlink()` does not fail on a missing library or modules directory, so it works in `cleanup` blocks during `nf-test --dry-run` (@maxulysse)

## [2.0.0]

### Added

- [#106](https://github.com/nf-core/nft-utils/pull/106) `sanitizeOutput()` accepts record field names in `unstableKeys`, `ignoreKeys`, `readsMD5Keys`, `variantsMD5Keys` and `tableMD5Keys`, for the record outputs of typed processes (@pinin4fjords)
- [#111](https://github.com/nf-core/nft-utils/pull/111) Add `excludeLines()` to read a file without given line numbers or content (@maxulysse)
- [#114](https://github.com/nf-core/nft-utils/pull/114) `extract()` decompresses plain gzip files, such as `genome.fa.gz` (@maxulysse)
- [#114](https://github.com/nf-core/nft-utils/pull/114) `extract()` option `path` returns a file or folder from the extracted archive (@maxulysse)
- [#115](https://github.com/nf-core/nft-utils/pull/115) `getAllFilesFromPath()` option `relative: false` returns local files (@maxulysse)
- [#124](https://github.com/nf-core/nft-utils/pull/124) `extract()` decompresses plain xz files, such as `genome.fa.xz` (@maxulysse)

### Changed

- [#107](https://github.com/nf-core/nft-utils/pull/107) Simplify `sanitizeOutput()` internals; output is unchanged (@maxulysse)
- [#105](https://github.com/nf-core/nft-utils/pull/105) `removeNextflowVersion()`, `removeFromYamlMap()` and `readYamlFile()` throw on missing files (@maxulysse)
- [#105](https://github.com/nf-core/nft-utils/pull/105) `nfcoreInstall()` throws when a module fails to install (@maxulysse)
- [#105](https://github.com/nf-core/nft-utils/pull/105) `nfcoreLink()`, `nfcoreUnlink()` and `nfcoreDeleteLibrary()` throw instead of only warning (@maxulysse)
- [#116](https://github.com/nf-core/nft-utils/pull/116) `filterNextflowOutput()` matches `ignore` and `include` against lines without ANSI codes (@maxulysse)
- [#121](https://github.com/nf-core/nft-utils/pull/121) Named options and `nfcoreInstall()` module keys reject unknown names and wrong value types (@maxulysse)
- [#125](https://github.com/nf-core/nft-utils/pull/125) `removeNextflowVersion()` and `removeFromYamlMap()` read versions as strings, so `1.10` stays `1.10` (@maxulysse)
- [#126](https://github.com/nf-core/nft-utils/pull/126) `listToMD5()` joins values with newlines, so `["ab"]` and `["a", "b"]` differ (@maxulysse)
- [#127](https://github.com/nf-core/nft-utils/pull/127) String options reject values other than strings, `File`s and `Path`s (@maxulysse)
- [#133](https://github.com/nf-core/nft-utils/pull/133) Simplify `nfcoreLink()` and `nfcoreUnlink()` internals; `nfcoreUnlink()` fails on unreadable directories (@maxulysse)
- [#135](https://github.com/nf-core/nft-utils/pull/135) `filterNextflowOutput()` throws on an invalid `additionalPatterns` regex instead of skipping it (@maxulysse)
- [#137](https://github.com/nf-core/nft-utils/pull/137) Simplify `TableUtils` internals with a Java record; output is unchanged (@maxulysse)
- [#138](https://github.com/nf-core/nft-utils/pull/138) Simplify `filterNextflowOutput()` internals; output is unchanged (@maxulysse)

### Deprecated

- [#118](https://github.com/nf-core/nft-utils/pull/118) `getAllFilesFromDir()`, replaced by `getAllFilesFromPath()`; it prints a warning (@maxulysse)
- [#127](https://github.com/nf-core/nft-utils/pull/127) `downloadFromS3()` overload with named options, which ignores them; it prints a warning (@maxulysse)

### Removed

- [#121](https://github.com/nf-core/nft-utils/pull/121) `downloadFromS3()` overload with named options, which ignored them; restored as deprecated in #127 (@maxulysse)

### Fixed

- [#104](https://github.com/nf-core/nft-utils/pull/104) `filterNextflowOutput()` replaces the whole work directory hash with `[NFT_HASH]` (@maxulysse)
- [#104](https://github.com/nf-core/nft-utils/pull/104) `filterNextflowOutput()` removes `Downloading plugin` lines and container cache warnings (@maxulysse)
- [#109](https://github.com/nf-core/nft-utils/pull/109) `sanitizeOutput()` keeps unnamed outputs instead of dropping them (@maxulysse)
- [#110](https://github.com/nf-core/nft-utils/pull/110) Docs: `relative: true` paths are strings, so `*.name` does not apply (@maxulysse)
- [#105](https://github.com/nf-core/nft-utils/pull/105) `nfcoreInstall()` no longer hangs when `nf-core` asks a question (@maxulysse)
- [#105](https://github.com/nf-core/nft-utils/pull/105) `nfcoreInstall()` runs `nf-core` without a shell, so paths with spaces work (@maxulysse)
- [#105](https://github.com/nf-core/nft-utils/pull/105) `nfcoreDeleteLibrary()` and `extract()` cleanup no longer delete through symlinks (@maxulysse)
- [#119](https://github.com/nf-core/nft-utils/pull/119) `extract()` and `downloadFromS3()` download URLs with `?` or `*` (@maxulysse)
- [#120](https://github.com/nf-core/nft-utils/pull/120) `getAllFilesFromPath()` and `getAllFilesFromDir()` follow symlinked directories, skipping loops (@maxulysse)
- [#120](https://github.com/nf-core/nft-utils/pull/120) Globs starting with `**/` also match at the top level, in `sanitizeOutput()` too (@maxulysse)
- [#120](https://github.com/nf-core/nft-utils/pull/120) `getAllFilesFromPath()` lists S3 directories with `includeDir`, without trailing `/` (@maxulysse)
- [#120](https://github.com/nf-core/nft-utils/pull/120) `getAllFilesFromChannel()` reads typed process records (@maxulysse)
- [#120](https://github.com/nf-core/nft-utils/pull/120) `getRelativePath()` accepts path strings (@maxulysse)
- [#121](https://github.com/nf-core/nft-utils/pull/121) Named options and `nfcoreInstall()` modules accept Groovy strings such as `"${x}"` (@maxulysse)
- [#122](https://github.com/nf-core/nft-utils/pull/122) `sanitizeOutput()` treats only absolute paths as outputs and keeps empty strings (@maxulysse)
- [#122](https://github.com/nf-core/nft-utils/pull/122) `sanitizeOutput()` no longer fails on values that are not valid paths (@maxulysse)
- [#127](https://github.com/nf-core/nft-utils/pull/127) Named options accept `File` and `Path` list items, Groovy string names and `Long` integers (@maxulysse)
- [#128](https://github.com/nf-core/nft-utils/pull/128) `filterNextflowOutput()` replaces the run name when the launching line is filtered out or `keepAnsi` is set (@maxulysse)
- [#129](https://github.com/nf-core/nft-utils/pull/129) `nfcoreLink()` links a library given as a relative path (@maxulysse)
- [#129](https://github.com/nf-core/nft-utils/pull/129) `nfcoreLink()` fails instead of writing into a folder linked to another library (@maxulysse)
- [#130](https://github.com/nf-core/nft-utils/pull/130) `downloadFromS3()` downloads into its own temporary directory, not a shared `/tmp` path (@maxulysse)
- [#131](https://github.com/nf-core/nft-utils/pull/131) `sanitizeOutput()` MD5 keys hash only absolute output files, and no longer fail on invalid paths (@maxulysse)
- [#131](https://github.com/nf-core/nft-utils/pull/131) `variantsMD5Keys` no longer hashes BCF files, as documented (@maxulysse)
- [#132](https://github.com/nf-core/nft-utils/pull/132) `tableMD5Keys` reads leading comments, short rows, gzipped and non-UTF-8 tables (@maxulysse)
- [#132](https://github.com/nf-core/nft-utils/pull/132) `tableMD5Keys` keeps floats too large to round instead of capping them (@maxulysse)
- [#134](https://github.com/nf-core/nft-utils/pull/134) `getAllFilesFromPath()` throws on a path that is not a directory (@maxulysse)
- [#136](https://github.com/nf-core/nft-utils/pull/136) `filterNextflowOutput()` keeps repeated unsorted lines, so snapshots with them change (@maxulysse)
- [#139](https://github.com/nf-core/nft-utils/pull/139) `listToMD5()` hashes `null` items as `null` instead of failing (@maxulysse)
- [#140](https://github.com/nf-core/nft-utils/pull/140) Docs: `removeNextflowVersion()` and `removeFromYamlMap()` sort only top-level sections and their keys (@maxulysse)

## [1.3.0]

### Added

- [#90](https://github.com/nf-core/nft-utils/pull/90) Implement the `additionalPatterns` option of `filterNextflowOutput()`: matches of each regex are removed from every line (previously the option was accepted but ignored) (@maxulysse)

### Changed

- [#90](https://github.com/nf-core/nft-utils/pull/90) Split `Methods.java` into focused utility classes (`HashUtils`, `YamlUtils`, `ArchiveDownloader`, `FileTraversalUtils`, `NextflowOutputFilter`); public method names and parameters are unchanged (@maxulysse)
- [#90](https://github.com/nf-core/nft-utils/pull/90) `curlAndExtract()` throws `IOException` when the download or extraction fails, instead of logging and continuing; it downloads with `curl --fail` to a temporary file first, so HTTP errors and truncated transfers fail too (@maxulysse)
- [#90](https://github.com/nf-core/nft-utils/pull/90) `curlAndExtract()` accepts the `compression` type in any case, and URLs ending in `.tar.gzip`, `.tar.bzip2`, `.tgzip` or `.tbzip2` (@maxulysse)
- [#90](https://github.com/nf-core/nft-utils/pull/90) `listToMD5()` no longer declares `NoSuchAlgorithmException`, as every Java platform supports MD5 (@maxulysse)
- [#99](https://github.com/nf-core/nft-utils/pull/99) Build, test and release with mise tools and tasks, replacing `build.sh`, `test.sh`, `bump-version.sh` and `environment.yml` (see `docs/CONTRIBUTING.md`) (@maxulysse)
- [#99](https://github.com/nf-core/nft-utils/pull/99) Test against Nextflow `26.04.9` (minimum, was `26.01.1-edge`) and the latest release, on Java 21 only (was 17 and 21) (@maxulysse)
- [#100](https://github.com/nf-core/nft-utils/pull/100) Compile for Java 17 (was 11), the minimum Java of Nextflow `26.04.9` (@maxulysse)
- [#101](https://github.com/nf-core/nft-utils/pull/101) Lint with `maven-checkstyle-plugin` `3.6.0` (was `3.0.0`), which parses Java 17 syntax such as switch rules (@maxulysse)
- [#102](https://github.com/nf-core/nft-utils/pull/102) Rename `curlAndExtract()` to `extract()`, with optional named arguments `extractDir` (default: a temporary directory deleted when nf-test exits) and `compression`; it returns the extraction directory and rejects unknown options (@maxulysse)
- [#102](https://github.com/nf-core/nft-utils/pull/102) `extract()` reads local paths and `file://` URLs in place, and downloads other URLs, `s3://` included, with `nextflow fs cp` instead of `curl` (@maxulysse)
- [#102](https://github.com/nf-core/nft-utils/pull/102) Rename `ArchiveDownloader` to `ArchiveExtractor` (@maxulysse)

### Deprecated

- [#102](https://github.com/nf-core/nft-utils/pull/102) `curlAndExtract()`, replaced by `extract()`; it still works, but prints a warning (@maxulysse)

### Fixed

- [#90](https://github.com/nf-core/nft-utils/pull/90) Docs: add `additionalPatterns`, fix the `filterNextflowOutput()` placeholders and sorted lines, and replace the `noSignRequest` option of `downloadFromS3()`, which never existed, with a note that public buckets need no credentials (@maxulysse)
- [#90](https://github.com/nf-core/nft-utils/pull/90) Replace raw types in public API signatures with generic types (@maxulysse)
- [#90](https://github.com/nf-core/nft-utils/pull/90) `getAllFilesFromPath()` on S3 and `downloadFromS3()` no longer leave the stderr of `aws`/`nextflow` unread, which could hang the call; `downloadFromS3()` errors now include that stderr (@maxulysse)
- [#99](https://github.com/nf-core/nft-utils/pull/99) Run the JUnit tests during the Maven build: pin `maven-surefire-plugin` to 3.5.4, the default 2.12.4 cannot run JUnit 5 and reported `Tests run: 0` (@maxulysse)

## [1.2.1]

### Added

- [#93](https://github.com/nf-core/nft-utils/pull/93) Add `tableRemoveComments` opt-in option to remove leading lines starting with `#` (@LouisLeNezet)

### Fixed

- [#91](https://github.com/nf-core/nft-utils/pull/91) Use `tableMD5Keys` and `normalizeTable` instead of `csvMD5Keys` and `normalizeCsv` (@LouisLeNezet)

## [1.2.0]

### Added

- [#86](https://github.com/nf-core/nft-utils/pull/86) Add `csvMD5Keys` for `sanitizeOutput` to hash normalized CSV content (@LouisLeNezet)

### Changed

- [#88](https://github.com/nf-core/nft-utils/pull/88) Clean up documentation prose, add feature list to README, standardize CHANGELOG (@maxulysse)

### Fixed

- [#85](https://github.com/nf-core/nft-utils/pull/85) Fix empty value usage in `sanitizeOutput()`. See [#84](https://github.com/nf-core/nft-utils/issues/84) (@LouisLeNezet)

## [1.1.1]

### Fixed

- [#83](https://github.com/nf-core/nft-utils/pull/83) Use `unstablePatterns` and `ignorePatterns` instead of `unstablePattern` and `ignorePattern` (@LouisLeNezet)

## [1.1.0]

### Added

- [#75](https://github.com/nf-core/nft-utils/pull/75) Add `ignoreKeys` for `sanitizeOutput` and key presence check (@LouisLeNezet)
- [#76](https://github.com/nf-core/nft-utils/pull/76) Add `readsMD5Keys` and `variantsMD5Keys` for `sanitizeOutput` to hash reads and variants separately (@LouisLeNezet)
- [#77](https://github.com/nf-core/nft-utils/pull/77) Add `unstablePattern` and `ignorePattern` to `sanitizeOutput` for glob-based filtering (@LouisLeNezet)

### Fixed

- [#74](https://github.com/nf-core/nft-utils/pull/74) Fix `unstableKeys` usage for `sanitizeOutput` when a folder is passed (@LouisLeNezet)
- [#78](https://github.com/nf-core/nft-utils/pull/78) Fix linting with `mvn checkstyle:check` and restructure folders (@LouisLeNezet)
- [#79](https://github.com/nf-core/nft-utils/pull/79) Use glob patterns instead of regex for `ignorePattern` and `unstablePattern` (@LouisLeNezet)
- [#80](https://github.com/nf-core/nft-utils/pull/80) Update GitHub Actions to use environment and cache; add linting and bug checks to Maven lifecycle (@LouisLeNezet)
- [#81](https://github.com/nf-core/nft-utils/pull/81) Fix `nfcoreInitialise()` for nf-core tools 4.1.0 compatibility (requires `conf/` directory) (@prototaxites)

### New Contributors

- @LouisLeNezet

## [1.0.0]

### Added

- [#69](https://github.com/nf-core/nft-utils/pull/69) Add `getAllFilesFromPath()` to retrieve files from local or S3 paths with `include`/`ignore` glob patterns, `includeDir`, and `noSignRequest` for S3 (@maxulysse)

## [0.0.9]

### Added

- [#61](https://github.com/nf-core/nft-utils/pull/61) `nfcoreInstall()` now tracks installed modules via state files, skipping already installed modules (@prototaxites)
- [#62](https://github.com/nf-core/nft-utils/pull/62) Add `getAllFilesFromChannel()` to extract absolute file paths from Nextflow channel output (@maxulysse)
- [#63](https://github.com/nf-core/nft-utils/pull/63) Add `filterNextflowOutput()` to clean Nextflow stdout/stderr with `include`/`ignore` filters and `keepAnsi` option (@maxulysse)

## [0.0.8]

### Added

- [#55](https://github.com/nf-core/nft-utils/pull/55) Add `curlAndExtract()` to download and extract `tar` and `zip` files during nf-test setup (@muffato)

### New Contributors

- @muffato

## [0.0.7]

### Added

- [#48](https://github.com/nf-core/nft-utils/pull/48) Add `OutputSanitizer` class with `sanitizeOutput()` to process and clean output channels, supporting `unstableKeys` for unstable file paths (@nvnieuwk)

### Fixed

- [#50](https://github.com/nf-core/nft-utils/pull/50) `nfcoreLibraryLinker`: exit gracefully when directories don't exist (@prototaxites)

## [0.0.6]

### Added

- [#45](https://github.com/nf-core/nft-utils/pull/45) Add stdout and stderr helper functions for better snapshots (@maxulysse)

### Fixed

- [#44](https://github.com/nf-core/nft-utils/pull/44) Improve documentation (@maxulysse)

## [0.0.5]

### Added

- [#42](https://github.com/nf-core/nft-utils/pull/42) Add functions for managing dependencies on nf-core modules (@prototaxites)

### Fixed

- [#41](https://github.com/nf-core/nft-utils/pull/41) Fix rendering of cloning code blocks (@TCLamnidis)

### New Contributors

- @prototaxites
- @TCLamnidis

## [0.0.4]

### Added

- [#26](https://github.com/nf-core/nft-utils/pull/26) Add `listToMD5` (@nvnieuwk)

### Fixed

- [#24](https://github.com/nf-core/nft-utils/pull/24) Improve `getAllFilesInDir()` documentation (@jfy133)
- [#28](https://github.com/nf-core/nft-utils/pull/28) Fix missing comma in documentation code (@Joon-Klaps)
- [#34](https://github.com/nf-core/nft-utils/pull/34) Update usage docs and images (@itrujnara)
- [#35](https://github.com/nf-core/nft-utils/pull/35) Improve `removeFromYamlMap` (@maxulysse)
- [#36](https://github.com/nf-core/nft-utils/pull/36) Fix `listToMD5` (@maxulysse)

### New Contributors

- @jfy133
- @Joon-Klaps
- @itrujnara

## [0.0.3]

### Added

- [#18](https://github.com/nf-core/nft-utils/pull/18) Add wrapper functions for `getAllFilesFromDir` with named parameters (@lukfor)
- [#20](https://github.com/nf-core/nft-utils/pull/20) Add `removeFromYamlMap` (@maxulysse)
- [#21](https://github.com/nf-core/nft-utils/pull/21) Add `include` in `getAllFilesFromDir` (@maxulysse)

### Fixed

- [#19](https://github.com/nf-core/nft-utils/pull/19) Move documentation to its own folder (@maxulysse)

### New Contributors

- @lukfor

## [0.0.2]

### Added

- [#7](https://github.com/nf-core/nft-utils/pull/7) Add recursive file listing method (@JonathanManning, @maxulysse)
- [#15](https://github.com/nf-core/nft-utils/pull/15) Add Maven to Gitpod install (@nvnieuwk)
- [#16](https://github.com/nf-core/nft-utils/pull/16) Add `getRelativePath()` function (@maxulysse)

### New Contributors

- @JonathanManning
- @nvnieuwk

## [0.0.1]

First release of nft-utils 🍏🚀

### Added

- [#1](https://github.com/nf-core/nft-utils/pull/1) Initial repo setup (@adamrtalbot)
- [#6](https://github.com/nf-core/nft-utils/pull/6) Add `removeNextflowVersion` function (@maxulysse)
- [#9](https://github.com/nf-core/nft-utils/pull/9), [#11](https://github.com/nf-core/nft-utils/pull/11) Add documentation (@maxulysse, @adamrtalbot)
- [#12](https://github.com/nf-core/nft-utils/pull/12) Add ignore file (@maxulysse)

### New Contributors

- @adamrtalbot
- @maxulysse
