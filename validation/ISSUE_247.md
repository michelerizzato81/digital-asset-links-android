# Validation of DAL issue #247

Issue: https://github.com/solana-mobile/digital-asset-links-android/issues/247

Patch commit: `fb736c858d4c6d5013a430aa73bd78014910aa78`

Upstream base: `55f8cce3f5b4b310b6738a2daa65b74c8ed2f640`

Tested source tree: `31b3f480f7fbe7ffc7ad7ea5618402098cc43dae`

## Full Gradle build (2026-12-07)

```sh
./gradlew build --no-daemon --max-workers=2 --console=plain '-Dorg.gradle.jvmargs=-Xmx1536m -Dfile.encoding=UTF-8'
```

Gradle 9.5.1, JDK 17, Android SDK 36.

BUILD SUCCESSFUL in 8m 36s; 111 actionable tasks executed.

| Unit test suite | Executions (debug + release) | Passed | Failed | Skipped |
|---|---:|---:|---:|---:|
| URISourceVerifierUnitTests | 60 | 56 | 0 | 4 |
| DigitalAssetLinksCompatibilityTestSuite | 1408 | 956 | 0 | 452 |
| AndroidAppPackageVerifierUnitTests | 54 | 54 | 0 | 0 |
| Total | 1522 | 1066 | 0 | 456 |

Skipped executions are not counted as passes. All 12 executions of the three newly added regression tests passed (two SDK configurations, debug and release).

## Negative control

The new test class was copied unchanged into a separate checkout of the upstream base, retaining the original production verifier.

```sh
./gradlew :digitalassetlinks:testDebugUnitTest --tests '*URISourceVerifierUnitTests.testJSONContentType*' --tests '*URISourceVerifierUnitTests.testJSONLikeContentTypeRejected*' --offline --no-daemon --max-workers=2 --console=plain
```

| Test | Original verifier, debug (2 SDK configurations) | Patched verifier, debug (same configurations) | Patched verifier, release |
|---|---:|---:|---:|
| JSON with charset | 0/2 passed | 2/2 passed | 2/2 passed |
| Case-insensitive JSON media type | 0/2 passed | 2/2 passed | 2/2 passed |
| JSONP rejection | 2/2 passed | 2/2 passed | 2/2 passed |

The original verifier failed the four expected acceptance cases with CouldNotVerifyException caused by UnsupportedOperationException. Both JSONP rejection checks continued to pass. The nonzero Gradle exit status in the negative-control run is expected.

These results establish a reproducible regression and its correction at the library level. They do not establish end-to-end success with the official Fake Wallet, a published upstream release, or acceptance of the contribution.

The evidence is deliberately kept on a separate branch; the proposed two-file patch is unchanged.
