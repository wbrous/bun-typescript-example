# Developer Guide

This document provides detailed information for developers working on this Bun TypeScript example project.

## Project Overview

This is a minimal TypeScript project that demonstrates:
- TypeScript compilation with strict type checking
- Bun runtime for fast execution
- Modern ES modules with Node.js compatibility
- Source map generation for debugging

## Project Structure

```
typescript-learn/
├── src/                 # Source TypeScript files
│   └── index.ts        # Main entry point
├── dist/               # Compiled JavaScript output
│   ├── index.js        # Compiled main file
│   ├── index.js.map    # Source map
│   ├── index.d.ts      # TypeScript declarations
│   └── index.d.ts.map  # Declaration source map
├── package.json        # Project configuration and scripts
├── tsconfig.json       # TypeScript compiler configuration
└── bun.lock           # Bun lockfile
```

## Development Setup

### Prerequisites

- [Bun](https://bun.sh) (runtime and package manager)
- Node.js (for TypeScript compilation via ts-node in dev mode)

### Installation

```bash
# Install dependencies
bun install
```

### Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `build` | `tsc` | Compile TypeScript to JavaScript in `dist/` |
| `start` | `bun run dist/index.js` | Run the compiled application |
| `dev` | `ts-node src/index.ts` | Run in development mode (no compilation) |
| `test` | `bun run build` | Build the project (used as test command) |

### Development Workflow

1. **Development**: Use `bun run dev` for quick iteration without compilation
2. **Build**: Run `bun run build` to compile TypeScript to JavaScript
3. **Run**: Use `bun run start` to execute the compiled version

## TypeScript Configuration

The project uses strict TypeScript settings in `tsconfig.json`:

- **Target**: ES2020 for modern JavaScript features
- **Module**: NodeNext for ES modules with Node.js compatibility
- **Strict mode**: Enabled with additional safety checks
- **Source maps**: Generated for debugging
- **Declarations**: TypeScript declaration files generated

Key features:
- `noUncheckedIndexedAccess`: Prevents unsafe array/object access
- `exactOptionalPropertyTypes`: Stricter optional property handling
- `declaration` and `declarationMap`: Generate .d.ts files with source maps

## Building and Distribution

The build process compiles TypeScript from `src/` to `dist/`:

```bash
bun run build
```

This generates:
- `dist/index.js` - Compiled JavaScript
- `dist/index.js.map` - Source map for debugging
- `dist/index.d.ts` - Type declarations
- `dist/index.d.ts.map` - Declaration source map

## Contributing

1. Make changes in the `src/` directory
2. Test with `bun run dev`
3. Build with `bun run build`
4. Ensure the built version works with `bun run start`

## Why Bun?

Bun provides:
- Fast startup times
- Native TypeScript execution in development
- Efficient package management
- Modern ES module support
