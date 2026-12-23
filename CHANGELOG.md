# Changelog

All notable changes to the NVD datafeed mirror at https://nvd.epicsoft.one.

The mirror has no version number of its own; entries are dated, and each date is also a git tag with a release on
GitHub. The feed format is the one of
[open-vulnerability-cli (vulnz)](https://github.com/jeremylong/open-vulnerability-cli), which the CI runs from the
`latest` image - v9.0.6 on 2026-10-19.

---

## 2026-12-23

### Changed

- The landing page has a new look: it draws every yearly file as a bar, as high as the file is large, and the commands
  have a copy button. A shared link shows a preview picture.

---

## 2026-11-30

### Fixed

- The H2 database dump was killed for running out of memory on all but one night since 2026-11-21, so the
  published dumps stayed at 2026-11-23. Inside the CI's Docker-in-Docker, Dependency-Check could not see the job's
  memory limit and sized its heap from the host. All three dump jobs now run it with a fixed heap of 3 GB.

---

## 2026-10-19

### Added

- A mirror on GitHub, https://github.com/epicsoft-llc/nvd-mirror, with a release for every entry of this changelog.
- `AGENTS.md` for contributors, and this changelog.
- Ready-made Dependency-Check databases, rebuilt from the feed every night, CISA's known exploited vulnerabilities
  included: H2 (`db/odc.mv.db.gz`), one dump for MariaDB and MySQL (`db/dependencycheck-mysql.sql.gz`, the MySQL import
  is tested every night) and PostgreSQL (`db/dependencycheck-postgres.sql.gz`), each with a `.sha256`, plus
  `db/db.json` with the Dependency-Check version, schema, counts and checksums. If a night's dumps fail their checks,
  the previous ones stay online; the feed never waits for them.

### Changed

- No CI cache any more: every run seeds from the published files (about 200 MB, about a minute) and then fetches the
  NVD changes since. A run whose seed fails stops without publishing, instead of starting a full NVD download that
  does not fit the CI runner.
- The landing page has the look of epicsoft.one and a section for the databases; the Inter font comes from the mirror
  itself.

### Security

- Both CI jobs upgrade the Alpine packages of the vulnz image before they run. The image is only rebuilt with vulnz
  releases, and the one of v9.0.6 from 2026-08-02 shipped OpenSSL 3.5.7, curl 8.21.0 and OpenJDK 17.0.19 - 38
  packages behind their Alpine 3.24 updates. After the upgrade: OpenSSL 3.5.9, curl 8.22.0, OpenJDK 17.0.20.
- Tokens stay off command lines: the seed download and `seed-upload.sh` hand the auth header to curl over stdin,
  `generate-datafeed.sh` passes `NVD_API_KEY` to `docker run` through the environment.
