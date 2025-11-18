# OpenAI Node.js Library - Comprehensive Documentation Book

This document contains the complete documentation for the OpenAI Node.js library, organized by folders and files.

---

## Table of Contents

- [.devcontainer](#rootdevcontainer)
- [.github](#rootgithub)
  - [.github/ISSUE_TEMPLATE](#rootgithub-ISSUE_TEMPLATE)
  - [.github/workflows](#rootgithub-workflows)
- [bin](#bin)
- [ecosystem-tests](#ecosystem-tests)
  - [ecosystem-tests/browser-direct-import](#ecosystem-tests-browser-direct-import)
    - [ecosystem-tests/browser-direct-import/public](#ecosystem-tests-browser-direct-import-public)
    - [ecosystem-tests/browser-direct-import/src](#ecosystem-tests-browser-direct-import-src)
  - [ecosystem-tests/bun](#ecosystem-tests-bun)
  - [ecosystem-tests/cloudflare-worker](#ecosystem-tests-cloudflare-worker)
    - [ecosystem-tests/cloudflare-worker/src](#ecosystem-tests-cloudflare-worker-src)
    - [ecosystem-tests/cloudflare-worker/tests](#ecosystem-tests-cloudflare-worker-tests)
  - [ecosystem-tests/deno](#ecosystem-tests-deno)
  - [ecosystem-tests/node-js](#ecosystem-tests-node-js)
  - [ecosystem-tests/node-ts-cjs](#ecosystem-tests-node-ts-cjs)
  - [ecosystem-tests/node-ts-cjs-auto](#ecosystem-tests-node-ts-cjs-auto)
    - [ecosystem-tests/node-ts-cjs-auto/moduleResolution](#ecosystem-tests-node-ts-cjs-auto-moduleResolution)
      - [ecosystem-tests/node-ts-cjs-auto/moduleResolution/node](#ecosystem-tests-node-ts-cjs-auto-moduleResolution-node)
      - [ecosystem-tests/node-ts-cjs-auto/moduleResolution/nodenext](#ecosystem-tests-node-ts-cjs-auto-moduleResolution-nodenext)
    - [ecosystem-tests/node-ts-cjs-auto/tests](#ecosystem-tests-node-ts-cjs-auto-tests)
  - [ecosystem-tests/node-ts-cjs-web](#ecosystem-tests-node-ts-cjs-web)
    - [ecosystem-tests/node-ts-cjs-web/tests](#ecosystem-tests-node-ts-cjs-web-tests)
    - [ecosystem-tests/node-ts-cjs/tests](#ecosystem-tests-node-ts-cjs-tests)
  - [ecosystem-tests/node-ts-esm](#ecosystem-tests-node-ts-esm)
  - [ecosystem-tests/node-ts-esm-auto](#ecosystem-tests-node-ts-esm-auto)
    - [ecosystem-tests/node-ts-esm-auto/tests](#ecosystem-tests-node-ts-esm-auto-tests)
  - [ecosystem-tests/node-ts-esm-web](#ecosystem-tests-node-ts-esm-web)
    - [ecosystem-tests/node-ts-esm-web/tests](#ecosystem-tests-node-ts-esm-web-tests)
    - [ecosystem-tests/node-ts-esm/tests](#ecosystem-tests-node-ts-esm-tests)
  - [ecosystem-tests/node-ts4.5-jest28](#ecosystem-tests-node-ts4root5-jest28)
    - [ecosystem-tests/node-ts4.5-jest28/tests](#ecosystem-tests-node-ts4root5-jest28-tests)
  - [ecosystem-tests/ts-browser-webpack](#ecosystem-tests-ts-browser-webpack)
    - [ecosystem-tests/ts-browser-webpack/public](#ecosystem-tests-ts-browser-webpack-public)
    - [ecosystem-tests/ts-browser-webpack/src](#ecosystem-tests-ts-browser-webpack-src)
  - [ecosystem-tests/vercel-edge](#ecosystem-tests-vercel-edge)
    - [ecosystem-tests/vercel-edge/public](#ecosystem-tests-vercel-edge-public)
    - [ecosystem-tests/vercel-edge/src](#ecosystem-tests-vercel-edge-src)
      - [ecosystem-tests/vercel-edge/src/pages](#ecosystem-tests-vercel-edge-src-pages)
        - [ecosystem-tests/vercel-edge/src/pages/api](#ecosystem-tests-vercel-edge-src-pages-api)
    - [ecosystem-tests/vercel-edge/tests](#ecosystem-tests-vercel-edge-tests)
- [examples](#examples)
  - [examples/azure](#examples-azure)
    - [examples/azure/realtime](#examples-azure-realtime)
  - [examples/realtime](#examples-realtime)
  - [examples/responses](#examples-responses)
- [scripts](#scripts)
  - [scripts/utils](#scripts-utils)
- [src](#src)
  - [src/_vendor](#src-_vendor)
    - [src/_vendor/partial-json-parser](#src-_vendor-partial-json-parser)
    - [src/_vendor/zod-to-json-schema](#src-_vendor-zod-to-json-schema)
      - [src/_vendor/zod-to-json-schema/parsers](#src-_vendor-zod-to-json-schema-parsers)
  - [src/beta](#src-beta)
    - [src/beta/realtime](#src-beta-realtime)
  - [src/core](#src-core)
  - [src/helpers](#src-helpers)
  - [src/internal](#src-internal)
    - [src/internal/decoders](#src-internal-decoders)
    - [src/internal/qs](#src-internal-qs)
    - [src/internal/utils](#src-internal-utils)
  - [src/lib](#src-lib)
    - [src/lib/responses](#src-lib-responses)
  - [src/realtime](#src-realtime)
  - [src/resources](#src-resources)
    - [src/resources/audio](#src-resources-audio)
    - [src/resources/beta](#src-resources-beta)
      - [src/resources/beta/chatkit](#src-resources-beta-chatkit)
      - [src/resources/beta/realtime](#src-resources-beta-realtime)
      - [src/resources/beta/threads](#src-resources-beta-threads)
        - [src/resources/beta/threads/runs](#src-resources-beta-threads-runs)
    - [src/resources/chat](#src-resources-chat)
      - [src/resources/chat/completions](#src-resources-chat-completions)
    - [src/resources/containers](#src-resources-containers)
      - [src/resources/containers/files](#src-resources-containers-files)
    - [src/resources/conversations](#src-resources-conversations)
    - [src/resources/evals](#src-resources-evals)
      - [src/resources/evals/runs](#src-resources-evals-runs)
    - [src/resources/fine-tuning](#src-resources-fine-tuning)
      - [src/resources/fine-tuning/alpha](#src-resources-fine-tuning-alpha)
      - [src/resources/fine-tuning/checkpoints](#src-resources-fine-tuning-checkpoints)
      - [src/resources/fine-tuning/jobs](#src-resources-fine-tuning-jobs)
    - [src/resources/graders](#src-resources-graders)
    - [src/resources/realtime](#src-resources-realtime)
    - [src/resources/responses](#src-resources-responses)
    - [src/resources/uploads](#src-resources-uploads)
    - [src/resources/vector-stores](#src-resources-vector-stores)
- [tests](#tests)
  - [tests/_vendor](#tests-_vendor)
    - [tests/_vendor/partial-json-parser](#tests-_vendor-partial-json-parser)
  - [tests/api-resources](#tests-api-resources)
    - [tests/api-resources/audio](#tests-api-resources-audio)
    - [tests/api-resources/beta](#tests-api-resources-beta)
      - [tests/api-resources/beta/chatkit](#tests-api-resources-beta-chatkit)
      - [tests/api-resources/beta/threads](#tests-api-resources-beta-threads)
        - [tests/api-resources/beta/threads/runs](#tests-api-resources-beta-threads-runs)
    - [tests/api-resources/chat](#tests-api-resources-chat)
      - [tests/api-resources/chat/completions](#tests-api-resources-chat-completions)
    - [tests/api-resources/containers](#tests-api-resources-containers)
      - [tests/api-resources/containers/files](#tests-api-resources-containers-files)
    - [tests/api-resources/conversations](#tests-api-resources-conversations)
    - [tests/api-resources/evals](#tests-api-resources-evals)
      - [tests/api-resources/evals/runs](#tests-api-resources-evals-runs)
    - [tests/api-resources/fine-tuning](#tests-api-resources-fine-tuning)
      - [tests/api-resources/fine-tuning/alpha](#tests-api-resources-fine-tuning-alpha)
      - [tests/api-resources/fine-tuning/checkpoints](#tests-api-resources-fine-tuning-checkpoints)
      - [tests/api-resources/fine-tuning/jobs](#tests-api-resources-fine-tuning-jobs)
    - [tests/api-resources/realtime](#tests-api-resources-realtime)
    - [tests/api-resources/responses](#tests-api-resources-responses)
    - [tests/api-resources/uploads](#tests-api-resources-uploads)
    - [tests/api-resources/vector-stores](#tests-api-resources-vector-stores)
  - [tests/helpers](#tests-helpers)
  - [tests/internal](#tests-internal)
    - [tests/internal/decoders](#tests-internal-decoders)
  - [tests/lib](#tests-lib)
    - [tests/lib/__snapshots__](#tests-lib-__snapshots__)
  - [tests/qs](#tests-qs)
  - [tests/streaming](#tests-streaming)
    - [tests/streaming/assistants](#tests-streaming-assistants)
  - [tests/utils](#tests-utils)

---


## .devcontainer


## Folder Purpose

This folder contains 2 files related to .devcontainer

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **devcontainer**
- **json**

## File Organization

This folder contains 1 documented files.


### Files in .devcontainer

- [devcontainer.json](./.devcontainer/devcontainer.json_docs.md)

---


## .github


## Folder Purpose

This folder contains 4 files related to .github

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **md**
- **pull**
- **request**
- **template**

## File Organization

This folder contains 2 documented files.


### Files in .github

- [CODEOWNERS](./.github/CODEOWNERS_docs.md)
- [pull_request_template.md](./.github/pull_request_template.md_docs.md)

---


## .github/ISSUE_TEMPLATE


## Folder Purpose

This folder contains 6 files related to ISSUE_TEMPLATE

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **bug**
- **config**
- **feature**
- **report**
- **request**
- **yml**

## File Organization

This folder contains 3 documented files.


### Files in .github/ISSUE_TEMPLATE

- [bug_report.yml](./.github/ISSUE_TEMPLATE/bug_report.yml_docs.md)
- [config.yml](./.github/ISSUE_TEMPLATE/config.yml_docs.md)
- [feature_request.yml](./.github/ISSUE_TEMPLATE/feature_request.yml_docs.md)

---


## .github/workflows


## Folder Purpose

This folder contains 10 files related to workflows

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 5 files (each with documentation and keyword files).

## Key Concepts

- **ci**
- **create**
- **doctor**
- **jsr**
- **npm**
- **publish**
- **release**
- **releases**
- **yml**

## File Organization

This folder contains 5 documented files.


### Files in .github/workflows

- [ci.yml](./.github/workflows/ci.yml_docs.md)
- [create-releases.yml](./.github/workflows/create-releases.yml_docs.md)
- [publish-jsr.yml](./.github/workflows/publish-jsr.yml_docs.md)
- [publish-npm.yml](./.github/workflows/publish-npm.yml_docs.md)
- [release-doctor.yml](./.github/workflows/release-doctor.yml_docs.md)

---


## bin


## Folder Purpose

This folder contains 10 files related to bin

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 5 files (each with documentation and keyword files).

## Key Concepts

- **check**
- **cli**
- **config**
- **environment**
- **json**
- **jsr**
- **migration**
- **npm**
- **publish**
- **release**

## File Organization

This folder contains 5 documented files.


### Files in bin

- [check-release-environment](./bin/check-release-environment_docs.md)
- [cli](./bin/cli_docs.md)
- [migration-config.json](./bin/migration-config.json_docs.md)
- [publish-jsr](./bin/publish-jsr_docs.md)
- [publish-npm](./bin/publish-npm_docs.md)

---


## ecosystem-tests


## Folder Purpose

This folder contains 4 files related to ecosystem-tests

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **cli**
- **proxy**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in ecosystem-tests

- [cli.ts](./ecosystem-tests/cli.ts_docs.md)
- [proxy.ts](./ecosystem-tests/proxy.ts_docs.md)

---


## ecosystem-tests/browser-direct-import


## Folder Purpose

This folder contains 8 files related to browser-direct-import

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **gitignore**
- **json**
- **lock**
- **package**
- **tsconfig**

## File Organization

This folder contains 4 documented files.


### Files in ecosystem-tests/browser-direct-import

- [.gitignore](./ecosystem-tests/browser-direct-import/.gitignore_docs.md)
- [package-lock.json](./ecosystem-tests/browser-direct-import/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/browser-direct-import/package.json_docs.md)
- [tsconfig.json](./ecosystem-tests/browser-direct-import/tsconfig.json_docs.md)

---


## ecosystem-tests/browser-direct-import/public


## Folder Purpose

This folder contains 4 files related to public

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **html**
- **index**
- **js**

## File Organization

This folder contains 2 documented files.


### Files in ecosystem-tests/browser-direct-import/public

- [index.html](./ecosystem-tests/browser-direct-import/public/index.html_docs.md)
- [index.js](./ecosystem-tests/browser-direct-import/public/index.js_docs.md)

---


## ecosystem-tests/browser-direct-import/src


## Folder Purpose

Contains the main source code for the project

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/browser-direct-import/src

- [test.ts](./ecosystem-tests/browser-direct-import/src/test.ts_docs.md)

---


## ecosystem-tests/bun


## Folder Purpose

This folder contains 12 files related to bun

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **bun**
- **gitignore**
- **json**
- **lockb**
- **md**
- **mp**
- **openai**
- **package**
- **sample**
- **test**

## File Organization

This folder contains 6 documented files.


### Files in ecosystem-tests/bun

- [.gitignore](./ecosystem-tests/bun/.gitignore_docs.md)
- [README.md](./ecosystem-tests/bun/README.md_docs.md)
- [bun.lockb](./ecosystem-tests/bun/bun.lockb_docs.md)
- [openai.test.ts](./ecosystem-tests/bun/openai.test.ts_docs.md)
- [package.json](./ecosystem-tests/bun/package.json_docs.md)
- [sample1.mp3](./ecosystem-tests/bun/sample1.mp3_docs.md)
- [tsconfig.json](./ecosystem-tests/bun/tsconfig.json_docs.md)

---


## ecosystem-tests/cloudflare-worker


## Folder Purpose

This folder contains 16 files related to cloudflare-worker

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 8 files (each with documentation and keyword files).

## Key Concepts

- **check**
- **cjs**
- **config**
- **editorconfig**
- **jest**
- **json**
- **lock**
- **package**
- **prettierrc**
- **toml**

## File Organization

This folder contains 8 documented files.


### Files in ecosystem-tests/cloudflare-worker

- [.editorconfig](./ecosystem-tests/cloudflare-worker/.editorconfig_docs.md)
- [.prettierrc](./ecosystem-tests/cloudflare-worker/.prettierrc_docs.md)
- [jest.config.cjs](./ecosystem-tests/cloudflare-worker/jest.config.cjs_docs.md)
- [package-lock.json](./ecosystem-tests/cloudflare-worker/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/cloudflare-worker/package.json_docs.md)
- [tsconfig.check.json](./ecosystem-tests/cloudflare-worker/tsconfig.check.json_docs.md)
- [tsconfig.json](./ecosystem-tests/cloudflare-worker/tsconfig.json_docs.md)
- [wrangler.toml](./ecosystem-tests/cloudflare-worker/wrangler.toml_docs.md)

---


## ecosystem-tests/cloudflare-worker/src


## Folder Purpose

Contains the main source code for the project

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **Api**
- **Cases**
- **Test**
- **Web**
- **ts**
- **upload**
- **worker**

## File Organization

This folder contains 2 documented files.


### Files in ecosystem-tests/cloudflare-worker/src

- [uploadWebApiTestCases.ts](./ecosystem-tests/cloudflare-worker/src/uploadWebApiTestCases.ts_docs.md)
- [worker.ts](./ecosystem-tests/cloudflare-worker/src/worker.ts_docs.md)

---


## ecosystem-tests/cloudflare-worker/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **js**
- **test**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/cloudflare-worker/tests

- [test.js](./ecosystem-tests/cloudflare-worker/tests/test.js_docs.md)

---


## ecosystem-tests/deno


## Folder Purpose

This folder contains 6 files related to deno

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **deno**
- **jsonc**
- **lock**
- **main**
- **test**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in ecosystem-tests/deno

- [deno.jsonc](./ecosystem-tests/deno/deno.jsonc_docs.md)
- [deno.lock](./ecosystem-tests/deno/deno.lock_docs.md)
- [main_test.ts](./ecosystem-tests/deno/main_test.ts_docs.md)

---


## ecosystem-tests/node-js


## Folder Purpose

This folder contains 6 files related to node-js

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **js**
- **json**
- **lock**
- **package**
- **test**

## File Organization

This folder contains 3 documented files.


### Files in ecosystem-tests/node-js

- [package-lock.json](./ecosystem-tests/node-js/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/node-js/package.json_docs.md)
- [test.js](./ecosystem-tests/node-js/test.js_docs.md)

---


## ecosystem-tests/node-ts-cjs


## Folder Purpose

This folder contains 11 files related to node-ts-cjs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 5 files (each with documentation and keyword files).

## Key Concepts

- **cjs**
- **config**
- **jest**
- **json**
- **lock**
- **mp**
- **nodenext**
- **package**
- **sample**
- **tsconfig**

## File Organization

This folder contains 5 documented files.


### Files in ecosystem-tests/node-ts-cjs

- [jest.config.cjs](./ecosystem-tests/node-ts-cjs/jest.config.cjs_docs.md)
- [package-lock.json](./ecosystem-tests/node-ts-cjs/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/node-ts-cjs/package.json_docs.md)
- [sample1.mp3](./ecosystem-tests/node-ts-cjs/sample1.mp3_docs.md)
- [tsconfig.json](./ecosystem-tests/node-ts-cjs/tsconfig.json_docs.md)
- [tsconfig.nodenext.json](./ecosystem-tests/node-ts-cjs/tsconfig.nodenext.json_docs.md)

---


## ecosystem-tests/node-ts-cjs-auto


## Folder Purpose

This folder contains 11 files related to node-ts-cjs-auto

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 5 files (each with documentation and keyword files).

## Key Concepts

- **cjs**
- **config**
- **jest**
- **json**
- **lock**
- **mp**
- **nodenext**
- **package**
- **sample**
- **tsconfig**

## File Organization

This folder contains 5 documented files.


### Files in ecosystem-tests/node-ts-cjs-auto

- [jest.config.cjs](./ecosystem-tests/node-ts-cjs-auto/jest.config.cjs_docs.md)
- [package-lock.json](./ecosystem-tests/node-ts-cjs-auto/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/node-ts-cjs-auto/package.json_docs.md)
- [sample1.mp3](./ecosystem-tests/node-ts-cjs-auto/sample1.mp3_docs.md)
- [tsconfig.json](./ecosystem-tests/node-ts-cjs-auto/tsconfig.json_docs.md)
- [tsconfig.nodenext.json](./ecosystem-tests/node-ts-cjs-auto/tsconfig.nodenext.json_docs.md)

---


## ecosystem-tests/node-ts-cjs-auto/moduleResolution


## Folder Purpose

This folder contains 0 files related to moduleResolution

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

*Concepts to be defined*

## File Organization

This folder contains 0 documented files.


---


## ecosystem-tests/node-ts-cjs-auto/moduleResolution/node


## Folder Purpose

This folder contains 2 files related to node

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **tests**
- **ts**
- **type**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/node-ts-cjs-auto/moduleResolution/node

- [type-tests.ts](./ecosystem-tests/node-ts-cjs-auto/moduleResolution/node/type-tests.ts_docs.md)

---


## ecosystem-tests/node-ts-cjs-auto/moduleResolution/nodenext


## Folder Purpose

This folder contains 2 files related to nodenext

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **tests**
- **ts**
- **type**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/node-ts-cjs-auto/moduleResolution/nodenext

- [type-tests.ts](./ecosystem-tests/node-ts-cjs-auto/moduleResolution/nodenext/type-tests.ts_docs.md)

---


## ecosystem-tests/node-ts-cjs-auto/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/node-ts-cjs-auto/tests

- [test.ts](./ecosystem-tests/node-ts-cjs-auto/tests/test.ts_docs.md)

---


## ecosystem-tests/node-ts-cjs-web


## Folder Purpose

This folder contains 13 files related to node-ts-cjs-web

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **cjs**
- **config**
- **jest**
- **json**
- **lock**
- **mp**
- **nodenext**
- **package**
- **sample**
- **test**

## File Organization

This folder contains 6 documented files.


### Files in ecosystem-tests/node-ts-cjs-web

- [jest.config.cjs](./ecosystem-tests/node-ts-cjs-web/jest.config.cjs_docs.md)
- [package-lock.json](./ecosystem-tests/node-ts-cjs-web/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/node-ts-cjs-web/package.json_docs.md)
- [sample1.mp3](./ecosystem-tests/node-ts-cjs-web/sample1.mp3_docs.md)
- [tsconfig.json](./ecosystem-tests/node-ts-cjs-web/tsconfig.json_docs.md)
- [tsconfig.nodenext.json](./ecosystem-tests/node-ts-cjs-web/tsconfig.nodenext.json_docs.md)
- [types-test.ts](./ecosystem-tests/node-ts-cjs-web/types-test.ts_docs.md)

---


## ecosystem-tests/node-ts-cjs-web/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **jsdom**
- **node**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in ecosystem-tests/node-ts-cjs-web/tests

- [test-jsdom.ts](./ecosystem-tests/node-ts-cjs-web/tests/test-jsdom.ts_docs.md)
- [test-node.ts](./ecosystem-tests/node-ts-cjs-web/tests/test-node.ts_docs.md)

---


## ecosystem-tests/node-ts-cjs/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **jsdom**
- **node**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in ecosystem-tests/node-ts-cjs/tests

- [test-jsdom.ts](./ecosystem-tests/node-ts-cjs/tests/test-jsdom.ts_docs.md)
- [test-node.ts](./ecosystem-tests/node-ts-cjs/tests/test-node.ts_docs.md)

---


## ecosystem-tests/node-ts-esm


## Folder Purpose

This folder contains 13 files related to node-ts-esm

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **cjs**
- **config**
- **iitm**
- **jest**
- **js**
- **json**
- **lock**
- **mp**
- **noderesolution**
- **package**

## File Organization

This folder contains 6 documented files.


### Files in ecosystem-tests/node-ts-esm

- [iitm.js](./ecosystem-tests/node-ts-esm/iitm.js_docs.md)
- [jest.config.cjs](./ecosystem-tests/node-ts-esm/jest.config.cjs_docs.md)
- [package-lock.json](./ecosystem-tests/node-ts-esm/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/node-ts-esm/package.json_docs.md)
- [sample1.mp3](./ecosystem-tests/node-ts-esm/sample1.mp3_docs.md)
- [tsconfig.json](./ecosystem-tests/node-ts-esm/tsconfig.json_docs.md)
- [tsconfig.noderesolution.json](./ecosystem-tests/node-ts-esm/tsconfig.noderesolution.json_docs.md)

---


## ecosystem-tests/node-ts-esm-auto


## Folder Purpose

This folder contains 11 files related to node-ts-esm-auto

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 5 files (each with documentation and keyword files).

## Key Concepts

- **cjs**
- **config**
- **esnext**
- **jest**
- **json**
- **lock**
- **mp**
- **package**
- **sample**
- **tests**

## File Organization

This folder contains 5 documented files.


### Files in ecosystem-tests/node-ts-esm-auto

- [esnext-type-tests.ts](./ecosystem-tests/node-ts-esm-auto/esnext-type-tests.ts_docs.md)
- [jest.config.cjs](./ecosystem-tests/node-ts-esm-auto/jest.config.cjs_docs.md)
- [package-lock.json](./ecosystem-tests/node-ts-esm-auto/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/node-ts-esm-auto/package.json_docs.md)
- [sample1.mp3](./ecosystem-tests/node-ts-esm-auto/sample1.mp3_docs.md)
- [tsconfig.json](./ecosystem-tests/node-ts-esm-auto/tsconfig.json_docs.md)

---


## ecosystem-tests/node-ts-esm-auto/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/node-ts-esm-auto/tests

- [test.ts](./ecosystem-tests/node-ts-esm-auto/tests/test.ts_docs.md)

---


## ecosystem-tests/node-ts-esm-web


## Folder Purpose

This folder contains 13 files related to node-ts-esm-web

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **cjs**
- **config**
- **jest**
- **json**
- **lock**
- **mp**
- **noderesolution**
- **package**
- **sample**
- **test**

## File Organization

This folder contains 6 documented files.


### Files in ecosystem-tests/node-ts-esm-web

- [jest.config.cjs](./ecosystem-tests/node-ts-esm-web/jest.config.cjs_docs.md)
- [package-lock.json](./ecosystem-tests/node-ts-esm-web/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/node-ts-esm-web/package.json_docs.md)
- [sample1.mp3](./ecosystem-tests/node-ts-esm-web/sample1.mp3_docs.md)
- [tsconfig.json](./ecosystem-tests/node-ts-esm-web/tsconfig.json_docs.md)
- [tsconfig.noderesolution.json](./ecosystem-tests/node-ts-esm-web/tsconfig.noderesolution.json_docs.md)
- [types-test.ts](./ecosystem-tests/node-ts-esm-web/types-test.ts_docs.md)

---


## ecosystem-tests/node-ts-esm-web/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/node-ts-esm-web/tests

- [test.ts](./ecosystem-tests/node-ts-esm-web/tests/test.ts_docs.md)

---


## ecosystem-tests/node-ts-esm/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **esnext**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in ecosystem-tests/node-ts-esm/tests

- [test-esnext.ts](./ecosystem-tests/node-ts-esm/tests/test-esnext.ts_docs.md)
- [test.ts](./ecosystem-tests/node-ts-esm/tests/test.ts_docs.md)

---


## ecosystem-tests/node-ts4.5-jest28


## Folder Purpose

This folder contains 9 files related to node-ts4.5-jest28

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **cjs**
- **config**
- **jest**
- **json**
- **lock**
- **mp**
- **package**
- **sample**
- **tsconfig**

## File Organization

This folder contains 4 documented files.


### Files in ecosystem-tests/node-ts4.5-jest28

- [jest.config.cjs](./ecosystem-tests/node-ts4.5-jest28/jest.config.cjs_docs.md)
- [package-lock.json](./ecosystem-tests/node-ts4.5-jest28/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/node-ts4.5-jest28/package.json_docs.md)
- [sample1.mp3](./ecosystem-tests/node-ts4.5-jest28/sample1.mp3_docs.md)
- [tsconfig.json](./ecosystem-tests/node-ts4.5-jest28/tsconfig.json_docs.md)

---


## ecosystem-tests/node-ts4.5-jest28/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/node-ts4.5-jest28/tests

- [test.ts](./ecosystem-tests/node-ts4.5-jest28/tests/test.ts_docs.md)

---


## ecosystem-tests/ts-browser-webpack


## Folder Purpose

This folder contains 12 files related to ts-browser-webpack

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **babelrc**
- **config**
- **gitignore**
- **js**
- **json**
- **lock**
- **package**
- **tsconfig**
- **webpack**

## File Organization

This folder contains 6 documented files.


### Files in ecosystem-tests/ts-browser-webpack

- [.babelrc](./ecosystem-tests/ts-browser-webpack/.babelrc_docs.md)
- [.gitignore](./ecosystem-tests/ts-browser-webpack/.gitignore_docs.md)
- [package-lock.json](./ecosystem-tests/ts-browser-webpack/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/ts-browser-webpack/package.json_docs.md)
- [tsconfig.json](./ecosystem-tests/ts-browser-webpack/tsconfig.json_docs.md)
- [webpack.config.js](./ecosystem-tests/ts-browser-webpack/webpack.config.js_docs.md)

---


## ecosystem-tests/ts-browser-webpack/public


## Folder Purpose

This folder contains 2 files related to public

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **html**
- **index**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/ts-browser-webpack/public

- [index.html](./ecosystem-tests/ts-browser-webpack/public/index.html_docs.md)

---


## ecosystem-tests/ts-browser-webpack/src


## Folder Purpose

Contains the main source code for the project

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **index**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in ecosystem-tests/ts-browser-webpack/src

- [index.ts](./ecosystem-tests/ts-browser-webpack/src/index.ts_docs.md)
- [test.ts](./ecosystem-tests/ts-browser-webpack/src/test.ts_docs.md)

---


## ecosystem-tests/vercel-edge


## Folder Purpose

This folder contains 12 files related to vercel-edge

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **cjs**
- **config**
- **gitignore**
- **jest**
- **js**
- **json**
- **lock**
- **next**
- **package**
- **tsconfig**

## File Organization

This folder contains 6 documented files.


### Files in ecosystem-tests/vercel-edge

- [.gitignore](./ecosystem-tests/vercel-edge/.gitignore_docs.md)
- [jest.config.cjs](./ecosystem-tests/vercel-edge/jest.config.cjs_docs.md)
- [next.config.js](./ecosystem-tests/vercel-edge/next.config.js_docs.md)
- [package-lock.json](./ecosystem-tests/vercel-edge/package-lock.json_docs.md)
- [package.json](./ecosystem-tests/vercel-edge/package.json_docs.md)
- [tsconfig.json](./ecosystem-tests/vercel-edge/tsconfig.json_docs.md)

---


## ecosystem-tests/vercel-edge/public


## Folder Purpose

This folder contains 1 files related to public

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

- **favicon**
- **ico**

## File Organization

This folder contains 0 documented files.


### Files in ecosystem-tests/vercel-edge/public

- [favicon.ico](./ecosystem-tests/vercel-edge/public/favicon.ico_docs.md)

---


## ecosystem-tests/vercel-edge/src


## Folder Purpose

Contains the main source code for the project

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **Api**
- **Cases**
- **Test**
- **Web**
- **ts**
- **upload**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/vercel-edge/src

- [uploadWebApiTestCases.ts](./ecosystem-tests/vercel-edge/src/uploadWebApiTestCases.ts_docs.md)

---


## ecosystem-tests/vercel-edge/src/pages


## Folder Purpose

Contains page components

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **ai**
- **app**
- **document**
- **index**
- **streaming**
- **tsx**

## File Organization

This folder contains 4 documented files.


### Files in ecosystem-tests/vercel-edge/src/pages

- [_app.tsx](./ecosystem-tests/vercel-edge/src/pages/_app.tsx_docs.md)
- [_document.tsx](./ecosystem-tests/vercel-edge/src/pages/_document.tsx_docs.md)
- [ai-streaming.tsx](./ecosystem-tests/vercel-edge/src/pages/ai-streaming.tsx_docs.md)
- [index.tsx](./ecosystem-tests/vercel-edge/src/pages/index.tsx_docs.md)

---


## ecosystem-tests/vercel-edge/src/pages/api


## Folder Purpose

Contains API-related code

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 7 files (each with documentation and keyword files).

## Key Concepts

- **ai**
- **edge**
- **node**
- **params**
- **query**
- **response**
- **streaming**
- **test**
- **transcribe**
- **ts**

## File Organization

This folder contains 7 documented files.


### Files in ecosystem-tests/vercel-edge/src/pages/api

- [edge-test.ts](./ecosystem-tests/vercel-edge/src/pages/api/edge-test.ts_docs.md)
- [node-test.ts](./ecosystem-tests/vercel-edge/src/pages/api/node-test.ts_docs.md)
- [query-params.ts](./ecosystem-tests/vercel-edge/src/pages/api/query-params.ts_docs.md)
- [response.ts](./ecosystem-tests/vercel-edge/src/pages/api/response.ts_docs.md)
- [streaming.ts](./ecosystem-tests/vercel-edge/src/pages/api/streaming.ts_docs.md)
- [transcribe.ts](./ecosystem-tests/vercel-edge/src/pages/api/transcribe.ts_docs.md)
- [vercel-ai-streaming.ts](./ecosystem-tests/vercel-edge/src/pages/api/vercel-ai-streaming.ts_docs.md)

---


## ecosystem-tests/vercel-edge/tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in ecosystem-tests/vercel-edge/tests

- [test.ts](./ecosystem-tests/vercel-edge/tests/test.ts_docs.md)

---


## examples


## Folder Purpose

Contains example code and usage demonstrations

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 38 files (each with documentation and keyword files).

## Key Concepts

- **assistant**
- **assistants**
- **audio**
- **browser**
- **call**
- **calls**
- **chat**
- **client**
- **data**
- **demo**

## File Organization

This folder contains 38 documented files.


### Files in examples

- [.gitignore](./examples/.gitignore_docs.md)
- [.keep](./examples/.keep_docs.md)
- [assistant-stream-raw.ts](./examples/assistant-stream-raw.ts_docs.md)
- [assistant-stream.ts](./examples/assistant-stream.ts_docs.md)
- [assistants.ts](./examples/assistants.ts_docs.md)
- [audio.ts](./examples/audio.ts_docs.md)
- [chat-params-types.ts](./examples/chat-params-types.ts_docs.md)
- [demo.ts](./examples/demo.ts_docs.md)
- [errors.ts](./examples/errors.ts_docs.md)
- [fine-tuning-data.jsonl](./examples/fine-tuning-data.jsonl_docs.md)
- [fine-tuning.ts](./examples/fine-tuning.ts_docs.md)
- [function-call-diy.ts](./examples/function-call-diy.ts_docs.md)
- [function-call-stream-raw.ts](./examples/function-call-stream-raw.ts_docs.md)
- [function-call-stream.ts](./examples/function-call-stream.ts_docs.md)
- [function-call.ts](./examples/function-call.ts_docs.md)
- [image-stream.ts](./examples/image-stream.ts_docs.md)
- [logprobs.ts](./examples/logprobs.ts_docs.md)
- [package-lock.json](./examples/package-lock.json_docs.md)
- [package.json](./examples/package.json_docs.md)
- [parsing-run-tools.ts](./examples/parsing-run-tools.ts_docs.md)

---


## examples/azure


## Folder Purpose

This folder contains 2 files related to azure

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **chat**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in examples/azure

- [chat.ts](./examples/azure/chat.ts_docs.md)

---


## examples/azure/realtime


## Folder Purpose

This folder contains 4 files related to realtime

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **ts**
- **websocket**
- **ws**

## File Organization

This folder contains 2 documented files.


### Files in examples/azure/realtime

- [websocket.ts](./examples/azure/realtime/websocket.ts_docs.md)
- [ws.ts](./examples/azure/realtime/ws.ts_docs.md)

---


## examples/realtime


## Folder Purpose

This folder contains 4 files related to realtime

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **ts**
- **websocket**
- **ws**

## File Organization

This folder contains 2 documented files.


### Files in examples/realtime

- [websocket.ts](./examples/realtime/websocket.ts_docs.md)
- [ws.ts](./examples/realtime/ws.ts_docs.md)

---


## examples/responses


## Folder Purpose

This folder contains 10 files related to responses

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 5 files (each with documentation and keyword files).

## Key Concepts

- **background**
- **outputs**
- **stream**
- **streaming**
- **structured**
- **tools**
- **ts**

## File Organization

This folder contains 5 documented files.


### Files in examples/responses

- [stream.ts](./examples/responses/stream.ts_docs.md)
- [stream_background.ts](./examples/responses/stream_background.ts_docs.md)
- [streaming-tools.ts](./examples/responses/streaming-tools.ts_docs.md)
- [structured-outputs-tools.ts](./examples/responses/structured-outputs-tools.ts_docs.md)
- [structured-outputs.ts](./examples/responses/structured-outputs.ts_docs.md)

---


## scripts


## Folder Purpose

Contains build and utility scripts

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 9 files (each with documentation and keyword files).

## Key Concepts

- **bootstrap**
- **breaking**
- **build**
- **changes**
- **deno**
- **detect**
- **fast**
- **format**
- **lint**
- **mock**

## File Organization

This folder contains 9 documented files.


### Files in scripts

- [bootstrap](./scripts/bootstrap_docs.md)
- [build-deno](./scripts/build-deno_docs.md)
- [build](./scripts/build_docs.md)
- [detect-breaking-changes](./scripts/detect-breaking-changes_docs.md)
- [fast-format](./scripts/fast-format_docs.md)
- [format](./scripts/format_docs.md)
- [lint](./scripts/lint_docs.md)
- [mock](./scripts/mock_docs.md)
- [test](./scripts/test_docs.md)

---


## scripts/utils


## Folder Purpose

Contains utility functions

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 9 files (each with documentation and keyword files).

## Key Concepts

- **artifact**
- **attw**
- **check**
- **cjs**
- **convert**
- **dist**
- **exports**
- **files**
- **fix**
- **git**

## File Organization

This folder contains 9 documented files.


### Files in scripts/utils

- [attw-report.cjs](./scripts/utils/attw-report.cjs_docs.md)
- [check-is-in-git-install.sh](./scripts/utils/check-is-in-git-install.sh_docs.md)
- [check-version.cjs](./scripts/utils/check-version.cjs_docs.md)
- [convert-jsr-readme.cjs](./scripts/utils/convert-jsr-readme.cjs_docs.md)
- [fix-index-exports.cjs](./scripts/utils/fix-index-exports.cjs_docs.md)
- [git-swap.sh](./scripts/utils/git-swap.sh_docs.md)
- [make-dist-package-json.cjs](./scripts/utils/make-dist-package-json.cjs_docs.md)
- [postprocess-files.cjs](./scripts/utils/postprocess-files.cjs_docs.md)
- [upload-artifact.sh](./scripts/utils/upload-artifact.sh_docs.md)

---


## src


## Folder Purpose

Contains the main source code for the project

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 11 files (each with documentation and keyword files).

## Key Concepts

- **api**
- **azure**
- **client**
- **error**
- **index**
- **pagination**
- **promise**
- **resource**
- **resources**
- **streaming**

## File Organization

This folder contains 11 documented files.


### Files in src

- [api-promise.ts](./src/api-promise.ts_docs.md)
- [azure.ts](./src/azure.ts_docs.md)
- [client.ts](./src/client.ts_docs.md)
- [error.ts](./src/error.ts_docs.md)
- [index.ts](./src/index.ts_docs.md)
- [pagination.ts](./src/pagination.ts_docs.md)
- [resource.ts](./src/resource.ts_docs.md)
- [resources.ts](./src/resources.ts_docs.md)
- [streaming.ts](./src/streaming.ts_docs.md)
- [uploads.ts](./src/uploads.ts_docs.md)
- [version.ts](./src/version.ts_docs.md)

---


## src/_vendor


## Folder Purpose

This folder contains 0 files related to _vendor

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

*Concepts to be defined*

## File Organization

This folder contains 0 documented files.


---


## src/_vendor/partial-json-parser


## Folder Purpose

This folder contains 4 files related to partial-json-parser

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **md**
- **parser**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in src/_vendor/partial-json-parser

- [README.md](./src/_vendor/partial-json-parser/README.md_docs.md)
- [parser.ts](./src/_vendor/partial-json-parser/parser.ts_docs.md)

---


## src/_vendor/zod-to-json-schema


## Folder Purpose

This folder contains 18 files related to zod-to-json-schema

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 9 files (each with documentation and keyword files).

## Key Concepts

- **Def**
- **Json**
- **Messages**
- **Options**
- **Refs**
- **Schema**
- **To**
- **error**
- **index**
- **md**

## File Organization

This folder contains 9 documented files.


### Files in src/_vendor/zod-to-json-schema

- [LICENSE](./src/_vendor/zod-to-json-schema/LICENSE_docs.md)
- [Options.ts](./src/_vendor/zod-to-json-schema/Options.ts_docs.md)
- [README.md](./src/_vendor/zod-to-json-schema/README.md_docs.md)
- [Refs.ts](./src/_vendor/zod-to-json-schema/Refs.ts_docs.md)
- [errorMessages.ts](./src/_vendor/zod-to-json-schema/errorMessages.ts_docs.md)
- [index.ts](./src/_vendor/zod-to-json-schema/index.ts_docs.md)
- [parseDef.ts](./src/_vendor/zod-to-json-schema/parseDef.ts_docs.md)
- [util.ts](./src/_vendor/zod-to-json-schema/util.ts_docs.md)
- [zodToJsonSchema.ts](./src/_vendor/zod-to-json-schema/zodToJsonSchema.ts_docs.md)

---


## src/_vendor/zod-to-json-schema/parsers


## Folder Purpose

This folder contains 60 files related to parsers

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 30 files (each with documentation and keyword files).

## Key Concepts

- **Enum**
- **any**
- **array**
- **bigint**
- **boolean**
- **branded**
- **catch**
- **date**
- **default**
- **effects**

## File Organization

This folder contains 30 documented files.


### Files in src/_vendor/zod-to-json-schema/parsers

- [any.ts](./src/_vendor/zod-to-json-schema/parsers/any.ts_docs.md)
- [array.ts](./src/_vendor/zod-to-json-schema/parsers/array.ts_docs.md)
- [bigint.ts](./src/_vendor/zod-to-json-schema/parsers/bigint.ts_docs.md)
- [boolean.ts](./src/_vendor/zod-to-json-schema/parsers/boolean.ts_docs.md)
- [branded.ts](./src/_vendor/zod-to-json-schema/parsers/branded.ts_docs.md)
- [catch.ts](./src/_vendor/zod-to-json-schema/parsers/catch.ts_docs.md)
- [date.ts](./src/_vendor/zod-to-json-schema/parsers/date.ts_docs.md)
- [default.ts](./src/_vendor/zod-to-json-schema/parsers/default.ts_docs.md)
- [effects.ts](./src/_vendor/zod-to-json-schema/parsers/effects.ts_docs.md)
- [enum.ts](./src/_vendor/zod-to-json-schema/parsers/enum.ts_docs.md)
- [intersection.ts](./src/_vendor/zod-to-json-schema/parsers/intersection.ts_docs.md)
- [literal.ts](./src/_vendor/zod-to-json-schema/parsers/literal.ts_docs.md)
- [map.ts](./src/_vendor/zod-to-json-schema/parsers/map.ts_docs.md)
- [nativeEnum.ts](./src/_vendor/zod-to-json-schema/parsers/nativeEnum.ts_docs.md)
- [never.ts](./src/_vendor/zod-to-json-schema/parsers/never.ts_docs.md)
- [null.ts](./src/_vendor/zod-to-json-schema/parsers/null.ts_docs.md)
- [nullable.ts](./src/_vendor/zod-to-json-schema/parsers/nullable.ts_docs.md)
- [number.ts](./src/_vendor/zod-to-json-schema/parsers/number.ts_docs.md)
- [object.ts](./src/_vendor/zod-to-json-schema/parsers/object.ts_docs.md)
- [optional.ts](./src/_vendor/zod-to-json-schema/parsers/optional.ts_docs.md)

---


## src/beta


## Folder Purpose

This folder contains 0 files related to beta

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

*Concepts to be defined*

## File Organization

This folder contains 0 documented files.


---


## src/beta/realtime


## Folder Purpose

This folder contains 8 files related to realtime

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **base**
- **index**
- **internal**
- **ts**
- **websocket**
- **ws**

## File Organization

This folder contains 4 documented files.


### Files in src/beta/realtime

- [index.ts](./src/beta/realtime/index.ts_docs.md)
- [internal-base.ts](./src/beta/realtime/internal-base.ts_docs.md)
- [websocket.ts](./src/beta/realtime/websocket.ts_docs.md)
- [ws.ts](./src/beta/realtime/ws.ts_docs.md)

---


## src/core


## Folder Purpose

Contains core functionality

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 7 files (each with documentation and keyword files).

## Key Concepts

- **api**
- **error**
- **md**
- **pagination**
- **promise**
- **resource**
- **streaming**
- **ts**
- **uploads**

## File Organization

This folder contains 7 documented files.


### Files in src/core

- [README.md](./src/core/README.md_docs.md)
- [api-promise.ts](./src/core/api-promise.ts_docs.md)
- [error.ts](./src/core/error.ts_docs.md)
- [pagination.ts](./src/core/pagination.ts_docs.md)
- [resource.ts](./src/core/resource.ts_docs.md)
- [streaming.ts](./src/core/streaming.ts_docs.md)
- [uploads.ts](./src/core/uploads.ts_docs.md)

---


## src/helpers


## Folder Purpose

Contains helper utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **audio**
- **ts**
- **zod**

## File Organization

This folder contains 2 documented files.


### Files in src/helpers

- [audio.ts](./src/helpers/audio.ts_docs.md)
- [zod.ts](./src/helpers/zod.ts_docs.md)

---


## src/internal


## Folder Purpose

This folder contains 28 files related to internal

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 14 files (each with documentation and keyword files).

## Key Concepts

- **builtin**
- **detect**
- **errors**
- **file**
- **headers**
- **md**
- **options**
- **parse**
- **platform**
- **request**

## File Organization

This folder contains 14 documented files.


### Files in src/internal

- [README.md](./src/internal/README.md_docs.md)
- [builtin-types.ts](./src/internal/builtin-types.ts_docs.md)
- [detect-platform.ts](./src/internal/detect-platform.ts_docs.md)
- [errors.ts](./src/internal/errors.ts_docs.md)
- [headers.ts](./src/internal/headers.ts_docs.md)
- [parse.ts](./src/internal/parse.ts_docs.md)
- [request-options.ts](./src/internal/request-options.ts_docs.md)
- [shim-types.ts](./src/internal/shim-types.ts_docs.md)
- [shims.ts](./src/internal/shims.ts_docs.md)
- [stream-utils.ts](./src/internal/stream-utils.ts_docs.md)
- [to-file.ts](./src/internal/to-file.ts_docs.md)
- [types.ts](./src/internal/types.ts_docs.md)
- [uploads.ts](./src/internal/uploads.ts_docs.md)
- [utils.ts](./src/internal/utils.ts_docs.md)

---


## src/internal/decoders


## Folder Purpose

This folder contains 2 files related to decoders

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **line**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in src/internal/decoders

- [line.ts](./src/internal/decoders/line.ts_docs.md)

---


## src/internal/qs


## Folder Purpose

This folder contains 14 files related to qs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 7 files (each with documentation and keyword files).

## Key Concepts

- **formats**
- **index**
- **md**
- **stringify**
- **ts**
- **types**
- **utils**

## File Organization

This folder contains 7 documented files.


### Files in src/internal/qs

- [LICENSE.md](./src/internal/qs/LICENSE.md_docs.md)
- [README.md](./src/internal/qs/README.md_docs.md)
- [formats.ts](./src/internal/qs/formats.ts_docs.md)
- [index.ts](./src/internal/qs/index.ts_docs.md)
- [stringify.ts](./src/internal/qs/stringify.ts_docs.md)
- [types.ts](./src/internal/qs/types.ts_docs.md)
- [utils.ts](./src/internal/qs/utils.ts_docs.md)

---


## src/internal/utils


## Folder Purpose

Contains utility functions

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 8 files (each with documentation and keyword files).

## Key Concepts

- **base**
- **bytes**
- **env**
- **log**
- **path**
- **sleep**
- **ts**
- **uuid**
- **values**

## File Organization

This folder contains 8 documented files.


### Files in src/internal/utils

- [base64.ts](./src/internal/utils/base64.ts_docs.md)
- [bytes.ts](./src/internal/utils/bytes.ts_docs.md)
- [env.ts](./src/internal/utils/env.ts_docs.md)
- [log.ts](./src/internal/utils/log.ts_docs.md)
- [path.ts](./src/internal/utils/path.ts_docs.md)
- [sleep.ts](./src/internal/utils/sleep.ts_docs.md)
- [uuid.ts](./src/internal/utils/uuid.ts_docs.md)
- [values.ts](./src/internal/utils/values.ts_docs.md)

---


## src/lib


## Folder Purpose

Contains library code and utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 15 files (each with documentation and keyword files).

## Key Concepts

- **Abstract**
- **Assistant**
- **Chat**
- **Completion**
- **Emitter**
- **Event**
- **Function**
- **Parser**
- **Responses**
- **Runnable**

## File Organization

This folder contains 15 documented files.


### Files in src/lib

- [.keep](./src/lib/.keep_docs.md)
- [AbstractChatCompletionRunner.ts](./src/lib/AbstractChatCompletionRunner.ts_docs.md)
- [AssistantStream.ts](./src/lib/AssistantStream.ts_docs.md)
- [ChatCompletionRunner.ts](./src/lib/ChatCompletionRunner.ts_docs.md)
- [ChatCompletionStream.ts](./src/lib/ChatCompletionStream.ts_docs.md)
- [ChatCompletionStreamingRunner.ts](./src/lib/ChatCompletionStreamingRunner.ts_docs.md)
- [EventEmitter.ts](./src/lib/EventEmitter.ts_docs.md)
- [EventStream.ts](./src/lib/EventStream.ts_docs.md)
- [ResponsesParser.ts](./src/lib/ResponsesParser.ts_docs.md)
- [RunnableFunction.ts](./src/lib/RunnableFunction.ts_docs.md)
- [Util.ts](./src/lib/Util.ts_docs.md)
- [chatCompletionUtils.ts](./src/lib/chatCompletionUtils.ts_docs.md)
- [jsonschema.ts](./src/lib/jsonschema.ts_docs.md)
- [parser.ts](./src/lib/parser.ts_docs.md)
- [transform.ts](./src/lib/transform.ts_docs.md)

---


## src/lib/responses


## Folder Purpose

This folder contains 4 files related to responses

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **Event**
- **Response**
- **Stream**
- **Types**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in src/lib/responses

- [EventTypes.ts](./src/lib/responses/EventTypes.ts_docs.md)
- [ResponseStream.ts](./src/lib/responses/ResponseStream.ts_docs.md)

---


## src/realtime


## Folder Purpose

This folder contains 8 files related to realtime

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **base**
- **index**
- **internal**
- **ts**
- **websocket**
- **ws**

## File Organization

This folder contains 4 documented files.


### Files in src/realtime

- [index.ts](./src/realtime/index.ts_docs.md)
- [internal-base.ts](./src/realtime/internal-base.ts_docs.md)
- [websocket.ts](./src/realtime/websocket.ts_docs.md)
- [ws.ts](./src/realtime/ws.ts_docs.md)

---


## src/resources


## Folder Purpose

Contains resource files (images, data, etc.)

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 23 files (each with documentation and keyword files).

## Key Concepts

- **audio**
- **batches**
- **beta**
- **chat**
- **completions**
- **containers**
- **conversations**
- **embeddings**
- **evals**
- **files**

## File Organization

This folder contains 23 documented files.


### Files in src/resources

- [audio.ts](./src/resources/audio.ts_docs.md)
- [batches.ts](./src/resources/batches.ts_docs.md)
- [beta.ts](./src/resources/beta.ts_docs.md)
- [chat.ts](./src/resources/chat.ts_docs.md)
- [completions.ts](./src/resources/completions.ts_docs.md)
- [containers.ts](./src/resources/containers.ts_docs.md)
- [conversations.ts](./src/resources/conversations.ts_docs.md)
- [embeddings.ts](./src/resources/embeddings.ts_docs.md)
- [evals.ts](./src/resources/evals.ts_docs.md)
- [files.ts](./src/resources/files.ts_docs.md)
- [fine-tuning.ts](./src/resources/fine-tuning.ts_docs.md)
- [graders.ts](./src/resources/graders.ts_docs.md)
- [images.ts](./src/resources/images.ts_docs.md)
- [index.ts](./src/resources/index.ts_docs.md)
- [models.ts](./src/resources/models.ts_docs.md)
- [moderations.ts](./src/resources/moderations.ts_docs.md)
- [realtime.ts](./src/resources/realtime.ts_docs.md)
- [responses.ts](./src/resources/responses.ts_docs.md)
- [shared.ts](./src/resources/shared.ts_docs.md)
- [uploads.ts](./src/resources/uploads.ts_docs.md)

---


## src/resources/audio


## Folder Purpose

This folder contains 10 files related to audio

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 5 files (each with documentation and keyword files).

## Key Concepts

- **audio**
- **index**
- **speech**
- **transcriptions**
- **translations**
- **ts**

## File Organization

This folder contains 5 documented files.


### Files in src/resources/audio

- [audio.ts](./src/resources/audio/audio.ts_docs.md)
- [index.ts](./src/resources/audio/index.ts_docs.md)
- [speech.ts](./src/resources/audio/speech.ts_docs.md)
- [transcriptions.ts](./src/resources/audio/transcriptions.ts_docs.md)
- [translations.ts](./src/resources/audio/translations.ts_docs.md)

---


## src/resources/beta


## Folder Purpose

This folder contains 12 files related to beta

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **assistants**
- **beta**
- **chatkit**
- **index**
- **realtime**
- **threads**
- **ts**

## File Organization

This folder contains 6 documented files.


### Files in src/resources/beta

- [assistants.ts](./src/resources/beta/assistants.ts_docs.md)
- [beta.ts](./src/resources/beta/beta.ts_docs.md)
- [chatkit.ts](./src/resources/beta/chatkit.ts_docs.md)
- [index.ts](./src/resources/beta/index.ts_docs.md)
- [realtime.ts](./src/resources/beta/realtime.ts_docs.md)
- [threads.ts](./src/resources/beta/threads.ts_docs.md)

---


## src/resources/beta/chatkit


## Folder Purpose

This folder contains 8 files related to chatkit

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **chatkit**
- **index**
- **sessions**
- **threads**
- **ts**

## File Organization

This folder contains 4 documented files.


### Files in src/resources/beta/chatkit

- [chatkit.ts](./src/resources/beta/chatkit/chatkit.ts_docs.md)
- [index.ts](./src/resources/beta/chatkit/index.ts_docs.md)
- [sessions.ts](./src/resources/beta/chatkit/sessions.ts_docs.md)
- [threads.ts](./src/resources/beta/chatkit/threads.ts_docs.md)

---


## src/resources/beta/realtime


## Folder Purpose

This folder contains 8 files related to realtime

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **index**
- **realtime**
- **sessions**
- **transcription**
- **ts**

## File Organization

This folder contains 4 documented files.


### Files in src/resources/beta/realtime

- [index.ts](./src/resources/beta/realtime/index.ts_docs.md)
- [realtime.ts](./src/resources/beta/realtime/realtime.ts_docs.md)
- [sessions.ts](./src/resources/beta/realtime/sessions.ts_docs.md)
- [transcription-sessions.ts](./src/resources/beta/realtime/transcription-sessions.ts_docs.md)

---


## src/resources/beta/threads


## Folder Purpose

This folder contains 8 files related to threads

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **index**
- **messages**
- **runs**
- **threads**
- **ts**

## File Organization

This folder contains 4 documented files.


### Files in src/resources/beta/threads

- [index.ts](./src/resources/beta/threads/index.ts_docs.md)
- [messages.ts](./src/resources/beta/threads/messages.ts_docs.md)
- [runs.ts](./src/resources/beta/threads/runs.ts_docs.md)
- [threads.ts](./src/resources/beta/threads/threads.ts_docs.md)

---


## src/resources/beta/threads/runs


## Folder Purpose

This folder contains 6 files related to runs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **index**
- **runs**
- **steps**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/beta/threads/runs

- [index.ts](./src/resources/beta/threads/runs/index.ts_docs.md)
- [runs.ts](./src/resources/beta/threads/runs/runs.ts_docs.md)
- [steps.ts](./src/resources/beta/threads/runs/steps.ts_docs.md)

---


## src/resources/chat


## Folder Purpose

This folder contains 6 files related to chat

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **chat**
- **completions**
- **index**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/chat

- [chat.ts](./src/resources/chat/chat.ts_docs.md)
- [completions.ts](./src/resources/chat/completions.ts_docs.md)
- [index.ts](./src/resources/chat/index.ts_docs.md)

---


## src/resources/chat/completions


## Folder Purpose

This folder contains 6 files related to completions

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **completions**
- **index**
- **messages**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/chat/completions

- [completions.ts](./src/resources/chat/completions/completions.ts_docs.md)
- [index.ts](./src/resources/chat/completions/index.ts_docs.md)
- [messages.ts](./src/resources/chat/completions/messages.ts_docs.md)

---


## src/resources/containers


## Folder Purpose

This folder contains 6 files related to containers

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **containers**
- **files**
- **index**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/containers

- [containers.ts](./src/resources/containers/containers.ts_docs.md)
- [files.ts](./src/resources/containers/files.ts_docs.md)
- [index.ts](./src/resources/containers/index.ts_docs.md)

---


## src/resources/containers/files


## Folder Purpose

This folder contains 6 files related to files

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **content**
- **files**
- **index**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/containers/files

- [content.ts](./src/resources/containers/files/content.ts_docs.md)
- [files.ts](./src/resources/containers/files/files.ts_docs.md)
- [index.ts](./src/resources/containers/files/index.ts_docs.md)

---


## src/resources/conversations


## Folder Purpose

This folder contains 6 files related to conversations

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **conversations**
- **index**
- **items**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/conversations

- [conversations.ts](./src/resources/conversations/conversations.ts_docs.md)
- [index.ts](./src/resources/conversations/index.ts_docs.md)
- [items.ts](./src/resources/conversations/items.ts_docs.md)

---


## src/resources/evals


## Folder Purpose

This folder contains 6 files related to evals

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **evals**
- **index**
- **runs**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/evals

- [evals.ts](./src/resources/evals/evals.ts_docs.md)
- [index.ts](./src/resources/evals/index.ts_docs.md)
- [runs.ts](./src/resources/evals/runs.ts_docs.md)

---


## src/resources/evals/runs


## Folder Purpose

This folder contains 6 files related to runs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **index**
- **items**
- **output**
- **runs**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/evals/runs

- [index.ts](./src/resources/evals/runs/index.ts_docs.md)
- [output-items.ts](./src/resources/evals/runs/output-items.ts_docs.md)
- [runs.ts](./src/resources/evals/runs/runs.ts_docs.md)

---


## src/resources/fine-tuning


## Folder Purpose

This folder contains 12 files related to fine-tuning

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **alpha**
- **checkpoints**
- **fine**
- **index**
- **jobs**
- **methods**
- **ts**
- **tuning**

## File Organization

This folder contains 6 documented files.


### Files in src/resources/fine-tuning

- [alpha.ts](./src/resources/fine-tuning/alpha.ts_docs.md)
- [checkpoints.ts](./src/resources/fine-tuning/checkpoints.ts_docs.md)
- [fine-tuning.ts](./src/resources/fine-tuning/fine-tuning.ts_docs.md)
- [index.ts](./src/resources/fine-tuning/index.ts_docs.md)
- [jobs.ts](./src/resources/fine-tuning/jobs.ts_docs.md)
- [methods.ts](./src/resources/fine-tuning/methods.ts_docs.md)

---


## src/resources/fine-tuning/alpha


## Folder Purpose

This folder contains 6 files related to alpha

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **alpha**
- **graders**
- **index**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/fine-tuning/alpha

- [alpha.ts](./src/resources/fine-tuning/alpha/alpha.ts_docs.md)
- [graders.ts](./src/resources/fine-tuning/alpha/graders.ts_docs.md)
- [index.ts](./src/resources/fine-tuning/alpha/index.ts_docs.md)

---


## src/resources/fine-tuning/checkpoints


## Folder Purpose

This folder contains 6 files related to checkpoints

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **checkpoints**
- **index**
- **permissions**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/fine-tuning/checkpoints

- [checkpoints.ts](./src/resources/fine-tuning/checkpoints/checkpoints.ts_docs.md)
- [index.ts](./src/resources/fine-tuning/checkpoints/index.ts_docs.md)
- [permissions.ts](./src/resources/fine-tuning/checkpoints/permissions.ts_docs.md)

---


## src/resources/fine-tuning/jobs


## Folder Purpose

This folder contains 6 files related to jobs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **checkpoints**
- **index**
- **jobs**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/fine-tuning/jobs

- [checkpoints.ts](./src/resources/fine-tuning/jobs/checkpoints.ts_docs.md)
- [index.ts](./src/resources/fine-tuning/jobs/index.ts_docs.md)
- [jobs.ts](./src/resources/fine-tuning/jobs/jobs.ts_docs.md)

---


## src/resources/graders


## Folder Purpose

This folder contains 6 files related to graders

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **grader**
- **graders**
- **index**
- **models**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/graders

- [grader-models.ts](./src/resources/graders/grader-models.ts_docs.md)
- [graders.ts](./src/resources/graders/graders.ts_docs.md)
- [index.ts](./src/resources/graders/index.ts_docs.md)

---


## src/resources/realtime


## Folder Purpose

This folder contains 8 files related to realtime

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **calls**
- **client**
- **index**
- **realtime**
- **secrets**
- **ts**

## File Organization

This folder contains 4 documented files.


### Files in src/resources/realtime

- [calls.ts](./src/resources/realtime/calls.ts_docs.md)
- [client-secrets.ts](./src/resources/realtime/client-secrets.ts_docs.md)
- [index.ts](./src/resources/realtime/index.ts_docs.md)
- [realtime.ts](./src/resources/realtime/realtime.ts_docs.md)

---


## src/resources/responses


## Folder Purpose

This folder contains 8 files related to responses

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **index**
- **input**
- **items**
- **responses**
- **tokens**
- **ts**

## File Organization

This folder contains 4 documented files.


### Files in src/resources/responses

- [index.ts](./src/resources/responses/index.ts_docs.md)
- [input-items.ts](./src/resources/responses/input-items.ts_docs.md)
- [input-tokens.ts](./src/resources/responses/input-tokens.ts_docs.md)
- [responses.ts](./src/resources/responses/responses.ts_docs.md)

---


## src/resources/uploads


## Folder Purpose

This folder contains 6 files related to uploads

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **index**
- **parts**
- **ts**
- **uploads**

## File Organization

This folder contains 3 documented files.


### Files in src/resources/uploads

- [index.ts](./src/resources/uploads/index.ts_docs.md)
- [parts.ts](./src/resources/uploads/parts.ts_docs.md)
- [uploads.ts](./src/resources/uploads/uploads.ts_docs.md)

---


## src/resources/vector-stores


## Folder Purpose

This folder contains 8 files related to vector-stores

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 4 files (each with documentation and keyword files).

## Key Concepts

- **batches**
- **file**
- **files**
- **index**
- **stores**
- **ts**
- **vector**

## File Organization

This folder contains 4 documented files.


### Files in src/resources/vector-stores

- [file-batches.ts](./src/resources/vector-stores/file-batches.ts_docs.md)
- [files.ts](./src/resources/vector-stores/files.ts_docs.md)
- [index.ts](./src/resources/vector-stores/index.ts_docs.md)
- [vector-stores.ts](./src/resources/vector-stores/vector-stores.ts_docs.md)

---


## tests


## Folder Purpose

Contains test files and test utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 11 files (each with documentation and keyword files).

## Key Concepts

- **Headers**
- **Items**
- **Query**
- **base**
- **build**
- **form**
- **index**
- **log**
- **path**
- **responses**

## File Organization

This folder contains 11 documented files.


### Files in tests

- [base64.test.ts](./tests/base64.test.ts_docs.md)
- [buildHeaders.test.ts](./tests/buildHeaders.test.ts_docs.md)
- [form.test.ts](./tests/form.test.ts_docs.md)
- [index.test.ts](./tests/index.test.ts_docs.md)
- [log.test.ts](./tests/log.test.ts_docs.md)
- [path.test.ts](./tests/path.test.ts_docs.md)
- [responses.test.ts](./tests/responses.test.ts_docs.md)
- [responsesItems.test.ts](./tests/responsesItems.test.ts_docs.md)
- [streaming.test.ts](./tests/streaming.test.ts_docs.md)
- [stringifyQuery.test.ts](./tests/stringifyQuery.test.ts_docs.md)
- [uploads.test.ts](./tests/uploads.test.ts_docs.md)

---


## tests/_vendor


## Folder Purpose

This folder contains 0 files related to _vendor

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

*Concepts to be defined*

## File Organization

This folder contains 0 documented files.


---


## tests/_vendor/partial-json-parser


## Folder Purpose

This folder contains 2 files related to partial-json-parser

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **json**
- **parsing**
- **partial**
- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in tests/_vendor/partial-json-parser

- [partial-json-parsing.test.ts](./tests/_vendor/partial-json-parser/partial-json-parsing.test.ts_docs.md)

---


## tests/api-resources


## Folder Purpose

This folder contains 22 files related to api-resources

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 11 files (each with documentation and keyword files).

## Key Concepts

- **base**
- **batches**
- **completions**
- **embeddings**
- **files**
- **float**
- **images**
- **json**
- **models**
- **moderations**

## File Organization

This folder contains 11 documented files.


### Files in tests/api-resources

- [batches.test.ts](./tests/api-resources/batches.test.ts_docs.md)
- [completions.test.ts](./tests/api-resources/completions.test.ts_docs.md)
- [embeddings-base64-response.json](./tests/api-resources/embeddings-base64-response.json_docs.md)
- [embeddings-float-response.json](./tests/api-resources/embeddings-float-response.json_docs.md)
- [embeddings.test.ts](./tests/api-resources/embeddings.test.ts_docs.md)
- [files.test.ts](./tests/api-resources/files.test.ts_docs.md)
- [images.test.ts](./tests/api-resources/images.test.ts_docs.md)
- [models.test.ts](./tests/api-resources/models.test.ts_docs.md)
- [moderations.test.ts](./tests/api-resources/moderations.test.ts_docs.md)
- [videos.test.ts](./tests/api-resources/videos.test.ts_docs.md)
- [webhooks.test.ts](./tests/api-resources/webhooks.test.ts_docs.md)

---


## tests/api-resources/audio


## Folder Purpose

This folder contains 6 files related to audio

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **speech**
- **test**
- **transcriptions**
- **translations**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in tests/api-resources/audio

- [speech.test.ts](./tests/api-resources/audio/speech.test.ts_docs.md)
- [transcriptions.test.ts](./tests/api-resources/audio/transcriptions.test.ts_docs.md)
- [translations.test.ts](./tests/api-resources/audio/translations.test.ts_docs.md)

---


## tests/api-resources/beta


## Folder Purpose

This folder contains 2 files related to beta

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **assistants**
- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in tests/api-resources/beta

- [assistants.test.ts](./tests/api-resources/beta/assistants.test.ts_docs.md)

---


## tests/api-resources/beta/chatkit


## Folder Purpose

This folder contains 4 files related to chatkit

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **sessions**
- **test**
- **threads**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/beta/chatkit

- [sessions.test.ts](./tests/api-resources/beta/chatkit/sessions.test.ts_docs.md)
- [threads.test.ts](./tests/api-resources/beta/chatkit/threads.test.ts_docs.md)

---


## tests/api-resources/beta/threads


## Folder Purpose

This folder contains 4 files related to threads

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **messages**
- **test**
- **threads**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/beta/threads

- [messages.test.ts](./tests/api-resources/beta/threads/messages.test.ts_docs.md)
- [threads.test.ts](./tests/api-resources/beta/threads/threads.test.ts_docs.md)

---


## tests/api-resources/beta/threads/runs


## Folder Purpose

This folder contains 4 files related to runs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **runs**
- **steps**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/beta/threads/runs

- [runs.test.ts](./tests/api-resources/beta/threads/runs/runs.test.ts_docs.md)
- [steps.test.ts](./tests/api-resources/beta/threads/runs/steps.test.ts_docs.md)

---


## tests/api-resources/chat


## Folder Purpose

This folder contains 0 files related to chat

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

*Concepts to be defined*

## File Organization

This folder contains 0 documented files.


---


## tests/api-resources/chat/completions


## Folder Purpose

This folder contains 4 files related to completions

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **completions**
- **messages**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/chat/completions

- [completions.test.ts](./tests/api-resources/chat/completions/completions.test.ts_docs.md)
- [messages.test.ts](./tests/api-resources/chat/completions/messages.test.ts_docs.md)

---


## tests/api-resources/containers


## Folder Purpose

This folder contains 2 files related to containers

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **containers**
- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in tests/api-resources/containers

- [containers.test.ts](./tests/api-resources/containers/containers.test.ts_docs.md)

---


## tests/api-resources/containers/files


## Folder Purpose

This folder contains 4 files related to files

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **content**
- **files**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/containers/files

- [content.test.ts](./tests/api-resources/containers/files/content.test.ts_docs.md)
- [files.test.ts](./tests/api-resources/containers/files/files.test.ts_docs.md)

---


## tests/api-resources/conversations


## Folder Purpose

This folder contains 4 files related to conversations

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **conversations**
- **items**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/conversations

- [conversations.test.ts](./tests/api-resources/conversations/conversations.test.ts_docs.md)
- [items.test.ts](./tests/api-resources/conversations/items.test.ts_docs.md)

---


## tests/api-resources/evals


## Folder Purpose

This folder contains 2 files related to evals

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **evals**
- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in tests/api-resources/evals

- [evals.test.ts](./tests/api-resources/evals/evals.test.ts_docs.md)

---


## tests/api-resources/evals/runs


## Folder Purpose

This folder contains 4 files related to runs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **items**
- **output**
- **runs**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/evals/runs

- [output-items.test.ts](./tests/api-resources/evals/runs/output-items.test.ts_docs.md)
- [runs.test.ts](./tests/api-resources/evals/runs/runs.test.ts_docs.md)

---


## tests/api-resources/fine-tuning


## Folder Purpose

This folder contains 0 files related to fine-tuning

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

*Concepts to be defined*

## File Organization

This folder contains 0 documented files.


---


## tests/api-resources/fine-tuning/alpha


## Folder Purpose

This folder contains 2 files related to alpha

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **graders**
- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in tests/api-resources/fine-tuning/alpha

- [graders.test.ts](./tests/api-resources/fine-tuning/alpha/graders.test.ts_docs.md)

---


## tests/api-resources/fine-tuning/checkpoints


## Folder Purpose

This folder contains 2 files related to checkpoints

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **permissions**
- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in tests/api-resources/fine-tuning/checkpoints

- [permissions.test.ts](./tests/api-resources/fine-tuning/checkpoints/permissions.test.ts_docs.md)

---


## tests/api-resources/fine-tuning/jobs


## Folder Purpose

This folder contains 4 files related to jobs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **checkpoints**
- **jobs**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/fine-tuning/jobs

- [checkpoints.test.ts](./tests/api-resources/fine-tuning/jobs/checkpoints.test.ts_docs.md)
- [jobs.test.ts](./tests/api-resources/fine-tuning/jobs/jobs.test.ts_docs.md)

---


## tests/api-resources/realtime


## Folder Purpose

This folder contains 4 files related to realtime

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **calls**
- **client**
- **secrets**
- **test**
- **ts**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/realtime

- [calls.test.ts](./tests/api-resources/realtime/calls.test.ts_docs.md)
- [client-secrets.test.ts](./tests/api-resources/realtime/client-secrets.test.ts_docs.md)

---


## tests/api-resources/responses


## Folder Purpose

This folder contains 6 files related to responses

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **input**
- **items**
- **responses**
- **test**
- **tokens**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in tests/api-resources/responses

- [input-items.test.ts](./tests/api-resources/responses/input-items.test.ts_docs.md)
- [input-tokens.test.ts](./tests/api-resources/responses/input-tokens.test.ts_docs.md)
- [responses.test.ts](./tests/api-resources/responses/responses.test.ts_docs.md)

---


## tests/api-resources/uploads


## Folder Purpose

This folder contains 4 files related to uploads

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 2 files (each with documentation and keyword files).

## Key Concepts

- **parts**
- **test**
- **ts**
- **uploads**

## File Organization

This folder contains 2 documented files.


### Files in tests/api-resources/uploads

- [parts.test.ts](./tests/api-resources/uploads/parts.test.ts_docs.md)
- [uploads.test.ts](./tests/api-resources/uploads/uploads.test.ts_docs.md)

---


## tests/api-resources/vector-stores


## Folder Purpose

This folder contains 6 files related to vector-stores

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **batches**
- **file**
- **files**
- **stores**
- **test**
- **ts**
- **vector**

## File Organization

This folder contains 3 documented files.


### Files in tests/api-resources/vector-stores

- [file-batches.test.ts](./tests/api-resources/vector-stores/file-batches.test.ts_docs.md)
- [files.test.ts](./tests/api-resources/vector-stores/files.test.ts_docs.md)
- [vector-stores.test.ts](./tests/api-resources/vector-stores/vector-stores.test.ts_docs.md)

---


## tests/helpers


## Folder Purpose

Contains helper utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **test**
- **ts**
- **zod**

## File Organization

This folder contains 1 documented files.


### Files in tests/helpers

- [zod.test.ts](./tests/helpers/zod.test.ts_docs.md)

---


## tests/internal


## Folder Purpose

This folder contains 0 files related to internal

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

*Concepts to be defined*

## File Organization

This folder contains 0 documented files.


---


## tests/internal/decoders


## Folder Purpose

This folder contains 2 files related to decoders

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **line**
- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in tests/internal/decoders

- [line.test.ts](./tests/internal/decoders/line.test.ts_docs.md)

---


## tests/lib


## Folder Purpose

Contains library code and utilities

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 6 files (each with documentation and keyword files).

## Key Concepts

- **Chat**
- **Completion**
- **Functions**
- **Response**
- **Run**
- **Stream**
- **azure**
- **parser**
- **test**
- **transform**

## File Organization

This folder contains 6 documented files.


### Files in tests/lib

- [ChatCompletionRunFunctions.test.ts](./tests/lib/ChatCompletionRunFunctions.test.ts_docs.md)
- [ChatCompletionStream.test.ts](./tests/lib/ChatCompletionStream.test.ts_docs.md)
- [ResponseStream.test.ts](./tests/lib/ResponseStream.test.ts_docs.md)
- [azure.test.ts](./tests/lib/azure.test.ts_docs.md)
- [parser.test.ts](./tests/lib/parser.test.ts_docs.md)
- [transform.test.ts](./tests/lib/transform.test.ts_docs.md)

---


## tests/lib/__snapshots__


## Folder Purpose

This folder contains 6 files related to __snapshots__

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **Chat**
- **Completion**
- **Response**
- **Stream**
- **parser**
- **snap**
- **test**
- **ts**

## File Organization

This folder contains 3 documented files.


### Files in tests/lib/__snapshots__

- [ChatCompletionStream.test.ts.snap](./tests/lib/__snapshots__/ChatCompletionStream.test.ts.snap_docs.md)
- [ResponseStream.test.ts.snap](./tests/lib/__snapshots__/ResponseStream.test.ts.snap_docs.md)
- [parser.test.ts.snap](./tests/lib/__snapshots__/parser.test.ts.snap_docs.md)

---


## tests/qs


## Folder Purpose

This folder contains 6 files related to qs

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **cases**
- **empty**
- **keys**
- **stringify**
- **test**
- **ts**
- **utils**

## File Organization

This folder contains 3 documented files.


### Files in tests/qs

- [empty-keys-cases.ts](./tests/qs/empty-keys-cases.ts_docs.md)
- [stringify.test.ts](./tests/qs/stringify.test.ts_docs.md)
- [utils.test.ts](./tests/qs/utils.test.ts_docs.md)

---


## tests/streaming


## Folder Purpose

This folder contains 0 files related to streaming

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 0 files (each with documentation and keyword files).

## Key Concepts

*Concepts to be defined*

## File Organization

This folder contains 0 documented files.


---


## tests/streaming/assistants


## Folder Purpose

This folder contains 2 files related to assistants

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 1 files (each with documentation and keyword files).

## Key Concepts

- **assistant**
- **test**
- **ts**

## File Organization

This folder contains 1 documented files.


### Files in tests/streaming/assistants

- [assistant.test.ts](./tests/streaming/assistants/assistant.test.ts_docs.md)

---


## tests/utils


## Folder Purpose

Contains utility functions

## Overview

This folder is part of the OpenAI Node.js library structure. It contains 3 files (each with documentation and keyword files).

## Key Concepts

- **fetch**
- **mock**
- **snapshots**
- **ts**
- **typing**

## File Organization

This folder contains 3 documented files.


### Files in tests/utils

- [mock-fetch.ts](./tests/utils/mock-fetch.ts_docs.md)
- [mock-snapshots.ts](./tests/utils/mock-snapshots.ts_docs.md)
- [typing.ts](./tests/utils/typing.ts_docs.md)

---

