## RxJS + JS Perf Examples

TypeScript scripts showing RxJS behaviors and a simple JS perf benchmark. Each file is meant to be run directly from the command line.

## Setup

Install dependencies:

```bash
npm install
```

Install `tsx` (TypeScript runner):

```bash
npm install -D tsx
```

Configure Node:

```bash
.\setup-node.ps1
```

## Run a file

```bash
tsx 00-intro.ts
```

Replace `00-intro.ts` with any file below.

## File guide

- `00-intro.ts` - Intro to RxJS basics: `of`, `from`, `map`, `filter`, `tap`, and `interval` with multiple streams.
- `01-distinctuntilchanged.ts` - `distinctUntilChanged` vs `distinctUntilKeyChanged`, including object reference behavior and custom comparator.
- `02-share-replay.ts` - `shareReplay` variations, showing replay behavior for late subscribers and refCount differences.
- `03-chain-vs-next.ts` - Three approaches to shared streams: independent observables, `Subject` multicast, and `shareReplay(1)`.
- `04-cleanup.ts` - Cleanup patterns: manual `unsubscribe`, `take`, `takeUntil`, `finalize`, and a `shareReplay` + cache example.
- `05-filter-boolean.ts` - Boolean filtering patterns, including de-duping with `distinctUntilChanged`.
- `06-from-defer.ts` - `from(Promise)` vs `defer(() => from(Promise))`, plus `shareReplay` and `from(defer())` behavior.
- `07-map-vs-array.ts` - Micro-benchmark: `Array.find()` vs `Map` lookups across array sizes.

