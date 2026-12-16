# Changelog

All notable changes to this project are documented here.
Versions follow [Semantic Versioning](https://semver.org/).

---

## [v1.4.0] — 2026-12-16

SDK JAR: `eSignASPLibrary5_16.jar` (Implementation-Version 5.16).

### Fixed
- Signer details (`setShowAadhaarOnSignature`) now show as soon as the document opens. The blank pre-sign signature box was drawn with an opaque white background, and Acrobat, Chrome/Edge and pdf.js draw signature fields above other annotations, so it covered the signer-details stamp: the details appeared only after selecting the stamp in the Comments or Signatures panel, and never in browsers. The blank box is now transparent.

## [v1.3.0] — 2026-12-03

SDK JAR: `eSignASPLibrary5_15.jar` (Implementation-Version 5.15).

### Fixed
- Co-signing: an earlier signer no longer shows as "altered or corrupted" in Adobe Acrobat after a later signer signs. Multi-page signing now creates one signature field per box, all sharing the same signature value (was one field with one widget per page), and a later signature no longer re-writes the earlier signers' boxes.
- The signer-details stamp (`setShowAadhaarOnSignature`, or `getSigedDocument` with an `AadhaarSignatureAppearance`) no longer makes the signature invalid in Adobe Acrobat: adding the stamp no longer re-writes the signed boxes.

### Added
- `eSign.SignatureFont` (`Arial`, `TimesNewRoman`, `Courier`): `eSignInputBuilder.setSignatureFont` for the signature box text and `AadhaarSignatureAppearance.setFont` for the signer-details stamp. Standard PDF fonts, nothing is embedded.

### Changed
- The signature box text now defaults to Arial (Helvetica), the font the older SDK used; it was Times Italic.

## [v1.2.0] — 2026-12-01

SDK JAR: `eSignASPLibrary5_14.jar` (Implementation-Version 5.14).

### Changed
- Java 8 compatible: the SDK and its dependencies now build and run on Java 8 or later (was Java 11). The build compiles with `release="8"`, so the JAR is Java 8 bytecode whichever JDK builds it.

### Fixed
- Multi-page signing (`All`, `Even`, `Odd`, `Specify`, `PageLevel`) now shows the signature on every selected page: one signature field with one box per page, sharing a single signature. The signer-details stamp is drawn on every box.
- Content search places the box next to the found text (the vertical position was mirrored) and no longer needs `setPageTobeSigned`.
- QUICK_START: the content-search offset is written `"x|y"`.

### Added
- `lib/xml-apis-ext-1.3.04.jar`, needed by Batik for SVG signature images (`advanceSignature` with `ImageType.SVG` failed with `NoClassDefFoundError` without it).

## [v1.1.0] — 2026-11-25

SDK JAR: `eSignASPLibrary5_11.jar` (Implementation-Version 5.11).

### Added
- `verifyEsignResponseHash()` — verify a returned PKCS#7 against the sent hash, with OCSP/CRL revocation check (`eSignVerifier`, `eSignVerificationResult`)
- `getSigedDocument(responseXML, tempFile, AadhaarSignatureAppearance)` — customisable signer-details appearance (templates, labels, date format, font, colour, position)
- `eSignServiceReturn.getSignerCertificateInfo()` — parsed signer certificate
- Encrypted Aadhaar flow — `setEncryptedAadhaarFlowEnabled`, `setEncryptedAadhaarConfig`, `EncryptedAadhaarConfig` (errors ESS-130..132)
- `setShowAadhaarOnSignature` and `setTextContentPosition` on `eSignInputBuilder`
- File logging to `<tempFolder>/logs/eSign.log`, started by `getGatewayParameter` or `prepareDocuments`
- NetBeans project files (`nbproject/`, `nbbuild.xml`)

### Changed
- Post-sign signer details are drawn as a locked stamp annotation in an incremental update; the signed widget is never rewritten, so earlier signatures stay valid when co-signing
- `PageLevel` coordinates accept fractional values
- Invalid coordinate error is now `ESS-120` (was `RDSA-120`); all SDK errors use the `ESS-` prefix
- `pdfViewerLicence` is optional; `getEncryptedPath()` works without it

### Deprecated
- `eSignInputBuilder.setTickRequired()` / `eSignInput.isTickRequired()` — no effect; kept for source compatibility. The validity icon is drawn by the PDF viewer

### Removed
- `tickRequired` field from the CLI request
- Example credentials and personal endpoints from `src/Test.java`

### Documentation
- New guides: Encrypted Aadhaar, custUI, appearance customisation, signer certificate, verification, text position, logging
- Added Gson to `NOTICE`

---

## [v1.0.0] — 2026-06-22

### Added

#### CLI Wrapper
- New package `com.emudhra.esign.cli` — wraps the Java SDK for subprocess invocation from any language
- `ESignCLI.java` — main entry point; reads JSON from a file argument or stdin, writes JSON to stdout
- `esign-cli.sh` / `esign-cli.bat` — launcher scripts for Linux/macOS and Windows
- Command auto-detection from request shape — no `command` field required
- Auto-generation of `transactionId` as `TXN-{16 hex chars uppercase}` when omitted
- Auto-creation of `tempFolder` with `Files.createDirectories()` when absent
- `configFile` support — write gateway credentials once, reference by path in every call

#### Signing Flows
- **Vendor-Agnostic** (`prepare` → external HSM/TSA → `append_signatures`)
  - Phase 1 computes SHA-256 hash and writes serialized state to a `.sig` temp file
  - Phase 2 injects the PKCS#7 signature into the pre-reserved byte-range slot
- **eMudhra Gateway** (`gateway_prepare` → Aadhaar/PAN auth → `gateway_finalize`)
  - Phase 1 calls eMudhra's gateway and returns `gatewayParameter` for portal redirect
  - Phase 2 works offline — no gateway credentials or network call needed to finalize

#### Input / Output
- PDF input by file path (`docFilePath`) — no base64 blobs in the JSON command
- Signed PDF written to disk (`outputPath`) — omit to fall back to base64 in response
- Signature image by file path (`signatureImagePath`) — preferred over inline base64
- Multi-document signing — up to 5 PDFs in one CLI call

#### SDK Quirk Workarounds
- `pageLevelCoordinates` auto-fill for named coordinate modes (`BottomRight`, `TopLeft`, etc.) —
  the SDK requires this field non-empty even when actual placement comes from the `Coordinates` enum
- Per-document `status` derived from absence of `errorCode` — the SDK's `ReturnDocument`
  success constructor never calls `setStatus()`, so `getStatus()` always returns `0` for
  successfully-processed documents

#### Dependencies
- Added `gson-2.10.1.jar` (~240 KB, Apache 2.0) for JSON parsing

#### Documentation
- `documentation/CLI_GUIDE.md` — full reference: both flows, field tables, placement options,
  response schema, auto-detection logic, error codes, temp file lifecycle
- `documentation/CLI_PHP_INTEGRATION.md` — complete PHP examples: helper function,
  vendor-agnostic flow, gateway flow with callback handler, multi-doc, error handling pattern
- Updated `README.md` with CLI wrapper banner

#### CI / CD
- `.github/workflows/release.yml` — builds JAR on tag push and attaches it to the GitHub Release
