# Weekly Maintenance Log

Updated automatically by the [Weekly Maintenance](.github/workflows/weekly-maintenance.yml) GitHub Actions workflow (every Friday at 14:00 UTC).

Manual runs are available via **Actions → Weekly Maintenance → Run workflow**.

## 2026-06-05 00:19 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 144 packages, and audited 145 packages in 748ms

25 packages are looking for funding
  run `npm fund` for details

7 vulnerabilities (3 moderate, 4 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

▶ API endpoints
  ✔ GET /api/health returns OK (13.326583ms)
  ✔ GET /api/ready returns 503 when OpenAI key is missing (2.569709ms)
  ✔ GET /api/ready returns 200 when OpenAI key is configured (2.193083ms)
  ✔ POST /api/classify rejects invalid payloads (4.9045ms)
  ✔ POST /api/classify rejects missing stem for multiple choice (2.876042ms)
  ✔ echoes X-Request-Id when provided (1.158541ms)
✔ API endpoints (27.614459ms)
▶ server startup
  ✔ listen only when executed directly (0.050542ms)
✔ server startup (0.10375ms)
ℹ tests 7
ℹ suites 2
ℹ pass 7
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 177.22075
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-06-05 00:20 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

7 vulnerabilities (3 moderate, 4 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 23.251074
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.677355
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.951472
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 8.597447
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.065314
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.677892
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 45.601869
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.141865
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.32696
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 249.987267
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-06-05 00:28 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

7 vulnerabilities (3 moderate, 4 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 22.573845
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.841732
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.941482
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 8.783213
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.087861
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.564976
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 45.223454
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.131647
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.314842
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 259.069097
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-06-05 16:29 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

7 vulnerabilities (3 moderate, 4 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 21.746622
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.454691
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.672327
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 7.880213
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 2.813701
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.4359
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 42.267206
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.124224
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.292059
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 218.998005
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-06-12 16:42 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

7 vulnerabilities (3 moderate, 4 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 24.503844
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.642428
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.37003
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 10.748432
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.405024
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.075619
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 51.236052
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.145131
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.332562
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 259.156305
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-06-19 16:31 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (3 moderate, 5 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 23.965326
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.035638
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.11251
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.028614
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.334085
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.819222
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 47.786443
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.148818
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.397143
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 261.305755
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-06-26 16:13 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (3 moderate, 5 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 24.143084
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.989924
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.050293
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.284228
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.314496
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.816147
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 48.033768
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.222726
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.533153
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 257.028742
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-07-03 15:51 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (3 moderate, 5 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 25.541464
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.679309
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.389968
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.077971
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.471792
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.059715
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 50.723564
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.143665
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.332567
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 272.068039
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-07-10 16:23 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (3 moderate, 5 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 25.001563
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.805851
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.820992
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.621443
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.122782
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.640361
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 48.360874
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.131225
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.305366
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 260.919027
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-07-17 15:10 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (3 moderate, 5 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 23.848352
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.493575
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.419584
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.558781
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.493242
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.021188
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 49.369155
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.157916
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.360435
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 268.127336
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-07-24 15:23 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 24.021154
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.117869
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.189096
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.594641
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.598316
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.908079
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 48.879264
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.137525
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.363932
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 271.006821
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-07-31 16:00 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 22.741994
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.694135
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.954062
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 10.546608
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.171518
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.616246
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 47.125604
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.131265
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.313111
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 262.980295
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-08-07 14:50 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 25.038855
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.668589
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.429097
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 10.838127
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.481725
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.440448
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 52.335873
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.143258
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.331418
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 261.396115
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-08-14 14:47 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 20.316258
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 6.174631
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.931998
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 10.315955
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.090085
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.570188
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 46.699456
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.132558
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.306148
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 256.827917
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-08-21 14:31 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 22.841285
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.880257
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.922363
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 8.872025
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.167717
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.60434
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 45.707817
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.129542
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.312454
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 257.99904
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-08-28 23:22 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 23.172946
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.69916
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.987829
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 8.713763
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.148848
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.704443
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 45.892179
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.143888
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.357705
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 253.277787
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-09-04 17:21 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 2s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 28.048183
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.78008
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.460659
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.315636
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.61192
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.105148
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 53.769966
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.146623
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.370619
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 278.319573
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-09-11 17:29 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 950ms

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 19.881871
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.963494
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.81062
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.174053
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.083517
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.56288
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 42.645929
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.110949
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.26102
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 217.988689
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-09-18 17:28 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 22.755993
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 6.879159
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.491122
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 11.001762
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.522672
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.056074
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 52.166173
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.144873
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.328739
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 261.566129
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-09-25 18:13 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 2s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 27.359762
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.762635
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.480195
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 11.176566
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.558231
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.175447
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 54.956987
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.148026
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.346736
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 287.439178
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-10-02 18:57 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

8 vulnerabilities (2 moderate, 6 high)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 26.560148
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 5.122212
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.581203
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 11.832913
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.825491
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.404682
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 55.986603
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.156283
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.350507
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 286.505523
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-10-09 19:14 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

12 vulnerabilities (2 moderate, 9 high, 1 critical)

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 23.854964
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.895075
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.000999
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 10.750104
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.183261
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.735692
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 48.850537
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.146064
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.337824
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 260.43441
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-10-16 17:47 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

12 vulnerabilities (2 moderate, 9 high, 1 critical)

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 26.974319
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.11455
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.157534
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 9.318574
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.353409
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.851472
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 51.274046
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.185687
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.378837
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 265.062613
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-10-23 18:04 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 814ms

25 packages are looking for funding
  run `npm fund` for details

9 vulnerabilities (2 moderate, 6 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 15.858477
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 2.623349
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.011256
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 5.805653
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 2.133203
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 1.824597
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 31.128178
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.084542
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.204113
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 161.637433
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-10-30 18:57 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

9 vulnerabilities (1 moderate, 7 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 23.846791
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.757019
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.995861
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 8.606407
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.15537
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.749809
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 46.568371
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.178856
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.370876
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 260.264214
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-11-06 20:13 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

9 vulnerabilities (1 moderate, 7 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 24.829669
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.807238
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.978557
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 10.71413
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.907757
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.412039
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 51.165709
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.18704
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.433662
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 276.536047
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-11-13 20:44 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

9 vulnerabilities (1 moderate, 7 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 22.836267
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 3.71561
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.974405
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 10.560875
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.122804
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.180543
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 47.76513
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.142709
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.331964
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 257.691698
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-11-20 21:40 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 856ms

25 packages are looking for funding
  run `npm fund` for details

9 vulnerabilities (1 moderate, 7 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 17.353628
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 2.844339
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.289879
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 6.733694
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 2.422587
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 1.99651
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 34.684741
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.098928
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.237115
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 199.918485
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-11-27 22:28 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 1s

25 packages are looking for funding
  run `npm fund` for details

9 vulnerabilities (1 moderate, 7 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 25.268706
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 4.670758
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 3.461733
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 10.966353
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 3.549587
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 3.151866
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 52.580571
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.188111
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.446553
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 278.802044
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-12-04 21:47 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 936ms

25 packages are looking for funding
  run `npm fund` for details

9 vulnerabilities (1 moderate, 7 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 16.57784
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 5.016931
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.287284
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 6.984627
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 2.502887
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 2.057581
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 36.437092
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.101362
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.236414
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 209.116931
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```

## 2026-12-12 06:54 UTC

**Overall:** PASS

- **Backend tests (npm ci && npm test):** pass

```
PASS
added 143 packages, and audited 144 packages in 659ms

25 packages are looking for funding
  run `npm fund` for details

9 vulnerabilities (1 moderate, 7 high, 1 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.

> study-assistant-overlay-backend@1.0.0 test
> node --test tests/*.test.js

TAP version 13
# Subtest: API endpoints
    # Subtest: GET /api/health returns OK
    ok 1 - GET /api/health returns OK
      ---
      duration_ms: 16.82839
      ...
    # Subtest: GET /api/ready returns 503 when OpenAI key is missing
    ok 2 - GET /api/ready returns 503 when OpenAI key is missing
      ---
      duration_ms: 2.808871
      ...
    # Subtest: GET /api/ready returns 200 when OpenAI key is configured
    ok 3 - GET /api/ready returns 200 when OpenAI key is configured
      ---
      duration_ms: 2.125778
      ...
    # Subtest: POST /api/classify rejects invalid payloads
    ok 4 - POST /api/classify rejects invalid payloads
      ---
      duration_ms: 6.145225
      ...
    # Subtest: POST /api/classify rejects missing stem for multiple choice
    ok 5 - POST /api/classify rejects missing stem for multiple choice
      ---
      duration_ms: 2.306249
      ...
    # Subtest: echoes X-Request-Id when provided
    ok 6 - echoes X-Request-Id when provided
      ---
      duration_ms: 1.957596
      ...
    1..6
ok 1 - API endpoints
  ---
  duration_ms: 33.101473
  type: 'suite'
  ...
# Subtest: server startup
    # Subtest: listen only when executed directly
    ok 1 - listen only when executed directly
      ---
      duration_ms: 0.089454
      ...
    1..1
ok 2 - server startup
  ---
  duration_ms: 0.216467
  type: 'suite'
  ...
1..2
# tests 7
# suites 2
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 169.737769
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
```

- **Frontend syntax (content.js):** pass

```
PASS
```

- **Frontend syntax (background.js):** pass

```
PASS
```

- **Frontend syntax (popup.js):** pass

```
PASS
```

- **manifest.json parse:** pass

```
PASS
```
