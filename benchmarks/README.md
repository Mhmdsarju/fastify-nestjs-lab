# Framework Benchmarks

## Objective

Compare the performance characteristics of standalone
Fastify, NestJS with Express, and NestJS with Fastify.

## Metrics

- Requests per second.
- Average latency.
- P50 latency.
- P95 latency.
- P99 latency.
- Error rate.
- CPU utilization.
- Memory consumption.

## Planned Tools

- Autocannon
- k6
- Node.js performance monitoring tools

## Benchmark Principles

- Use equivalent endpoints.
- Use identical response payloads.
- Maintain consistent hardware and runtime versions.
- Warm up applications before measurement.
- Repeat tests multiple times.
- Record concurrency and test duration.
- Document configuration differences.
- Avoid conclusions based on a single benchmark run.

## Directory Structure

    benchmarks/
    ├── scripts/
    ├── results/
    └── README.md

## Status

Benchmark implementation will begin after the framework
fundamentals and integration phases are completed.
