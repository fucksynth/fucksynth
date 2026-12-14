# security policy

## supported versions

only the latest release gets fixes. older builds are not patched.

## reporting a vulnerability

dont open a public issue, dont post it in the any chat and dont send a
pull request with a fix before the report is handled.

write to directly to [t.me/fucksynth](https://t.me/fucksynth) with:

- what it is: rce, path traversal, token leak, update channel hijack, ...
- affected version and where you got it (release tag, commit hash)
- steps to reproduce, or a small proof of concept
- what an attacker gets

youll get an answer within a few days. once its fixed, youre credited in the
release notes unless you ask not to be.

## scope

in scope: the app itself, its update mechanism, the plugin and theme loader,
token storage, the built-in webview bridge.

out of scope: anything that needs an already compromised machine or a modified
build, and vulnerabilities in third-party sites the app happens to open.
