# Upgrade Extensions Compatibility

- Live Frontend Demo: https://t3-extension.t3planet.de/pro/ext-compatibility
- Free version: https://extensions.typo3.org/extension/ns_ext_compatibility/
- Premium version: https://t3planet.de/en/typo3-upgrade-extension-compatibility
- Documentation: https://docs.t3planet.de/en/latest/ExtNsExtCompatibility/Index.html
- Changelog: https://github.com/nitsan-technologies/ns_ext_compatibility/releases

## Backend module access (intentional)

The Extension Report module uses `access => user` so any backend user granted the module can open it. The report intentionally shows system details (PHP/ini-related values, page counts, installed extension inventory) via `getSysDetail()`. Treat module assignment as sensitive: only grant it to admins or trusted maintainers if that disclosure is a concern for your project.