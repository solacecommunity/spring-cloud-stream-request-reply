# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.3.0] - 2026-12-04
### Changed
- Updated spring-boot-parent from 4.1.2 to 4.2.0
- Updated spring-cloud-dependencies from 2025.1.4 to 2026.0.0, the release train for Spring Boot 4.2
- Updated spring-boot-starter-solace-client-config from 3.1.5 to 3.2.0
- Updated flatten-maven-plugin from 1.9.0 to 1.10.0 and setup-java from 6.2.0 to 6.3.0

## [6.2.0] - 2026-11-23
### Added
- The request/reply timeout is now also the Solace time-to-live (`solace_timeToLive`) of the messages, so a request nobody answered in time, or a reply that comes too late, no longer waits on a persistent queue to be processed after the requester gave up. A request gets the timeout, kept between 1 ms and ten years; a reply built by the `wrap*` helpers gets the time-to-live of the request. A message that already carries `solace_timeToLive` or `solace_expiration` keeps its own lifetime, because the two must never both be set. ([#84](https://github.com/solacecommunity/spring-cloud-stream-request-reply/issues/84))

### Changed
- Requests and replies now expire on a queue that respects the time-to-live. An application that relied on a responder working through requests after the requester gave up has to pass `solace_timeToLive` = `0L` in `additionalHeaders`, which sends a request that never expires. An expired message moves to the queue's dead message queue if there is one, because the Solace binder marks messages DMQ-eligible by default. ([#84](https://github.com/solacecommunity/spring-cloud-stream-request-reply/issues/84))
- A `solace_timeToLive` in a binding's producer `defaultHeader` is now overridden by the library's time-to-live; set it in `additionalHeaders` or an interceptor instead. ([#84](https://github.com/solacecommunity/spring-cloud-stream-request-reply/issues/84))
- Updated templating-maven-plugin from 3.1.1 to 3.2.0, build-helper-maven-plugin from 3.7.0 to 3.8.0 and flatten-maven-plugin from 1.8.0 to 1.9.0

## [6.1.5] - 2026-11-13
### Changed
- Updated spring-boot-starter-solace-client-config from 3.1.4 to 3.1.5
- Unpacking a grouped reply no longer copies the header map three times for every item: all items of a group share one header instance. With 32 headers and 512-byte items this more than halves the memory allocated per item. The items of a group therefore also share one `id` and `timestamp` instead of each getting its own; a custom `RequestReplyLogger` that tells items apart by `id` has to use something else.

## [6.1.4] - 2026-11-05
### Changed
- Updated spring-boot-parent from 4.1.1 to 4.1.2
- Updated spring-cloud-dependencies from 2025.1.3 to 2025.1.4
- Updated spring-boot-starter-solace-client-config from 3.1.3 to 3.1.4
- The `${replyTopicWithWildcards|...}` environment post-processor is registered under `org.springframework.boot.EnvironmentPostProcessor`, the key Spring Boot 4.2 still reads

## [6.1.3] - 2026-10-08
### Changed
- Updated spring-boot-starter-solace-client-config from 3.1.2 to 3.1.3
- Updated build-helper-maven-plugin from 3.6.1 to 3.6.2 and templating-maven-plugin from 3.1.0 to 3.1.1
- Pinned the GitHub Actions to commit SHAs and moved to setup-java 6 with the temurin distribution

## [6.1.2] - 2026-09-10
### Changed
- Updated spring-boot-parent from 4.1.0 to 4.1.1
- Updated spring-cloud-dependencies from 2025.1.2 to 2025.1.3
- Updated solace-spring-cloud from 4.8.1 to 6.1.0
- Updated springdoc-openapi-starter-webmvc-ui from 2.8.9 to 3.1.1
- Updated spring-boot-starter-solace-client-config from 3.1.0 to 3.1.2
- Added AI Agent instructions and guidelines

## [6.1.1] - 2026-06-25
### Fixed
- The request/reply auto-configuration can now be excluded from sliced or focused tests (for example `@JsonTest`, or via `@ImportAutoConfiguration(exclude = RequestReplyAutoConfiguration.class)` / `spring.autoconfigure.exclude`). The per-binding reply consumers are no longer contributed by an `ApplicationContextInitializer` (which Spring applies to every context and which cannot be excluded), but by an `ImportBeanDefinitionRegistrar` that is only active when the auto-configuration itself is loaded. ([#8](https://github.com/solacecommunity/spring-cloud-stream-request-reply/issues/8))

## [6.1.0] - 2026-06-22
### Changed
- Updated spring-boot-parent from 4.0.6 to 4.1.0
- Updated spring-cloud-dependencies from 2025.1.1 to 2025.1.2

## [6.0.2] - 2026-05-28
### Fixed
- Context propagation (e.g. the MDC carrying `traceId`/`spanId` used for tracing) is now applied to every stage of the asynchronous request/reply pipeline by wrapping the executor instead of wrapping individual tasks. Stages that an application chains onto the returned `CompletableFuture` now observe the same context as the original request, without having to capture a `ContextSnapshot` themselves. ([#50](https://github.com/solacecommunity/spring-cloud-stream-request-reply/issues/50))

## [6.0.1] - 2026-04-20
### Changed
- Updated maven-source-plugin from 3.3.1 to 3.4.0

## 6.0.0 - 2026-02-18
### Changed
- Support for Spring Boot 4.0.2

## 5.3.5 - 2026-02-06
### Fixed
- Requester now deduplicates reply messages by `replyIndex` to prevent corrupt results when replies are duplicated (e.g. after broker disconnect/reconnect during in-place Solace broker updates).
- Dedup bookkeeping is cleaned up when a request completes, errors, or times out.

## 5.3.4 - 2026-01-23
### Changed
- Add support to not respond to requests

## 5.3.3 - 2025-12-09
### Changed
- Support for spring 3.5.8
- Update dependencies

## 5.3.1 - 2025-10-07
### Changed
- Support for spring 3.5.6
- Update dependencies

## 5.3.0 - 2025-08-11
### Changed
- Support for spring micrometer context-propagation aka tracing. Now the tracingId will stay the same on request and reply side.

## 5.2.3 - 2025-08-05
### Changed
- Support for spring 3.5.4 and spring cloud 25.0.0
- Update dependencies

## 5.2.2 - 2025-01-28
### Changed
- Support for spring 3.4.2 and spring cloud 24.0.0

## 5.0.0 - 2023-06-05
### Changed
- Support for spring 3
- Rename packages caused by hand over to solace community

### Added
_n/a_

### Removed
- Support for spring 2

## 4.0.0 - 2023-05-30
### Changed
_n/a_

### Added
- STTRS-1127: support to send grouped multi response

### Removed
_n/a_

## 3.4.0 - 2023-05-10
### Changed
- update depends

### Added
- add AsyncApi spec to explain protocol
- STTRS-1101: reply with flux

### Removed
_n/a_

## 3.3.0 - 2023-05-04
### Changed
- update depends

### Added
_n/a_

### Removed
_n/a_

## 3.2.0 - 2023-05-03
### Changed
- support more than 64k items in multi responses

### Added
- support to received grouped multi response

### Removed
_n/a_

## 3.1.0 - 2023-05-01
### Changed
- all blocking methods may throw RequestReplyException

### Added
- add support for error responses

### Removed
_n/a_

## 2.10.0 - 2023-04-11
### Changed
- Migrate autoconfig to spring 2.7 (preparation for spring 3.0)

### Added
- STTRS-1066: support request multi reply

### Removed
- Support for spring <= 2.6

## 2.9.0 - 2023-04-11
### Changed
- update depends

### Added
_n/a_

### Removed
_n/a_

## 2.8.0 - 2023-02-24
### Changed
- update depends
- RCSPF-127827: support for custom message encoder for TibRv

### Added
_n/a_

### Removed
_n/a_

## 2.7.0 - 2022-09-13
### Changed
_n/a_

### Added
- RCSPF-119794 + RCSPF-120742 copy original header to response to enable TibRv support

### Removed
_n/a_

## 2.6.0 - 2022-06-14
### Changed
- support spring 2.6.6

### Added
_n/a_

### Removed
_n/a_

## 2.0.0 - 2022-02-17
### Changed
- support spring 2.4.0

### Added
- support static topics
- multi binder support

### Removed
_n/a_

## 1.5.0 - 2021-12-14
### Changed
- fix log4j zero-day-exploit (Log4Shell)

### Added
_n/a_

### Removed
_n/a_

## 1.4.0 - 2021-11-18
### Changed
- TPS-828: Fix dependency loop

### Added
_n/a_

### Removed
_n/a_

## 1.3.0 - 2021-09-20
### Changed
- RCSPF-105261: component scanning request-reply services

### Added
_n/a_

### Removed
_n/a_

## 1.2.0 - 2021-08-31
### Changed
_n/a_

### Added
- RCSPF-99458:: property replacement

### Removed
_n/a_

## 1.1.0 - 2021-07-07
### Changed
- solace depends are optional

### Added
_n/a_

### Removed
_n/a_

## 1.0.0 - 2021-03-19
### Changed
- updated parent

### Added
- initial version according to [RCSPF-92822](https://issues.sbb.ch/browse/RCSPF-92822)

### Removed
_n/a_

<hr/>
