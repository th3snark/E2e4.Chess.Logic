# Changelog

All notable changes are listed here, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/) and the project uses [Semantic Versioning](https://semver.org/). Entries before 1.3.1 were written from the commit history when this file was added.

## [Unreleased]

## [1.3.1] - 2026-12-01

No change to the library; this release updates the package page on nuget.org.

### Changed
- The README has a Support section with links to GitHub Sponsors and Buy Me a Coffee.

## [1.3.0] - 2026-11-24

### Added
- SAN reading, game records with variations that read and write PGN, a compact binary game format and a position index.

## [1.2.0] - 2026-11-19

### Added
- A `net11.0` build alongside `net10.0`.

## [1.1.0] - 2026-10-26

### Added
- Support for teaching tools: a shared FEN parser, warnings for unreachable positions and board queries.

### Changed
- FEN length and counters are bounded, and `SquareAt` and `Move.Create` check their arguments.
- A FEN where the side not to move is in check, or the kings touch, is rejected.
- Test-only code (`Bitboard` `File`/`Rank`/`ToString`/`ToMatrix`, `HashEntry`/`HashTable`) was removed.
- The packed README shows the icon on nuget.org.

## [1.0.0] - 2026-10-15

First release: the chess rules library split out of E2e4.Chess, with bitboards, legal move generation, FEN parsing, Zobrist hashing and the `Position` model.
