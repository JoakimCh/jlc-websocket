# Preservation and release preparation

Test protocol compliance, client masking, fragmentation, message-size bounds and the conflicting handshake source before release.

This branch is a preparation checkpoint, not a release. The existing default branch is unchanged. Dropbox remains the original source archive; full local parity and runtime validation are not yet established. Preserve existing licensing and avoid private data, credentials and third-party assets.

## Workshop validation

The loopback suite `node tests/basicTesting.js` passed on Node.js 24, covering close and stream behavior in both directions. The archived source files inspected match GitHub. Additional local files include test and historical material that needs review before adoption. Autobahn conformance and package verification remain open.
