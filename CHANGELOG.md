# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Versioning support

### Removed

- Dropped support for Tarantool versions older than 2.11 and removed the
  `checks` dependency, which is bundled with Tarantool since 2.11.0.

## [0.1.1] - 2019-11-06

- Improve performance
- Public release

## [0.1.0] - 2019-06-05

- OpenTracing API implementation
- Zipkin client
- Lua API documentation, which you can read with `tarantoolctl rocks doc tracing` command
