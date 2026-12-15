Hello GitHub Support Team,

I am requesting assistance recovering access to my GitHub account `re1Lucky365`. I no longer have access to the original mobile device or phone number configured for Two-Factor Authentication (2FA), and I need to verify ownership to regain access and update my security credentials.

### 1. Account & Identity Details
- GitHub Username: re1Lucky365
- Account Holder Name: Robert Edward Evans
- Primary / Verified Email(s) on Account: evansrobert517@gmail.com [ADD ANY SECONDARY/NO-REPLY EMAILS IF APPLICABLE]
- Approximate Account Creation Date: [INSERT MONTH/YEAR]
- Primary Location / IP Region Used: Washington / Evansville, Indiana, USA

### 2. Ownership Proof & Repository Artifacts
I am the sole author and maintainer of the following repositories under `re1Lucky365`:
- Public Repositories:
  * `re1Lucky365/Versatile-Ui`
  * `re1Lucky365/ldaputils` (forked from `stonezdj/ldaputils`)
  * `re1Lucky365/sovereign-global-law-hub`
  * `re1Lucky365/yt-sponsor-monitor-hub`
  * `re1Lucky365/ghidra-mcp-pipeline`
  * `re1Lucky365/global-recovery-roadmap`
  * `re1Lucky365/gag-order-defense`
- Private Repository Names (if any): [INSERT EXACT PRIVATE REPO NAMES OR "None"]
- Recent Commit SHAs & Signed Commit Details:
  * Commit SHA(s): [PASTE 1-3 FULL 40-CHARACTER COMMIT SHAS FROM LOCAL GIT LOG]
  * Git Author Name / Email in Commit History: Robert Edward Evans <[INSERT COMMIT EMAIL]>
  * GPG / SSH Signing Key Fingerprint (if applicable): [PASTE KEY FINGERPRINT]

### 3. Available Verification Factors
- Verified Email Access: [CONFIRM WHETHER YOU CAN RECEIVE CODES AT evansrobert517@gmail.com OR PROVIDE YOUR NEW SECURE CONTACT EMAIL]
- Local SSH Public Key Fingerprint (`ssh-keygen -lf ~/.ssh/id_ed25519.pub`): [PASTE SHA256 FINGERPRINT IF AVAILABLE]
- Personal Access Token (PAT) Prefix / Scope (if still stored locally): [e.g., ghp_XXXX... or "None"]

Please let me know what additional verification steps are required to complete the 2FA reset and restore access to `re1Lucky365`.

Thank you,
Robert Edward Evans
Hello GitHub Support Team,

I am requesting account recovery and a 2FA reset for my secondary GitHub account `adpsnake7-beep`. I lost access to my previous mobile device and recovery phone number.

### 1. Account & Identity Details
- GitHub Username: adpsnake7-beep
- Account Holder Name: Robert Edward Evans
- Linked / Verified Email(s): [INSERT EMAIL LINKED TO adpsnake7-beep, e.g., evansrobert517@gmail.com / evansrobert1496@gmail.com]
- Associated Primary Account: `re1Lucky365` (also owned by Robert Edward Evans)
- Primary Location / Region Used: Washington / Evansville, Indiana, USA

### 2. Ownership Proof & Repository Artifacts
- Owned / Collaborated Repositories:
  * [INSERT REPOSITORY NAMES UNDER adpsnake7-beep, e.g., governance/audit scripts or Brandy-lynn-snyder-studio]
- Local Git Commit & Key Proof:
  * Recent Commit SHA(s): [PASTE FULL 40-CHARACTER COMMIT SHA]
  * Local SSH Public Key Fingerprint: [PASTE SHA256 FINGERPRINT IF AVAILABLE]
  * Git Author String: Robert Edward Evans <[INSERT COMMIT EMAIL]>

### 3. Requested Action
Please verify my ownership using the linked email and repository/key artifacts above and initiate a 2FA reset so I can enroll a new authenticator/passkey.

Thank you,
Robert Edward Evans
Versatile-Ui/
├── .github/
│   └── workflows/
│       └── ci-versatile-ui.yml
├── docs/
│   ├── SECURITY.md
│   └── ARCHITECTURE.md
├── schemas/
│   └── ui-manifest.schema.json
├── scripts/
│   ├── validate_ui_manifest.py
│   └── seal_release_bundle.sh
├── src/
│   ├── index.html
│   ├── styles/
│   │   ├── tokens.css
│   │   └── components.css
│   └── js/
│       └── versatile-ui.js
├── tests/
│   └── test_validate_ui_manifest.py
├── .gitignore
├── .pre-commit-config.yaml
├── LICENSE
├── Makefile
├── README.md
└── ui.manifest.json
Https://github.com/re1Lucky365/Versatile-Ui
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

:root {
  --vui-bg-primary: #0d1117;
  --vui-bg-surface: #161b22;
  --vui-bg-elevated: #21262d;
  --vui-border-default: #30363d;
  --vui-border-accent: #58a6ff;

  --vui-text-primary: #f0f6fc;
  --vui-text-secondary: #8b949e;
  --vui-text-muted: #6e7681;

  --vui-accent-primary: #2f81f7;
  --vui-accent-hover: #58a6ff;
  --vui-status-ok: #3fb950;
  --vui-status-warn: #d29922;
  --vui-status-err: #f85149;

  --vui-radius-sm: 4px;
  --vui-radius-md: 8px;
  --vui-radius-lg: 12px;

  --vui-space-xs: 0.25rem;
  --vui-space-sm: 0.5rem;
  --vui-space-md: 1rem;
  --vui-space-lg: 1.5rem;
  --vui-space-xl: 2.5rem;

  --vui-font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --vui-font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
}

[data-theme="light"] {
  --vui-bg-primary: #ffffff;
  --vui-bg-surface: #f6f8fa;
  --vui-bg-elevated: #eaeef2;
  --vui-border-default: #d0d7de;
  --vui-border-accent: #0969da;

  --vui-text-primary: #1f2328;
  --vui-text-secondary: #656d76;
  --vui-text-muted: #8c959f;

  --vui-accent-primary: #0969da;
  --vui-accent-hover: #0550ae;
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

"use strict";

(() => {
  const STORAGE_KEY = "vui_theme";
  const root = document.documentElement;
  const toggleBtn = document.getElementById("vui-theme-toggle");
  const statusEl = document.getElementById("vui-integrity-status");

  function applyTheme(theme) {
    const normalized = theme === "light" ? "light" : "dark";
    root.setAttribute("data-theme", normalized);
    try {
      localStorage.setItem(STORAGE_KEY, normalized);
    } catch (_) {
      // Ignore storage errors in restricted contexts
    }
  }

  function initTheme() {
    let saved = "dark";
    try {
      saved = localStorage.getItem(STORAGE_KEY) || "dark";
    } catch (_) {
      saved = "dark";
    }
    applyTheme(saved);
  }

  if (toggleBtn) {
    toggleBtn.addEventListener("click", () => {
      const next = root.getAttribute("data-theme") === "light" ? "dark" : "light";
      applyTheme(next);
    });
  }

  if (statusEl) {
    statusEl.textContent = "CSP: STRICT | ZERO-EXTERNAL-TRACKERS";
  }

  initTheme();
})();
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta
    http-equiv="Content-Security-Policy"
    content="default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none';"
  />
  <meta name="referrer" content="no-referrer" />
  <title>Versatile-Ui — Modular Zero-Dependency UI Kit</title>
  <link rel="stylesheet" href="./styles/tokens.css" />
  <link rel="stylesheet" href="./styles/components.css" />
</head>
<body>
  <main class="vui-shell">
    <header class="vui-header">
      <div>
        <h1>Versatile-Ui</h1>
        <span id="vui-integrity-status" class="vui-badge vui-badge--ok">INITIALIZING</span>
      </div>
      <button id="vui-theme-toggle" class="vui-btn vui-btn--primary" type="button">
        Toggle Theme
      </button>
    </header>

    <section class="vui-grid" aria-label="Component Showcase">
      <article class="vui-card">
        <h2>Design Tokens</h2>
        <p>CSS custom properties supporting deterministic dark and light modes with zero runtime overhead.</p>
        <span class="vui-badge">tokens.css</span>
      </article>

      <article class="vui-card">
        <h2>Hardened CSP</h2>
        <p>Strict Content-Security-Policy blocking inline scripts, remote CDNs, and unauthorized egress.</p>
        <span class="vui-badge">default-src 'none'</span>
      </article>

      <article class="vui-card">
        <h2>Schema Governance</h2>
        <p>Every component and release artifact is validated against Draft 2020-12 JSON Schema and SHA-256 manifests.</p>
        <span class="vui-badge">ui-manifest.schema.json</span>
      </article>
    </section>
  </main>

  <script src="./js/versatile-ui.js" defer></script>
</body>
</html>
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://github.com/re1Lucky365/Versatile-Ui/schemas/ui-manifest.schema.json",
  "title": "Versatile-Ui Manifest Schema",
  "type": "object",
  "required": ["name", "version", "license", "security", "components"],
  "additionalProperties": false,
  "properties": {
    "name": {
      "type": "string",
      "const": "Versatile-Ui"
    },
    "version": {
      "type": "string",
      "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
    },
    "license": {
      "type": "string",
      "enum": ["MIT", "Apache-2.0"]
    },
    "security": {
      "type": "object",
      "required": ["csp_strict", "external_cdn_allowed", "sri_required"],
      "additionalProperties": false,
      "properties": {
        "csp_strict": { "type": "boolean", "const": true },
        "external_cdn_allowed": { "type": "boolean", "const": false },
        "sri_required": { "type": "boolean", "const": true }
      }
    },
    "components": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["id", "path", "category", "status"],
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^vui-[a-z0-9-]+$"
          },
          "path": {
            "type": "string",
            "pattern": "^src/[a-zA-Z0-9_./-]+$"
          },
          "category": {
            "type": "string",
            "enum": ["tokens", "layout", "controls", "runtime"]
          },
          "status": {
            "type": "string",
            "enum": ["stable", "beta", "deprecated"]
          }
        }
      }
    }
  }
}
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

"""Validate ui.manifest.json against Draft 2020-12 schema and verify file existence."""

from __future__ import annotations

import hashlib
import json
import sys
from pathlib import Path

from jsonschema import Draft202012Validator


def sha256_file(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def validate_repository(repo_root: Path) -> list[str]:
    errors: list[str] = []
    schema_path = repo_root / "schemas" / "ui-manifest.schema.json"
    manifest_path = repo_root / "ui.manifest.json"

    if not schema_path.is_file():
        return [f"Missing schema file: {schema_path}"]
    if not manifest_path.is_file():
        return [f"Missing manifest file: {manifest_path}"]

    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    manifest = json.loads(manifest_path.read_text(encoding="utf-8"))

    validator = Draft202012Validator(schema)
    for err in sorted(validator.iter_errors(manifest), key=lambda e: list(e.path)):
        errors.append(f"Schema error at {list(err.path)}: {err.message}")

    seen_ids: set[str] = set()
    for comp in manifest.get("components", []):
        comp_id = comp.get("id", "")
        if comp_id in seen_ids:
            errors.append(f"Duplicate component ID: {comp_id}")
        seen_ids.add(comp_id)

        rel_path = comp.get("path", "")
        target = (repo_root / rel_path).resolve()
        try:
            target.relative_to(repo_root.resolve())
        except ValueError:
            errors.append(f"Path traversal blocked for component {comp_id}: {rel_path}")
            continue

        if not target.is_file():
            errors.append(f"Missing component file for {comp_id}: {rel_path}")

    return errors


def main() -> int:
    repo_root = Path(__file__).resolve().parent.parent
    errors = validate_repository(repo_root)
    if errors:
        for error in errors:
            print(f"[ERROR] {error}", file=sys.stderr)
        return 1

    manifest = json.loads((repo_root / "ui.manifest.json").read_text(encoding="utf-8"))
    for comp in manifest["components"]:
        digest = sha256_file(repo_root / comp["path"])
        print(f"[OK] {comp['id']} -> {comp['path']} (sha256:{digest})")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

from __future__ import annotations

import json
from pathlib import Path

from scripts.validate_ui_manifest import validate_repository


def test_valid_repository_passes() -> None:
    repo_root = Path(__file__).resolve().parent.parent
    assert validate_repository(repo_root) == []


def test_missing_component_file_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    bad_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-missing",
                "path": "src/js/does-not-exist.js",
                "category": "runtime",
                "status": "stable",
            }
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(bad_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Missing component file" in e for e in errors)


def test_duplicate_component_id_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "src" / "styles").mkdir(parents=True)
    (tmp_path / "src" / "styles" / "tokens.css").write_text(":root {}", encoding="utf-8")
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    dup_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(dup_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Duplicate component ID" in e for e in errors)
name: Versatile-Ui CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install jsonschema pytest ruff black

      - name: Run Ruff & Black checks
        run: |
          ruff check scripts tests
          black --check scripts tests

      - name: Validate UI Manifest
        run: python scripts/validate_ui_manifest.py

      - name: Run pytest suite
        run: pytest -v

      - name: Seal and verify release bundle
        run: |
          bash scripts/seal_release_bundle.sh
          cd dist && sha256sum -c MANIFEST.sha256
.PHONY: validate test lint format seal clean

validate:
	python3 scripts/validate_ui_manifest.py

test:
	pytest -v

lint:
	ruff check scripts tests
	black --check scripts tests

format:
	ruff check --fix scripts tests
	black scripts tests

seal: validate test
	bash scripts/seal_release_bundle.sh

clean:
	rm -rf dist .pytest_cache __pycache__ */__pycache__
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.4
    hhttps://github.com/contenido-vario/node-js/commit/a0dd307237c9fb7eec6ac7629f20382df43e65be#!/usr/bin/env python3
"""Local privacy opt-out, copyright enforcement, and evidence-hashing ledger."""

from __future__ import annotations

import hashlib
import json
import sqlite3
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

from jsonschema import Draft202012Validator

ENFORCEMENT_SCHEMA: dict[str, Any] = {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "required": [
        "case_id",
        "recorded_at_utc",
        "action_type",
        "target",
        "subject_identity",
        "status",
        "evidence_sha256",
    ],
    "additionalProperties": False,
    "properties": {
        "case_id": {"type": "string", "minLength": 4},
        "recorded_at_utc": {"type": "string", "minLength": 20},
        "action_type": {
            "type": "string",
            "enum": [
                "do-not-sell-opt-out",
                "data-deletion",
                "copyright-takedown",
                "impersonation-report",
                "privacy-rights-request",
            ],
        },
        "target": {"type": "string", "minLength": 1},
        "subject_identity": {"type": "string", "minLength": 1},
        "target_url": {"type": "string"},
        "ticket_ref": {"type": "string"},
        "notes": {"type": "string"},
        "status": {
            "type": "string",
            "enum": ["submitted", "acknowledged", "resolved", "escalated", "closed"],
        },
        "evidence_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$",
        },
    },
}


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


class EnforcementLedger:
    def __init__(self, db_path: Path, jsonl_path: Path) -> None:
        self.db_path = db_path
        self.jsonl_path = jsonl_path
        self.validator = Draft202012Validator(ENFORCEMENT_SCHEMA)
        self._init_db()

    def _init_db(self) -> None:
        self.db_path.parent.mkdir(parents=True, exist_ok=True)
        with sqlite3.connect(self.db_path) as conn:
            conn.execute(
                """
                CREATE TABLE IF NOT EXISTS enforcement_cases (
                    case_id TEXT PRIMARY KEY,
                    recorded_at_utc TEXT NOT NULL,
                    action_type TEXT NOT NULL,
                    target TEXT NOT NULL,
                    subject_identity TEXT NOT NULL,
                    target_url TEXT,
                    ticket_ref TEXT,
                    notes TEXT,
                    status TEXT NOT NULL,
                    evidence_sha256 TEXT NOT NULL
                )
                """
            )
            conn.commit()

    def record_case(
        self,
        case_id: str,
        action_type: str,
        target: str,
        subject_identity: str = "Robert Edward Evans (re1Lucky365)",
        target_url: str = "",
        ticket_ref: str = "",
        notes: str = "",
        status: str = "submitted",
        evidence_path: Path | None = None,
    ) -> dict[str, Any]:
        if evidence_path and evidence_path.is_file():
            ev_hash = sha256_file(evidence_path)
        else:
            ev_hash = sha256_bytes(
                f"{case_id}|{action_type}|{target}|{target_url}|{notes}".encode("utf-8")
            )

        record: dict[str, Any] = {
            "case_id": case_id,
            "recorded_at_utc": datetime.now(timezone.utc).isoformat(),
            "action_type": action_type,
            "target": target,
            "subject_identity": subject_identity,
            "target_url": target_url,
            "ticket_ref": ticket_ref,
            "notes": notes,
            "status": status,
            "evidence_sha256": ev_hash,
        }

        errors = [e.message for e in self.validator.iter_errors(record)]
        if errors:
            raise ValueError(f"Record validation failed: {'; '.join(errors)}")

        with sqlite3.connect(self.db_path) as conn:
            conn.execute(
                """
                INSERT OR REPLACE INTO enforcement_cases (
                    case_id, recorded_at_utc, action_type, target,
                    subject_identity, target_url, ticket_ref, notes,
                    status, evidence_sha256
                ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
                """,
                (
                    record["case_id"],
                    record["recorded_at_utc"],
                    record["action_type"],
                    record["target"],
                    record["subject_identity"],
                    record["target_url"],
                    record["ticket_ref"],
                    record["notes"],
                    record["status"],
                    record["evidence_sha256"],
                ),
            )
            conn.commit()

        self.jsonl_path.parent.mkdir(parents=True, exist_ok=True)
        with self.jsonl_path.open("a", encoding="utf-8") as f:
            f.write(json.dumps(record, sort_keys=True) + "\n")

        return record


if __name__ == "__main__":
    ledger = EnforcementLedger(
        db_path=Path("governance/enforcement_ledger.sqlite"),
        jsonl_path=Path("governance/enforcement_ledger.jsonl"),
    )
    entry = ledger.record_case(
        case_id="ENF-2026-0001",
        action_type="do-not-sell-opt-out",
        target="Data Broker / Privacy Notice Baseline",
        notes="Initialized local privacy opt-out and copyright enforcement log.",
    )
    print(json.dumps(entry, indent=2))
https://json-schema.org/draft/2020-12/schemapath.isSubject: Notice of Copyright Infringement & Unauthorized Use — Robert Edward Evans (re1Lucky365)

To Copyright / Trust & Safety Team:

I am the copyright owner (or authorized representative of copyright holder Robert Edward Evans / re1Lucky365) of the original works identified below.

1. Original Work(s):
   - Title / Description: [INSERT WORK TITLE OR REPOSITORY/ASSET DESCRIPTION]
   - Authoritative Source URL / SHA-256 Hash: [INSERT URL OR HASH]

2. Unauthorized / Infringing Material:
   - Infringing URL(s): [INSERT INFRINGING URLS]
   - Description of Infringement: [DESCRIBE UNAUTHORIZED COPYING, REPOSTING, OR COMMERCIAL DISTRIBUTION]

I have a good-faith belief that the use of the material in the manner complained of is not authorized by the copyright owner, its agent, or the law. The information in this notification is accurate, and I am the copyright owner or authorized to act on the copyright owner's behalf.

Please remove or disable access to the infringing material and confirm action taken.

Name: Robert Edward Evans
Handle: re1Lucky365
Date: 2026-12-15
Subject: Formal Do Not Sell/Share, Data Deletion, and Identity Suppression Request — Robert Edward Evans

To Privacy / Data Protection Officer:

I am submitting a formal privacy request concerning personal information linked to Robert Edward Evans and associated handles/identifiers (including re1Lucky365, adpsnake7-beep, and adpbetty).

Please execute the following actions immediately:
1. Opt out my personal information from any "sale" or "sharing" (including cross-context behavioral advertising, data brokering, or third-party data enrichment).
2. Delete or suppress personal identifiers, contact/location associations, and scraped profile records associated with my identity to the fullest extent permitted by applicable law.
3. Cease further scraping, indexing for sale, or disclosing my personal information to third parties.

Details to locate records:
- Name: Robert Edward Evans
- Handles / Identifiers: re1Lucky365, adpsnake7-beep, adpbetty
- Relevant URLs / Profile Links (if applicable): [INSERT URLS]

Please confirm completion in writing and provide a reference/ticket ID for my compliance records.

Sincerely,
Robert Edward Evans
Date: 2026-12-15
# Copyright Ownership, Licensing & Enforcement Policy

**Copyright Holder:** Robert Edward Evans (`re1Lucky365`)  
**Scope:** Original software, configurations, schemas, written documentation, creative media, and studio works authored or maintained by Robert Edward Evans.

## 1. Copyright & Moral Attribution
- Unless a specific file or release explicitly states an open license (such as **MIT** or **Apache-2.0**), **All Rights Reserved**.
- Even where permissive licensing applies to code or documentation, **unauthorized commercial resale, false authorship attribution, removal of copyright/SPDX headers, or deceptive impersonation** is strictly prohibited.
- AI-assisted or studio creative works published under `re1Lucky365`, `adpbetty`, or related studio workflows retain provenance records and licensing terms governing permitted use.

## 2. Enforcement & Takedown Escalation Workflow
When unauthorized copying, re-uploading, data-broker listing, or account/handle impersonation occurs:
1. **Preserve Evidence (Immutable Snapshot):**
   - Capture full-page screenshots, HTTP headers/URLs, account/handle IDs, and timestamps.
   - Compute a `SHA-256` hash of every evidence file and append it to your local evidence log before contacting the platform.
2. **Platform Copyright / Impersonation / Privacy Report:**
   - File a copyright infringement / DMCA notice or impersonation/privacy complaint directly with the hosting platform (e.g., GitHub, social platforms, storefronts, or cloud providers).
   - Include: exact infringing URLs, original work URLs/hashes/creation dates, statement of good-faith belief and accuracy, and your contact details.
3. **Data Broker & Search Index Removal:**
   - For personal identity profiles scraped or sold by people-search or data-broker sites, submit formal opt-out/removal requests and demand suppression of future re-ingestion.
4. **Follow-Up & Escalation Ledger:**
   - Track ticket IDs, submission timestamps, platform responses, and re-check URLs after 7, 14, and 30 days.
December 15, 202# Do Not Sell or Share My Personal Information & Identity Notice

**Effective Date:** December 15, 2026  
**Data Subject / Rights Holder:** Robert Edward Evans  
**Associated Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`

## 1. Explicit Opt-Out of Sale, Sharing & Targeted Profiling
- **No Sale of Identity Data:** Personal identifiers, contact details, account handles, IP/device telemetry, behavioral profiles, and creative asset records associated with **Robert Edward Evans** are **not** for sale, rent, brokered syndication, or cross-context behavioral advertising.
- **No Third-Party Tracking or Ad Pixels:** Static pages and governed repositories under this notice prohibit third-party advertising trackers, cross-site profiling beacons, and unauthorized data-broker enrichment.
- **Global Privacy Control (GPC) & Opt-Out Signals:** Automated opt-out preference signals (`Sec-GPC: 1` / Global Privacy Control) are honored as valid opt-out requests where technically supported.

## 2. Scope of Protected Identity & Creative Information
- **Identity & Account Attribution:** Legal name, aliases, developer/creator handles (`re1Lucky365`, `adpsnake7-beep`, `adpbetty`), profile metadata, and digital signatures.
- **Original Works & Studio Assets:** Source code, schemas, documentation, audio recordings, visual designs, and studio releases.
- **Security & Governance Artifacts:** Audit logs, checksum manifests (`SHA-256`), security policies, and repository provenance records.

## 3. Exercising Privacy & Enforcement Rights
To submit a **Do Not Sell / Share**, **Access**, **Correction**, or **Deletion** request, or to report unauthorized collection, scraping, or impersonation:
1. Record the date, target URL/handle/broker name, specific data elements involved, and SHA-256 hash of any supporting screenshot or export.
2. Submit a formal notice referencing **Identity & Rights Holder: Robert Edward Evans** and the relevant handle (`re1Lucky365`, `adpsnake7-beep`, or `adpbetty`).
3. Retain a timestamped copy and hash digest of every submission and response in your local governance ledger.
bundle.sh# Copyright Ownership, Licensing & Enforcement Policy

**Copyright Holder:** Robert Edward Evans (`re1Lucky365`)  
**Scope:** Original software, configurations, schemas, written documentation, creative media, and studio works authored or maintained by Robert Edward Evans.

## 1. Copyright & Moral Attribution
- Unless a specific file or release explicitly states an open license (such as **MIT** or **Apache-2.0**), **All Rights Reserved**.
- Even where permissive licensing applies to code or documentation, **unauthorized commercial resale, false authorship attribution, removal of copyright/SPDX headers, or deceptive impersonation** is strictly prohibited.
- AI-assisted or studio creative works published under `re1Lucky365`, `adpbetty`, or related studio workflows retain provenance records and licensing terms governing permitted use.

## 2. Enforcement & Takedown Escalation Workflow
When unauthorized copying, re-uploading, data-broker listing, or account/handle impersonation occurs:
1. **Preserve Evidence (Immutable Snapshot):**
   - Capture full-page screenshots, HTTP headers/URLs, account/handle IDs, and timestamps.
   - Compute a `SHA-256` hash of every evidence file and append it to your local evidence log before contacting the platform.
2. **Platform Copyright / Impersonation / Privacy Report:**
   - File a copyright infringement / DMCA notice or impersonation/privacy complaint directly with the hosting platform (e.g., GitHub, social platforms, storefronts, or cloud providers).
   - Include: exact infringing URLs, original work URLs/hashes/creation dates, statement of good-faith belief and accuracy, and your contact details.
3. **Data Broker & Search Index Removal:**
   - For personal identity profiles scraped or sold by people-search or data-broker sites, submit formal opt-out/removal requests and demand suppression of future re-ingestion.
4. **Follow-Up & Escalation Ledger:**
   - Track ticket IDs, submission timestamps, platform responses, and re-check URLs after 7, 14, and 30 days.
manifest.py
---

### 6. Single-Command Bootstrap Deployment

Run this from an empty local clone of `re1Lucky365/Versatile-Ui` after saving the files above to initialize permissions, verify all checks, and push to `main`:

```bash
chmod +x scripts/validate_ui_manifest.py scripts/seal_release_bundle.sh && \
make validate && \
make test && \
make seal && \
git add . && \
git commit -S -m "feat: initialize hardened Versatile-Ui architecture, schema validation, and release sealing" && \
git push -u origin main2020-1
---

### 6. Single-Command Bootstrap Deployment

Run this from an empty local clone of `re1Lucky365/Versatile-Ui` after saving the files above to initialize permissions, verify all checks, and push to `main`:

```bash
chmod +x scripts/validate_ui_manifest.py scripts/seal_release_bundle.sh && \
make validate && \
make test && \
make seal && \
git add . && \
git commit -S -m "feat: initialize hardened Versatile-Ui architecture, schema validation, and release sealing" && \
git push -u origin main# Versatile-Ui

Zero-dependency, CSP-hardened modular UI token and component kit governed by Draft 2020-12 JSON Schema validation and SHA-256 release manifests.

## Security & Architecture Guarantees
- **Strict Content Security Policy:** Enforces `default-src 'none'` with self-hosted scripts and stylesheets only.
- **Zero External Tracking or CDNs:** Fully self-contained static assets suitable for air-gapped or high-assurance deployments.
- **Deterministic Build & Release Sealing:** `scripts/seal_release_bundle.sh` generates read-only (`chmod a-w`) staged artifacts and a verified `MANIFEST.sha256`.

## Quick Start
```bash
# Validate component manifest against Draft 2020-12 JSON Schema
make validate

# Run test suite
make test

# Build and cryptographically seal release archive
make seal
2020-1# Versatile-Ui

Zero-dependency, CSP-hardened modular UI token and component kit governed by Draft 2020-12 JSON Schema validation and SHA-256 release manifests.

## Security & Architecture Guarantees
- **Strict Content Security Policy:** Enforces `default-src 'none'` with self-hosted scripts and stylesheets only.
- **Zero External Tracking or CDNs:** Fully self-contained static assets suitable for air-gapped or high-assurance deployments.
- **Deterministic Build & Release Sealing:** `scripts/seal_release_bundle.sh` generates read-only (`chmod a-w`) staged artifacts and a verified `MANIFEST.sha256`.

## Quick Start
```bash
# Validate component manifest against Draft 2020-12 JSON Schema
make validate

# Run test suite
make test

# Build and cryptographically seal release archive
make seal
MIT License

Copyright (c) 2026 Robert Edward Evans (re1Lucky365)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
MIT License

Copyright (c) 2026 Robert Edward Evans (re1Lucky365)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
# Versatile-Ui

Zero-dependency, CSP-hardened modular UI token and component kit governed by Draft 2020-12 JSON Schema validation and SHA-256 release manifests.

## Security & Architecture Guarantees
- **Strict Content Security Policy:** Enforces `default-src 'none'` with self-hosted scripts and stylesheets only.
- **Zero External Tracking or CDNs:** Fully self-contained static assets suitable for air-gapped or high-assurance deployments.
- **Deterministic Build & Release Sealing:** `scripts/seal_release_bundle.sh` generates read-only (`chmod a-w`) staged artifacts and a verified `MANIFEST.sha256`.

## Quick Start
```bash
# Validate component manifest against Draft 2020-12 JSON Schema
make validate

# Run test suite
make test

# Build and cryptographically seal release archive
make seal
dist/
.pytest_cache/
__pycache__/
*.py[cod]
.venv/
venv/
.DS_Store
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.4
    hooks:
      - id: ruff
      - id: ruff-format
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
.PHONY: validate test lint format seal clean

validate:
	python3 scripts/validate_ui_manifest.py

test:
	pytest -v

lint:
	ruff check scripts tests
	black --check scripts tests

format:
	ruff check --fix scripts tests
	black scripts tests

seal: validate test
	bash scripts/seal_release_bundle.sh

clean:
	rm -rf dist .pytest_cache __pycache__ */__pycache__
name: Versatile-Ui CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install jsonschema pytest ruff black

      - name: Run Ruff & Black checks
        run: |
          ruff check scripts tests
          black --check scripts tests

      - name: Validate UI Manifest
        run: python scripts/validate_ui_manifest.py

      - name: Run pytest suite
        run: pytest -v

      - name: Seal and verify release bundle
        run: |
          bash scripts/seal_release_bundle.sh
          cd dist && sha256sum -c MANIFEST.sha256
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

"""Validate ui.manifest.json against Draft 2020-12 schema and verify file existence."""

from __future__ import annotations

import hashlib
import json
import sys
from pathlib import Path

from jsonschema import Draft202012Validator


def sha256_file(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def validate_repository(repo_root: Path) -> list[str]:
    errors: list[str] = []
    schema_path = repo_root / "schemas" / "ui-manifest.schema.json"
    manifest_path = repo_root / "ui.manifest.json"

    if not schema_path.is_file():
        return [f"Missing schema file: {schema_path}"]
    if not manifest_path.is_file():
        return [f"Missing manifest file: {manifest_path}"]

    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    manifest = json.loads(manifest_path.read_text(encoding="utf-8"))

    validator = Draft202012Validator(schema)
    for err in sorted(validator.iter_errors(manifest), key=lambda e: list(e.path)):
        errors.append(f"Schema error at {list(err.path)}: {err.message}")

    seen_ids: set[str] = set()
    for comp in manifest.get("components", []):
        comp_id = comp.get("id", "")
        if comp_id in seen_ids:
            errors.append(f"Duplicate component ID: {comp_id}")
        seen_ids.add(comp_id)

        rel_path = comp.get("path", "")
        target = (repo_root / rel_path).resolve()
        try:
            target.relative_to(repo_root.resolve())
        except ValueError:
            errors.append(f"Path traversal blocked for component {comp_id}: {rel_path}")
            continue

        if not target.is_file():
            errors.append(f"Missing component file for {comp_id}: {rel_path}")

    return errors


def main() -> int:
    repo_root = Path(__file__).resolve().parent.parent
    errors = validate_repository(repo_root)
    if errors:
        for error in errors:
            print(f"[ERROR] {error}", file=sys.stderr)
        return 1

    manifest = json.loads((repo_root / "ui.manifest.json").read_text(encoding="utf-8"))
    for comp in manifest["components"]:
        digest = sha256_file(repo_root / comp["path"])
        print(f"[OK] {comp['id']} -> {comp['path']} (sha256:{digest})")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
3.1# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

from __future__ import annotations

import json
from pathlib import Path

from scripts.validate_ui_manifest import validate_repository


def test_valid_repository_passes() -> None:
    repo_root = Path(__file__).resolve().parent.parent
    assert validate_repository(repo_root) == []


def test_missing_component_file_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    bad_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-missing",
                "path": "src/js/does-not-exist.js",
                "category": "runtime",
                "status": "stable",
            }
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(bad_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Missing component file" in e for e in errors)


def test_duplicate_component_id_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "src" / "styles").mkdir(parents=True)
    (tmp_path / "src" / "styles" / "tokens.css").write_text(":root {}", encoding="utf-8")
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    dup_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(dup_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Duplicate component ID" in e for e in errors)
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

"""Validate ui.manifest.json against Draft 2020-12 schema and verify file existence."""

from __future__ import annotations

import hashlib
import json
import sys
from pathlib import Path

from jsonschema import Draft202012Validator


def sha256_file(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def validate_repository(repo_root: Path) -> list[str]:
    errors: list[str] = []
    schema_path = repo_root / "schemas" / "ui-manifest.schema.json"
    manifest_path = repo_root / "ui.manifest.json"

    if not schema_path.is_file():
        return [f"Missing schema file: {schema_path}"]
    if not manifest_path.is_file():
        return [f"Missing manifest file: {manifest_path}"]

    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    manifest = json.loads(manifest_path.read_text(encoding="utf-8"))

    validator = Draft202012Validator(schema)
    for err in sorted(validator.iter_errors(manifest), key=lambda e: list(e.path)):
        errors.append(f"Schema error at {list(err.path)}: {err.message}")

    seen_ids: set[str] = set()
    for comp in manifest.get("components", []):
        comp_id = comp.get("id", "")
        if comp_id in seen_ids:
            errors.append(f"Duplicate component ID: {comp_id}")
        seen_ids.add(comp_id)

        rel_path = comp.get("path", "")
        target = (repo_root / rel_path).resolve()
        try:
            target.relative_to(repo_root.resolve())
        except ValueError:
            errors.append(f"Path traversal blocked for component {comp_id}: {rel_path}")
            continue

        if not target.is_file():
            errors.append(f"Missing component file for {comp_id}: {rel_path}")

    return errors


def main() -> int:
    repo_root = Path(__file__).resolve().parent.parent
    errors = validate_repository(repo_root)
    if errors:
        for error in errors:
            print(f"[ERROR] {error}", file=sys.stderr)
        return 1

    manifest = json.loads((repo_root / "ui.manifest.json").read_text(encoding="utf-8"))
    for comp in manifest["components"]:
        digest = sha256_file(repo_root / comp["path"])
        print(f"[OK] {comp['id']} -> {comp['path']} (sha256:{digest})")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://github.com/re1Lucky365/Versatile-Ui/schemas/ui-manifest.schema.json",
  "title": "Versatile-Ui Manifest Schema",
  "type": "object",
  "required": ["name", "version", "license", "security", "components"],
  "additionalProperties": false,
  "properties": {
    "name": {
      "type": "string",
      "const": "Versatile-Ui"
    },
    "version": {
      "type": "string",
      "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
    },
    "license": {
      "type": "string",
      "enum": ["MIT", "Apache-2.0"]
    },
    "security": {
      "type": "object",
      "required": ["csp_strict", "external_cdn_allowed", "sri_required"],
      "additionalProperties": false,
      "properties": {
        "csp_strict": { "type": "boolean", "const": true },
        "external_cdn_allowed": { "type": "boolean", "const": false },
        "sri_required": { "type": "boolean", "const": true }
      }
    },
    "components": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["id", "path", "category", "status"],
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^vui-[a-z0-9-]+$"
          },
          "path": {
            "type": "string",
            "pattern": "^src/[a-zA-Z0-9_./-]+$"
          },
          "category": {
            "type": "string",
            "enum": ["tokens", "layout", "controls", "runtime"]
          },
          "status": {
            "type": "string",
            "enum": ["stable", "beta", "deprecated"]
          }
        }
      }
    }
  }
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

"use strict";

(() => {
  const STORAGE_KEY = "vui_theme";
  const root = document.documentElement;
  const toggleBtn = document.getElementById("vui-theme-toggle");
  const statusEl = document.getElementById("vui-integrity-status");

  function applyTheme(theme) {
    const normalized = theme === "light" ? "light" : "dark";
    root.setAttribute("data-theme", normalized);
    try {
      localStorage.setItem(STORAGE_KEY, normalized);
    } catch (_) {
      // Ignore storage errors in restricted contexts
    }
  }

  function initTheme() {
    let saved = "dark";
    try {
      saved = localStorage.getItem(STORAGE_KEY) || "dark";
    } catch (_) {
      saved = "dark";
    }
    applyTheme(saved);
  }

  if (toggleBtn) {
    toggleBtn.addEventListener("click", () => {
      const next = root.getAttribute("data-theme") === "light" ? "dark" : "light";
      applyTheme(next);
    });
  }

  if (statusEl) {
    statusEl.textContent = "CSP: STRICT | ZERO-EXTERNAL-TRACKERS";
  }

  initTheme();
})();
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta
    http-equiv="Content-Security-Policy"
    content="default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none';"
  />
  <meta name="referrer" content="no-referrer" />
  <title>Versatile-Ui — Modular Zero-Dependency UI Kit</title>
  <link rel="stylesheet" href="./styles/tokens.css" />
  <link rel="stylesheet" href="./styles/components.css" />
</head>
<body>
  <main class="vui-shell">
    <header class="vui-header">
      <div>
        <h1>Versatile-Ui</h1>
        <span id="vui-integrity-status" class="vui-badge vui-badge--ok">INITIALIZING</span>
      </div>
      <button id="vui-theme-toggle" class="vui-btn vui-btn--primary" type="button">
        Toggle Theme
      </button>
    </header>

    <section class="vui-grid" aria-label="Component Showcase">
      <article class="vui-card">
        <h2>Design Tokens</h2>
        <p>CSS custom properties supporting deterministic dark and light modes with zero runtime overhead.</p>
        <span class="vui-badge">tokens.css</span>
      </article>

      <article class="vui-card">
        <h2>Hardened CSP</h2>
        <p>Strict Content-Security-Policy blocking inline scripts, remote CDNs, and unauthorized egress.</p>
        <span class="vui-badge">default-src 'none'</span>
      </article>

      <article class="vui-card">
        <h2>Schema Governance</h2>
        <p>Every component and release artifact is validated against Draft 2020-12 JSON Schema and SHA-256 manifests.</p>
        <span class="vui-badge">ui-manifest.schema.json</span>
      </article>
    </section>
  </main>

  <script src="./js/versatile-ui.js" defer></script>
</body>
</html>
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
0.11./* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
1./* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
0.1/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

:root {
  --vui-bg-primary: #0d1117;
  --vui-bg-surface: #161b22;
  --vui-bg-elevated: #21262d;
  --vui-border-default: #30363d;
  --vui-border-accent: #58a6ff;

  --vui-text-primary: #f0f6fc;
  --vui-text-secondary: #8b949e;
  --vui-text-muted: #6e7681;

  --vui-accent-primary: #2f81f7;
  --vui-accent-hover: #58a6ff;
  --vui-status-ok: #3fb950;
  --vui-status-warn: #d29922;
  --vui-status-err: #f85149;

  --vui-radius-sm: 4px;
  --vui-radius-md: 8px;
  --vui-radius-lg: 12px;

  --vui-space-xs: 0.25rem;
  --vui-space-sm: 0.5rem;
  --vui-space-md: 1rem;
  --vui-space-lg: 1.5rem;
  --vui-space-xl: 2.5rem;

  --vui-font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --vui-font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
}

[data-theme="light"] {
  --vui-bg-primary: #ffffff;
  --vui-bg-surface: #f6f8fa;
  --vui-bg-elevated: #eaeef2;
  --vui-border-default: #d0d7de;
  --vui-border-accent: #0969da;

  --vui-text-primary: #1f2328;
  --vui-text-secondary: #656d76;
  --vui-text-muted: #8c959f;

  --vui-accent-primary: #0969da;
  --vui-accent-hover: #0550ae;
}
1.Versatile-Ui/
├── .github/
│   └── workflows/
│       └── ci-versatile-ui.yml
├── docs/
│   ├── SECURITY.md
│   └── ARCHITECTURE.md
├── schemas/
│   └── ui-manifest.schema.json
├── scripts/
│   ├── validate_ui_manifest.py
│   └── seal_release_bundle.sh
├── src/
│   ├── index.html
│   ├── styles/
│   │   ├── tokens.css
│   │   └── components.css
│   └── js/
│       └── versatile-ui.js
├── tests/
│   └── test_validate_ui_manifest.py
├── .gitignore
├── .pre-commit-config.yaml
├── LICENSE
├── Makefile
├── README.md
└── ui.manifest.json
Https://www.facebook.com/share/18qBNKrWXi/Restricthttps://www.facebook.com/share/18qBNKrWXi/Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
        Restrict everything full lockdown 
args.check#!/usr/bin/env python3
"""Prepend matching license and copyright headers to source files and skip licensed ones."""
services:
  verify-manifest:
    image: python:3.12-slim
    container_name: adpbetty-verify-manifest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 64
    cpus: "0.5"
    mem_limit: 256m
    memswap_limit: 256m
    working_dir: /data/inbox
    volumes:
      - ./inbox:/data/inbox:ro
    command: ["sha256sum", "--check", "--strict", "/data/inbox/MANIFEST.sha256"]

  pipeline-ingest:
    image: python:3.12-slim
    container_name: adpbetty-pipeline-ingest
    depends_on:
      verify-manifest:
        condition: service_completed_successfully
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 128
    cpus: "2.0"
    mem_limit: 1g
    memswap_limit: 1g
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=256m
    volumes:
      - ./inbox:/data/inbox:ro
      - ./pipeline:/app/pipeline:ro
      - ./out:/data/out:rw
    command:
      - python3
      - /app/pipeline/ingest_dedup.py
      - --input-dir
      - /data/inbox
      - --out-dir
      - /data/out
# 1. Stage sample input and generate inbox MANIFEST.sha256
mkdir -p inbox out
printf '{"source":"node-1","event":"sync","ts":1734139200}\n' > inbox/batch_001.jsonl
(cd inbox && sha256sum batch_001.jsonl > MANIFEST.sha256)
sudo chown 65534:65534 out && chmod 0750 out

# 2. Run manifest verification followed by offline ingestion
docker compose up --abort-on-container-exit

# 3. Verify output checksums and confirm containers exited cleanly
(cd out && sha256sum -c MANIFEST.sha256)
docker compose ps -a
printf '{"source":"node-1","event":"tampered","ts":1734139201}\n' >> inbox/batch_001.jsonl
docker compose up --abort-on-container-exit


from __future__ import annotations

import argparse
import re
import sys
from pathlib import Path

DEFAULT_EXCLUDE_DIRS: set[str] = {
    ".git",
    ".hg",
    ".svn",
    ".venv",
    "venv",
    "__pycache__",
    ".pytest_cache",
    ".mypy_cache",
    ".ruff_cache",
    "node_modules",
    "dist",
    "build",
    "vendor",
}

EXTENSION_TO_LANGUAGE: dict[str, str] = {
    ".py": "python",
    ".go": "go",
    ".sh": "shell",
    ".bash": "shell",
    ".zsh": "shell",
    ".ts": "c_style",
    ".tsx": "c_style",
    ".js": "c_style",
    ".jsx": "c_style",
    ".mjs": "c_style",
    ".cjs": "c_style",
}

ALREADY_LICENSED_RE = re.compile(
    r"(copyright\s+\(?c\)?|spdx-license-identifier|mit license|apache license|"
    r"all rights reserved|proprietary and confidential|permission is hereby granted)",
    re.IGNORECASE,
)

SHEBANG_RE = re.compile(r"^#!.*\n")
SHELLCHECK_RE = re.compile(r"^(?:#\s*shellcheck\s+.*\n)+")
GO_BUILD_TAG_RE = re.compile(r"^(?:(?://go:build\s+.*|//\s*\+build\s+.*)\n)+")


def build_header_lines(license_type: str, year: int, holder: str) -> list[str]:
    if license_type == "MIT":
        return [
            f"Copyright (c) {year} {holder}",
            "SPDX-License-Identifier: MIT",
            "Permission is hereby granted, free of charge, to any person obtaining a copy",
            'of this software and associated documentation files (the "Software"), to deal',
            "in the Software without restriction, including without limitation the rights",
            "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell",
            "copies of the Software, subject to the following conditions above and in LICENSE.",
        ]
    if license_type == "Apache-2.0":
        return [
            f"Copyright {year} {holder}",
            "SPDX-License-Identifier: Apache-2.0",
            'Licensed under the Apache License, Version 2.0 (the "License");',
            "you may not use this file except in compliance with the License.",
            "You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0",
        ]
    return [
        f"Copyright (c) {year} {holder}. All Rights Reserved.",
        "SPDX-License-Identifier: LicenseRef-Proprietary-Commercial",
        "PROPRIETARY AND CONFIDENTIAL. Unauthorized copying or distribution is prohibited.",
    ]


def format_header_for_language(language: str, header_lines: list[str]) -> str:
    if language in ("python", "shell"):
        commented = "\n".join(f"# {line}" if line else "#" for line in header_lines)
        return f"{commented}\n\n"
    if language == "go":
        commented = "\n".join(f"// {line}" if line else "//" for line in header_lines)
        return f"{commented}\n\n"
    if language == "c_style":
        body = "\n".join(f" * {line}" if line else " *" for line in header_lines)
        return f"/**\n{body}\n */\n\n"
    raise ValueError(f"Unsupported language family: {language}")


def is_already_licensed(content: str, scan_prefix_chars: int = 2000) -> bool:
    return bool(ALREADY_LICENSED_RE.search(content[:scan_prefix_chars]))


def find_insertion_offset(content: str, language: str) -> int:
    """Compute character offset after shebangs or Go build tags so directives remain valid."""
    pos = 0
    if content.startswith("\ufeff"):
        pos = 1

    rest = content[pos:]
    if language in ("python", "shell"):
        m_shebang = SHEBANG_RE.match(rest)
        if m_shebang:
            pos += m_shebang.end()
            rest = content[pos:]
        if language == "shell":
            m_sc = SHELLCHECK_RE.match(rest)
            if m_sc:
                pos += m_sc.end()
    elif language == "go":
        m_build = GO_BUILD_TAG_RE.match(rest)
        if m_build:
            pos += m_build.end()

    return pos


def prepend_header_to_text(content: str, language: str, header_block: str) -> str:
    idx = find_insertion_offset(content, language)
    prefix = content[:idx]
    suffix = content[idx:].lstrip("\r\n")
    if prefix and not prefix.endswith("\n"):
        prefix += "\n"
    if suffix:
        return f"{prefix}{header_block}{suffix}\n"
    return f"{prefix}{header_block.rstrip()}\n"


def iter_target_files(root: Path, exclude_dirs: set[str]) -> list[tuple[Path, str]]:
    targets: list[tuple[Path, str]] = []
    if root.is_file():
        lang = EXTENSION_TO_LANGUAGE.get(root.suffix.lower())
        return [(root, lang)] if lang else []

    for dirpath, dirnames, filenames in os_walk_sorted(root, exclude_dirs):
        _ = dirpath
        dirnames[:] = [d for d in dirnames if d not in exclude_dirs and not (Path(dirpath) / d).is_symlink()]
        for fname in sorted(filenames):
            fpath = Path(dirpath) / fname
            if fpath.is_symlink() or not fpath.is_file():
                continue
            lang = EXTENSION_TO_LANGUAGE.get(fpath.suffix.lower())
            if lang:
                targets.append((fpath, lang))
    return targets


def os_walk_sorted(root: Path, exclude_dirs: set[str]):
    import os

    for current_root, dirs, files in os.walk(root, followlinks=False):
        dirs[:] = sorted(d for d in dirs if d not in exclude_dirs)
        yield current_root, dirs, files


def process_directory(
    root: Path,
    license_type: str,
    year: int,
    holder: str,
    exclude_dirs: set[str],
    dry_run: bool = False,
    check_only: bool = False,
) -> tuple[int, int]:
    header_lines = build_header_lines(license_type=license_type, year=year, holder=holder)
    updated_count = 0
    skipped_count = 0

    for fpath, language in iter_target_files(root, exclude_dirs):
        raw_content = fpath.read_text(encoding="utf-8")
        if is_already_licensed(raw_content):
            skipped_count += 1
            print(f"[SKIP] Already licensed: {fpath}")
            continue

        header_block = format_header_for_language(language, header_lines)
        new_content = prepend_header_to_text(raw_content, language, header_block)
        updated_count += 1

        if dry_run or check_only:
            mode_label = "CHECK" if check_only else "DRY-RUN"
            print(f"[{mode_label}] Missing header: {fpath}")
apiVersion: governance.adpbetty.io/v1
kind: DecaloguePlatformPolicy
metadata:
  name: adpbetty-master-protection-global-pipeline
  namespace: adpbetty-diode-core
  enforcement: FAIL_CLOSED
  egress_mode: NO_WAY_OUT
  ingress_mode: ONE_WAY_IN

identity_and_conduct_rules:
  no_corruption_or_bribery: true
  no_lying_or_fabricated_telemetry: true
  no_extortion_or_coercive_holds: true
  no_unauthorized_copying_or_ip_theft: true
  no_cheating_or_policy_bypass: true
  no_gossip_or_unverified_rumor_propagation: true

global_pipeline_sources:
  allowlisted_sources:
    - "node-1"
    - "node-2"
    - "canonical-diode"
    - "global-news-feed"
    - "regional-collector"
  require_signed_feed_manifest: true
  require_source_and_collector_attestation: true

commandments:
  - id: I
    directive: "No other gods"
    rule: "Single Root of Trust & Canonical Control Plane"
    invariants:
      - single_manifest_authority: "/data/inbox/MANIFEST.sha256"
      - reject_external_control_planes: true
      - require_canonical_trust_anchor: true

  - id: II
    directive: "No carved images or idols"
    rule: "No Unpinned Images, Symlinks, or Shadow Clones"
    invariants:
      - deny_symlinks_before_resolve: true
      - require_digest_pinned_images: true
      - deny_shadow_pipelines: true

  - id: III
    directive: "Do not misuse God's name"
    rule: "Strict Provenance, Namespace, and Identity Attestation"
    invariants:
      - enforce_allowlisted_sources:
          - "node-1"
          - "node-2"
          - "canonical-diode"
          - "global-news-feed"
          - "regional-collector"
      - deny_spoofed_identity_headers: true
      - bind_runtime_uid_gid: "65534:65534"

  - id: IV
    directive: "Keep the Sabbath holy"
    rule: "Deterministic Quiescence, Reconciliation, and Audit Windows"
    invariants:
      - quiesce_lockfile: "/data/inbox/.SABBATH_QUIESCE"
      - halt_ingest_during_quiescence: true
      - require_periodic_baseline_reconciliation: true

  - id: V
    directive: "Honor your father and mother"
    rule: "Unbroken Cryptographic Lineage & Parent Provenance"
    invariants:
      - require_lineage_fields: ["source", "ts", "batch_id", "parent_sha256"]
      - reject_orphan_records: true

  - id: VI
    directive: "Do not murder"
    rule: "Zero Silent Deletion or Destructive Overwrites (WORM)"
    invariants:
      - append_only_storage: true
      - forbid_in_place_overwrite: true
      - forbid_record_deletion: true
      - read_only_rootfs: true

  - id: VII
    directive: "Do not commit adultery"
    rule: "Strict Diode Isolation & Zero Outbound Exfiltration"
    invariants:
      - network_mode: "none"
      - zero_egress_sockets: true
      - isolate_staging_from_sealed_store: true

  - id: VIII
    directive: "Do not steal"
    rule: "Mandatory License, Copyright, and Ownership Compliance"
    invariants:
      - require_spdx_headers: true
      - block_unlicensed_code_or_data: true

  - id: IX
    directive: "Do not give false testimony"
    rule: "Cryptographic Truth, Strict Checksums, and Hash-Chained Audit Logs"
    invariants:
      - sha256_strict_check: true
      - deterministic_deduplication: true
      - tamper_evident_ledger: "/data/out/LEDGER.jsonl"
      - ledger_checksum_manifest: "/data/out/LEDGER.sha256"

  - id: X
    directive: "Do not covet"
    rule: "Least Privilege & Hard Resource Boundaries"
    invariants:
      - cap_drop: ["ALL"]
      - no_new_privileges: true
      - enforce_cpu_mem_pid_ulimits: true
      - forbid_cross_ARCHITECTURE.mdui-manifest.schema.jsonseal_release_bundle.shvalidate_ui_manifest.pyindex.htmlcomponents.csstokens.cssversatile-ui.jsREADME.mdtest_validate_ui_manifest.pyHttps://github.com/re1Lucky365/Versatile-Uiui.manifest.json2026Https://github.com/re1Lucky365/Versatile-Ui1Https://github.com/re1Lucky365/Versatile-Ui02026Https://github.com/re1Lucky365/Versatile-Uici-versatile-ui.ymlSECURITY.mdui-manifest.schema.jsonARCHITECTURE.mdvalidate_ui_manifest.pyseal_release_bundle.shtokens.cssindex.htmlcomponents.cssversatile-ui.jsREADME.mdtest_validate_ui_manifest.pyHttps://github.com/re1Lucky365/Versatile-Uiui.manifest.json2026Https://github.com/re1Lucky365/Versatile-Ui1Https://github.com/re1Lucky365/Versatile-Ui0Https://github.com/re1Lucky365/Versatile-Ui# 1. Extract SSH public key SHA-256 fingerprints (never paste private keys!)
for pub in ~/.ssh/*.pub; do
  [ -f "$pub" ] && ssh-keygen -lf "$pub"
done

# 2. Extract your Git author configuration and recent commit SHAs from a local repo
git config --list --show-origin | grep -E "user\.(name|email|signingkey)"
git log -n 5 --format="%H | %an <%ae> | %ad | %s" --date=iso
# 1. Extract SSH public key SHA-256 fingerprints (never paste private keys!)
for pub in ~/.ssh/*.pub; do
  [ -f "$pub" ] && ssh-keygen -lf "$pub"
done

# 2. Extract your Git author configuration and recent commit SHAs from a local repo
git config --list --show-origin | grep -E "user\.(name|email|signingkey)"
git log -n 5 --format="%H | %an <%ae> | %ad | %s" --date=iso
0# 1. Extract SSH public key SHA-256 fingerprints (never paste private keys!)
for pub in ~/.ssh/*.pub; do
  [ -f "$pub" ] && ssh-keygen -lf "$pub"
done

# 2. Extract your Git author configuration and recent commit SHAs from a local repo
git config --list --show-origin | grep -E "user\.(name|email|signingkey)"
git log -n 5 --format="%H | %an <%ae> | %ad | %s" --date=iso
1Hello GitHub Support Team,

I am requesting account recovery and a 2FA reset for my GitHub account `adpbetty` (`adpBetty`), as I no longer have access to the original 2FA phone or device.

### 1. Account & Identity Details
- GitHub Username: adpbetty
- Account Holder Name: Robert Edward Evans
- Linked / Verified Email(s): [INSERT EMAIL LINKED TO adpbetty]
- Associated Accounts Owned by Same Holder: `re1Lucky365`, `adpsnake7-beep`
- Primary Location / Region Used: Washington / Evansville, Indiana, USA

### 2. Ownership Proof & Repository Artifacts
- Owned Repositories / Manifests:
  * [INSERT REPOSITORY NAMES UNDER adpbetty, e.g., adpBetty data pipeline / schema governance repositories]
- Local Git Commit & Key Proof:
  * Recent Commit SHA(s): [PASTE FULL 40-CHARACTER COMMIT SHA]
  * Local SSH Public Key Fingerprint: [PASTE SHA256 FINGERPRINT IF AVAILABLE]
  * Git Author String: Robert Edward Evans <[INSERT COMMIT EMAIL]>

### 3. Requested Action
Please verify my ownership via the linked email and repository/key proof above and assist with resetting 2FA on `adpbetty`.

Thank you,
Robert Edward Evans
1Hello GitHub Support Team,

I am requesting account recovery and a 2FA reset for my GitHub account `adpbetty` (`adpBetty`), as I no longer have access to the original 2FA phone or device.

### 1. Account & Identity Details
- GitHub Username: adpbetty
- Account Holder Name: Robert Edward Evans
- Linked / Verified Email(s): [INSERT EMAIL LINKED TO adpbetty]
- Associated Accounts Owned by Same Holder: `re1Lucky365`, `adpsnake7-beep`
- Primary Location / Region Used: Washington / Evansville, Indiana, USA

### 2. Ownership Proof & Repository Artifacts
- Owned Repositories / Manifests:
  * [INSERT REPOSITORY NAMES UNDER adpbetty, e.g., adpBetty data pipeline / schema governance repositories]
- Local Git Commit & Key Proof:
  * Recent Commit SHA(s): [PASTE FULL 40-CHARACTER COMMIT SHA]
  * Local SSH Public Key Fingerprint: [PASTE SHA256 FINGERPRINT IF AVAILABLE]
  * Git Author String: Robert Edward Evans <[INSERT COMMIT EMAIL]>

### 3. Requested Action
Please verify my ownership via the linked email and repository/key proof above and assist with resetting 2FA on `adpbetty`.

Thank you,
Robert Edward Evans
0# 1. Extract SSH public key SHA-256 fingerprints (never paste private keys!)
for pub in ~/.ssh/*.pub; do
  [ -f "$pub" ] && ssh-keygen -lf "$pub"
done

# 2. Extract your Git author configuration and recent commit SHAs from a local repo
git config --list --show-origin | grep -E "user\.(name|email|signingkey)"
git log -n 5 --format="%H | %an <%ae> | %ad | %s" --date=iso
0# 1. Extract SSH public key SHA-256 fingerprints (never paste private keys!)
for pub in ~/.ssh/*.pub; do
  [ -f "$pub" ] && ssh-keygen -lf "$pub"
done

# 2. Extract your Git author configuration and recent commit SHAs from a local repo
git config --list --show-origin | grep -E "user\.(name|email|signingkey)"
git log -n 5 --format="%H | %an <%ae> | %ad | %s" --date=iso
1# 1. Extract SSH public key SHA-256 fingerprints (never paste private keys!)
for pub in ~/.ssh/*.pub; do
  [ -f "$pub" ] && ssh-keygen -lf "$pub"
done

# 2. Extract your Git author configuration and recent commit SHAs from a local repo
git config --list --show-origin | grep -E "user\.(name|email|signingkey)"
git log -n 5 --format="%H | %an <%ae> | %ad | %s" --date=iso
Hello GitHub Support Team,

I am requesting account recovery and a 2FA reset for my GitHub account `adpbetty` (`adpBetty`), as I no longer have access to the original 2FA phone or device.

### 1. Account & Identity Details
- GitHub Username: adpbetty
- Account Holder Name: Robert Edward Evans
- Linked / Verified Email(s): [INSERT EMAIL LINKED TO adpbetty]
- Associated Accounts Owned by Same Holder: `re1Lucky365`, `adpsnake7-beep`
- Primary Location / Region Used: Washington / Evansville, Indiana, USA

### 2. Ownership Proof & Repository Artifacts
- Owned Repositories / Manifests:
  * [INSERT REPOSITORY NAMES UNDER adpbetty, e.g., adpBetty data pipeline / schema governance repositories]
- Local Git Commit & Key Proof:
  * Recent Commit SHA(s): [PASTE FULL 40-CHARACTER COMMIT SHA]
  * Local SSH Public Key Fingerprint: [PASTE SHA256 FINGERPRINT IF AVAILABLE]
  * Git Author String: Robert Edward Evans <[INSERT COMMIT EMAIL]>

### 3. Requested Action
Please verify my ownership via the linked email and repository/key proof above and assist with resetting 2FA on `adpbetty`.

Thank you,
Robert Edward Evans
# 1. Extract SSH public key SHA-256 fingerprints (never paste private keys!)
for pub in ~/.ssh/*.pub; do
  [ -f "$pub" ] && ssh-keygen -lf "$pub"
done

# 2. Extract your Git author configuration and recent commit SHAs from a local repo
git config --list --show-origin | grep -E "user\.(name|email|signingkey)"
git log -n 5 --format="%H | %an <%ae> | %ad | %s" --date=iso
Hello GitHub Support Team,

I am requesting account recovery and a 2FA reset for my secondary GitHub account `adpsnake7-beep`. I lost access to my previous mobile device and recovery phone number.

### 1. Account & Identity Details
- GitHub Username: adpsnake7-beep
- Account Holder Name: Robert Edward Evans
- Linked / Verified Email(s): [INSERT EMAIL LINKED TO adpsnake7-beep, e.g., evansrobert517@gmail.com / evansrobert1496@gmail.com]
- Associated Primary Account: `re1Lucky365` (also owned by Robert Edward Evans)
- Primary Location / Region Used: Washington / Evansville, Indiana, USA

### 2. Ownership Proof & Repository Artifacts
- Owned / Collaborated Repositories:
  * [INSERT REPOSITORY NAMES UNDER adpsnake7-beep, e.g., governance/audit scripts or Brandy-lynn-snyder-studio]
- Local Git Commit & Key Proof:
  * Recent Commit SHA(s): [PASTE FULL 40-CHARACTER COMMIT SHA]
  * Local SSH Public Key Fingerprint: [PASTE SHA256 FINGERPRINT IF AVAILABLE]
  * Git Author String: Robert Edward Evans <[INSERT COMMIT EMAIL]>

### 3. Requested Action
Please verify my ownership using the linked email and repository/key artifacts above and initiate a 2FA reset so I can enroll a new authenticator/passkey.

Thank you,
Robert Edward Evans
# 1. Extract SSH public key SHA-256 fingerprints (never paste private keys!)
for pub in ~/.ssh/*.pub; do
  [ -f "$pub" ] && ssh-keygen -lf "$pub"
done

# 2. Extract your Git author configuration and recent commit SHAs from a local repo
git config --list --show-origin | grep -E "user\.(name|email|signingkey)"
git log -n 5 --format="%H | %an <%ae> | %ad | %s" --date=iso
Hello GitHub Support Team,

I am requesting assistance recovering access to my GitHub account `re1Lucky365`. I no longer have access to the original mobile device or phone number configured for Two-Factor Authentication (2FA), and I need to verify ownership to regain access and update my security credentials.

### 1. Account & Identity Details
- GitHub Username: re1Lucky365
- Account Holder Name: Robert Edward Evans
- Primary / Verified Email(s) on Account: evansrobert517@gmail.com [ADD ANY SECONDARY/NO-REPLY EMAILS IF APPLICABLE]
- Approximate Account Creation Date: [INSERT MONTH/YEAR]
- Primary Location / IP Region Used: Washington / Evansville, Indiana, USA

### 2. Ownership Proof & Repository Artifacts
I am the sole author and maintainer of the following repositories under `re1Lucky365`:
- Public Repositories:
  * `re1Lucky365/Versatile-Ui`
  * `re1Lucky365/ldaputils` (forked from `stonezdj/ldaputils`)
  * `re1Lucky365/sovereign-global-law-hub`
  * `re1Lucky365/yt-sponsor-monitor-hub`
  * `re1Lucky365/ghidra-mcp-pipeline`
  * `re1Lucky365/global-recovery-roadmap`
  * `re1Lucky365/gag-order-defense`
- Private Repository Names (if any): [INSERT EXACT PRIVATE REPO NAMES OR "None"]
- Recent Commit SHAs & Signed Commit Details:
  * Commit SHA(s): [PASTE 1-3 FULL 40-CHARACTER COMMIT SHAS FROM LOCAL GIT LOG]
  * Git Author Name / Email in Commit History: Robert Edward Evans <[INSERT COMMIT EMAIL]>
  * GPG / SSH Signing Key Fingerprint (if applicable): [PASTE KEY FINGERPRINT]

### 3. Available Verification Factors
- Verified Email Access: [CONFIRM WHETHER YOU CAN RECEIVE CODES AT evansrobert517@gmail.com OR PROVIDE YOUR NEW SECURE CONTACT EMAIL]
- Local SSH Public Key Fingerprint (`ssh-keygen -lf ~/.ssh/id_ed25519.pub`): [PASTE SHA256 FINGERPRINT IF AVAILABLE]
- Personal Access Token (PAT) Prefix / Scope (if still stored locally): [e.g., ghp_XXXX... or "None"]

Please let me know what additional verification steps are required to complete the 2FA reset and restore access to `re1Lucky365`.

Thank you,
Robert Edward Evans
Versatile-Ui/
├── .github/
│   └── workflows/
│       └── ci-versatile-ui.yml
├── docs/
│   ├── SECURITY.md
│   └── ARCHITECTURE.md
├── schemas/
│   └── ui-manifest.schema.json
├── scripts/
│   ├── validate_ui_manifest.py
│   └── seal_release_bundle.sh
├── src/
│   ├── index.html
│   ├── styles/
│   │   ├── tokens.css
│   │   └── components.css
│   └── js/
│       └── versatile-ui.js
├── tests/
│   └── test_validate_ui_manifest.py
├── .gitignore
├── .pre-commit-config.yaml
├── LICENSE
├── Makefile
├── README.md
└── ui.manifest.json
Https://github.com/re1Lucky365/Versatile-Ui
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

:root {
  --vui-bg-primary: #0d1117;
  --vui-bg-surface: #161b22;
  --vui-bg-elevated: #21262d;
  --vui-border-default: #30363d;
  --vui-border-accent: #58a6ff;

  --vui-text-primary: #f0f6fc;
  --vui-text-secondary: #8b949e;
  --vui-text-muted: #6e7681;

  --vui-accent-primary: #2f81f7;
  --vui-accent-hover: #58a6ff;
  --vui-status-ok: #3fb950;
  --vui-status-warn: #d29922;
  --vui-status-err: #f85149;

  --vui-radius-sm: 4px;
  --vui-radius-md: 8px;
  --vui-radius-lg: 12px;

  --vui-space-xs: 0.25rem;
  --vui-space-sm: 0.5rem;
  --vui-space-md: 1rem;
  --vui-space-lg: 1.5rem;
  --vui-space-xl: 2.5rem;

  --vui-font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --vui-font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
}

[data-theme="light"] {
  --vui-bg-primary: #ffffff;
  --vui-bg-surface: #f6f8fa;
  --vui-bg-elevated: #eaeef2;
  --vui-border-default: #d0d7de;
  --vui-border-accent: #0969da;

  --vui-text-primary: #1f2328;
  --vui-text-secondary: #656d76;
  --vui-text-muted: #8c959f;

  --vui-accent-primary: #0969da;
  --vui-accent-hover: #0550ae;
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

"use strict";

(() => {
  const STORAGE_KEY = "vui_theme";
  const root = document.documentElement;
  const toggleBtn = document.getElementById("vui-theme-toggle");
  const statusEl = document.getElementById("vui-integrity-status");

  function applyTheme(theme) {
    const normalized = theme === "light" ? "light" : "dark";
    root.setAttribute("data-theme", normalized);
    try {
      localStorage.setItem(STORAGE_KEY, normalized);
    } catch (_) {
      // Ignore storage errors in restricted contexts
    }
  }

  function initTheme() {
    let saved = "dark";
    try {
      saved = localStorage.getItem(STORAGE_KEY) || "dark";
    } catch (_) {
      saved = "dark";
    }
    applyTheme(saved);
  }

  if (toggleBtn) {
    toggleBtn.addEventListener("click", () => {
      const next = root.getAttribute("data-theme") === "light" ? "dark" : "light";
      applyTheme(next);
    });
  }

  if (statusEl) {
    statusEl.textContent = "CSP: STRICT | ZERO-EXTERNAL-TRACKERS";
  }

  initTheme();
})();
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta
    http-equiv="Content-Security-Policy"
    content="default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none';"
  />
  <meta name="referrer" content="no-referrer" />
  <title>Versatile-Ui — Modular Zero-Dependency UI Kit</title>
  <link rel="stylesheet" href="./styles/tokens.css" />
  <link rel="stylesheet" href="./styles/components.css" />
</head>
<body>
  <main class="vui-shell">
    <header class="vui-header">
      <div>
        <h1>Versatile-Ui</h1>
        <span id="vui-integrity-status" class="vui-badge vui-badge--ok">INITIALIZING</span>
      </div>
      <button id="vui-theme-toggle" class="vui-btn vui-btn--primary" type="button">
        Toggle Theme
      </button>
    </header>

    <section class="vui-grid" aria-label="Component Showcase">
      <article class="vui-card">
        <h2>Design Tokens</h2>
        <p>CSS custom properties supporting deterministic dark and light modes with zero runtime overhead.</p>
        <span class="vui-badge">tokens.css</span>
      </article>

      <article class="vui-card">
        <h2>Hardened CSP</h2>
        <p>Strict Content-Security-Policy blocking inline scripts, remote CDNs, and unauthorized egress.</p>
        <span class="vui-badge">default-src 'none'</span>
      </article>

      <article class="vui-card">
        <h2>Schema Governance</h2>
        <p>Every component and release artifact is validated against Draft 2020-12 JSON Schema and SHA-256 manifests.</p>
        <span class="vui-badge">ui-manifest.schema.json</span>
      </article>
    </section>
  </main>

  <script src="./js/versatile-ui.js" defer></script>
</body>
</html>
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://github.com/re1Lucky365/Versatile-Ui/schemas/ui-manifest.schema.json",
  "title": "Versatile-Ui Manifest Schema",
  "type": "object",
  "required": ["name", "version", "license", "security", "components"],
  "additionalProperties": false,
  "properties": {
    "name": {
      "type": "string",
      "const": "Versatile-Ui"
    },
    "version": {
      "type": "string",
      "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
    },
    "license": {
      "type": "string",
      "enum": ["MIT", "Apache-2.0"]
    },
    "security": {
      "type": "object",
      "required": ["csp_strict", "external_cdn_allowed", "sri_required"],
      "additionalProperties": false,
      "properties": {
        "csp_strict": { "type": "boolean", "const": true },
        "external_cdn_allowed": { "type": "boolean", "const": false },
        "sri_required": { "type": "boolean", "const": true }
      }
    },
    "components": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["id", "path", "category", "status"],
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^vui-[a-z0-9-]+$"
          },
          "path": {
            "type": "string",
            "pattern": "^src/[a-zA-Z0-9_./-]+$"
          },
          "category": {
            "type": "string",
            "enum": ["tokens", "layout", "controls", "runtime"]
          },
          "status": {
            "type": "string",
            "enum": ["stable", "beta", "deprecated"]
          }
        }
      }
    }
  }
}
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

"""Validate ui.manifest.json against Draft 2020-12 schema and verify file existence."""

from __future__ import annotations

import hashlib
import json
import sys
from pathlib import Path

from jsonschema import Draft202012Validator


def sha256_file(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def validate_repository(repo_root: Path) -> list[str]:
    errors: list[str] = []
    schema_path = repo_root / "schemas" / "ui-manifest.schema.json"
    manifest_path = repo_root / "ui.manifest.json"

    if not schema_path.is_file():
        return [f"Missing schema file: {schema_path}"]
    if not manifest_path.is_file():
        return [f"Missing manifest file: {manifest_path}"]

    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    manifest = json.loads(manifest_path.read_text(encoding="utf-8"))

    validator = Draft202012Validator(schema)
    for err in sorted(validator.iter_errors(manifest), key=lambda e: list(e.path)):
        errors.append(f"Schema error at {list(err.path)}: {err.message}")

    seen_ids: set[str] = set()
    for comp in manifest.get("components", []):
        comp_id = comp.get("id", "")
        if comp_id in seen_ids:
            errors.append(f"Duplicate component ID: {comp_id}")
        seen_ids.add(comp_id)

        rel_path = comp.get("path", "")
        target = (repo_root / rel_path).resolve()
        try:
            target.relative_to(repo_root.resolve())
        except ValueError:
            errors.append(f"Path traversal blocked for component {comp_id}: {rel_path}")
            continue

        if not target.is_file():
            errors.append(f"Missing component file for {comp_id}: {rel_path}")

    return errors


def main() -> int:
    repo_root = Path(__file__).resolve().parent.parent
    errors = validate_repository(repo_root)
    if errors:
        for error in errors:
            print(f"[ERROR] {error}", file=sys.stderr)
        return 1

    manifest = json.loads((repo_root / "ui.manifest.json").read_text(encoding="utf-8"))
    for comp in manifest["components"]:
        digest = sha256_file(repo_root / comp["path"])
        print(f"[OK] {comp['id']} -> {comp['path']} (sha256:{digest})")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

from __future__ import annotations

import json
from pathlib import Path

from scripts.validate_ui_manifest import validate_repository


def test_valid_repository_passes() -> None:
    repo_root = Path(__file__).resolve().parent.parent
    assert validate_repository(repo_root) == []


def test_missing_component_file_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    bad_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-missing",
                "path": "src/js/does-not-exist.js",
                "category": "runtime",
                "status": "stable",
            }
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(bad_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Missing component file" in e for e in errors)


def test_duplicate_component_id_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "src" / "styles").mkdir(parents=True)
    (tmp_path / "src" / "styles" / "tokens.css").write_text(":root {}", encoding="utf-8")
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    dup_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(dup_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Duplicate component ID" in e for e in errors)
name: Versatile-Ui CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install jsonschema pytest ruff black

      - name: Run Ruff & Black checks
        run: |
          ruff check scripts tests
          black --check scripts tests

      - name: Validate UI Manifest
        run: python scripts/validate_ui_manifest.py

      - name: Run pytest suite
        run: pytest -v

      - name: Seal and verify release bundle
        run: |
          bash scripts/seal_release_bundle.sh
          cd dist && sha256sum -c MANIFEST.sha256
.PHONY: validate test lint format seal clean

validate:
	python3 scripts/validate_ui_manifest.py

test:
	pytest -v

lint:
	ruff check scripts tests
	black --check scripts tests

format:
	ruff check --fix scripts tests
	black scripts tests

seal: validate test
	bash scripts/seal_release_bundle.sh

clean:
	rm -rf dist .pytest_cache __pycache__ */__pycache__
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.4
    hhttps://github.com/contenido-vario/node-js/commit/a0dd307237c9fb7eec6ac7629f20382df43e65be#!/usr/bin/env python3
"""Local privacy opt-out, copyright enforcement, and evidence-hashing ledger."""

from __future__ import annotations

import hashlib
import json
import sqlite3
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

from jsonschema import Draft202012Validator

ENFORCEMENT_SCHEMA: dict[str, Any] = {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "required": [
        "case_id",
        "recorded_at_utc",
        "action_type",
        "target",
        "subject_identity",
        "status",
        "evidence_sha256",
    ],
    "additionalProperties": False,
    "properties": {
        "case_id": {"type": "string", "minLength": 4},
        "recorded_at_utc": {"type": "string", "minLength": 20},
        "action_type": {
            "type": "string",
            "enum": [
                "do-not-sell-opt-out",
                "data-deletion",
                "copyright-takedown",
                "impersonation-report",
                "privacy-rights-request",
            ],
        },
        "target": {"type": "string", "minLength": 1},
        "subject_identity": {"type": "string", "minLength": 1},
        "target_url": {"type": "string"},
        "ticket_ref": {"type": "string"},
        "notes": {"type": "string"},
        "status": {
            "type": "string",
            "enum": ["submitted", "acknowledged", "resolved", "escalated", "closed"],
        },
        "evidence_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$",
        },
    },
}


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


class EnforcementLedger:
    def __init__(self, db_path: Path, jsonl_path: Path) -> None:
        self.db_path = db_path
        self.jsonl_path = jsonl_path
        self.validator = Draft202012Validator(ENFORCEMENT_SCHEMA)
        self._init_db()

    def _init_db(self) -> None:
        self.db_path.parent.mkdir(parents=True, exist_ok=True)
        with sqlite3.connect(self.db_path) as conn:
            conn.execute(
                """
                CREATE TABLE IF NOT EXISTS enforcement_cases (
                    case_id TEXT PRIMARY KEY,
                    recorded_at_utc TEXT NOT NULL,
                    action_type TEXT NOT NULL,
                    target TEXT NOT NULL,
                    subject_identity TEXT NOT NULL,
                    target_url TEXT,
                    ticket_ref TEXT,
                    notes TEXT,
                    status TEXT NOT NULL,
                    evidence_sha256 TEXT NOT NULL
                )
                """
            )
            conn.commit()

    def record_case(
        self,
        case_id: str,
        action_type: str,
        target: str,
        subject_identity: str = "Robert Edward Evans (re1Lucky365)",
        target_url: str = "",
        ticket_ref: str = "",
        notes: str = "",
        status: str = "submitted",
        evidence_path: Path | None = None,
    ) -> dict[str, Any]:
        if evidence_path and evidence_path.is_file():
            ev_hash = sha256_file(evidence_path)
        else:
            ev_hash = sha256_bytes(
                f"{case_id}|{action_type}|{target}|{target_url}|{notes}".encode("utf-8")
            )

        record: dict[str, Any] = {
            "case_id": case_id,
            "recorded_at_utc": datetime.now(timezone.utc).isoformat(),
            "action_type": action_type,
            "target": target,
            "subject_identity": subject_identity,
            "target_url": target_url,
            "ticket_ref": ticket_ref,
            "notes": notes,
            "status": status,
            "evidence_sha256": ev_hash,
        }

        errors = [e.message for e in self.validator.iter_errors(record)]
        if errors:
            raise ValueError(f"Record validation failed: {'; '.join(errors)}")

        with sqlite3.connect(self.db_path) as conn:
            conn.execute(
                """
                INSERT OR REPLACE INTO enforcement_cases (
                    case_id, recorded_at_utc, action_type, target,
                    subject_identity, target_url, ticket_ref, notes,
                    status, evidence_sha256
                ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
                """,
                (
                    record["case_id"],
                    record["recorded_at_utc"],
                    record["action_type"],
                    record["target"],
                    record["subject_identity"],
                    record["target_url"],
                    record["ticket_ref"],
                    record["notes"],
                    record["status"],
                    record["evidence_sha256"],
                ),
            )
            conn.commit()

        self.jsonl_path.parent.mkdir(parents=True, exist_ok=True)
        with self.jsonl_path.open("a", encoding="utf-8") as f:
            f.write(json.dumps(record, sort_keys=True) + "\n")

        return record


if __name__ == "__main__":
    ledger = EnforcementLedger(
        db_path=Path("governance/enforcement_ledger.sqlite"),
        jsonl_path=Path("governance/enforcement_ledger.jsonl"),
    )
    entry = ledger.record_case(
        case_id="ENF-2026-0001",
        action_type="do-not-sell-opt-out",
        target="Data Broker / Privacy Notice Baseline",
        notes="Initialized local privacy opt-out and copyright enforcement log.",
    )
    print(json.dumps(entry, indent=2))
https://json-schema.org/draft/2020-12/schemapath.isSubject: Notice of Copyright Infringement & Unauthorized Use — Robert Edward Evans (re1Lucky365)

To Copyright / Trust & Safety Team:

I am the copyright owner (or authorized representative of copyright holder Robert Edward Evans / re1Lucky365) of the original works identified below.

1. Original Work(s):
   - Title / Description: [INSERT WORK TITLE OR REPOSITORY/ASSET DESCRIPTION]
   - Authoritative Source URL / SHA-256 Hash: [INSERT URL OR HASH]

2. Unauthorized / Infringing Material:
   - Infringing URL(s): [INSERT INFRINGING URLS]
   - Description of Infringement: [DESCRIBE UNAUTHORIZED COPYING, REPOSTING, OR COMMERCIAL DISTRIBUTION]

I have a good-faith belief that the use of the material in the manner complained of is not authorized by the copyright owner, its agent, or the law. The information in this notification is accurate, and I am the copyright owner or authorized to act on the copyright owner's behalf.

Please remove or disable access to the infringing material and confirm action taken.

Name: Robert Edward Evans
Handle: re1Lucky365
Date: 2026-12-15
Subject: Formal Do Not Sell/Share, Data Deletion, and Identity Suppression Request — Robert Edward Evans

To Privacy / Data Protection Officer:

I am submitting a formal privacy request concerning personal information linked to Robert Edward Evans and associated handles/identifiers (including re1Lucky365, adpsnake7-beep, and adpbetty).

Please execute the following actions immediately:
1. Opt out my personal information from any "sale" or "sharing" (including cross-context behavioral advertising, data brokering, or third-party data enrichment).
2. Delete or suppress personal identifiers, contact/location associations, and scraped profile records associated with my identity to the fullest extent permitted by applicable law.
3. Cease further scraping, indexing for sale, or disclosing my personal information to third parties.

Details to locate records:
- Name: Robert Edward Evans
- Handles / Identifiers: re1Lucky365, adpsnake7-beep, adpbetty
- Relevant URLs / Profile Links (if applicable): [INSERT URLS]

Please confirm completion in writing and provide a reference/ticket ID for my compliance records.

Sincerely,
Robert Edward Evans
Date: 2026-12-15
# Copyright Ownership, Licensing & Enforcement Policy

**Copyright Holder:** Robert Edward Evans (`re1Lucky365`)  
**Scope:** Original software, configurations, schemas, written documentation, creative media, and studio works authored or maintained by Robert Edward Evans.

## 1. Copyright & Moral Attribution
- Unless a specific file or release explicitly states an open license (such as **MIT** or **Apache-2.0**), **All Rights Reserved**.
- Even where permissive licensing applies to code or documentation, **unauthorized commercial resale, false authorship attribution, removal of copyright/SPDX headers, or deceptive impersonation** is strictly prohibited.
- AI-assisted or studio creative works published under `re1Lucky365`, `adpbetty`, or related studio workflows retain provenance records and licensing terms governing permitted use.

## 2. Enforcement & Takedown Escalation Workflow
When unauthorized copying, re-uploading, data-broker listing, or account/handle impersonation occurs:
1. **Preserve Evidence (Immutable Snapshot):**
   - Capture full-page screenshots, HTTP headers/URLs, account/handle IDs, and timestamps.
   - Compute a `SHA-256` hash of every evidence file and append it to your local evidence log before contacting the platform.
2. **Platform Copyright / Impersonation / Privacy Report:**
   - File a copyright infringement / DMCA notice or impersonation/privacy complaint directly with the hosting platform (e.g., GitHub, social platforms, storefronts, or cloud providers).
   - Include: exact infringing URLs, original work URLs/hashes/creation dates, statement of good-faith belief and accuracy, and your contact details.
3. **Data Broker & Search Index Removal:**
   - For personal identity profiles scraped or sold by people-search or data-broker sites, submit formal opt-out/removal requests and demand suppression of future re-ingestion.
4. **Follow-Up & Escalation Ledger:**
   - Track ticket IDs, submission timestamps, platform responses, and re-check URLs after 7, 14, and 30 days.
December 15, 202# Do Not Sell or Share My Personal Information & Identity Notice

**Effective Date:** December 15, 2026  
**Data Subject / Rights Holder:** Robert Edward Evans  
**Associated Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`

## 1. Explicit Opt-Out of Sale, Sharing & Targeted Profiling
- **No Sale of Identity Data:** Personal identifiers, contact details, account handles, IP/device telemetry, behavioral profiles, and creative asset records associated with **Robert Edward Evans** are **not** for sale, rent, brokered syndication, or cross-context behavioral advertising.
- **No Third-Party Tracking or Ad Pixels:** Static pages and governed repositories under this notice prohibit third-party advertising trackers, cross-site profiling beacons, and unauthorized data-broker enrichment.
- **Global Privacy Control (GPC) & Opt-Out Signals:** Automated opt-out preference signals (`Sec-GPC: 1` / Global Privacy Control) are honored as valid opt-out requests where technically supported.

## 2. Scope of Protected Identity & Creative Information
- **Identity & Account Attribution:** Legal name, aliases, developer/creator handles (`re1Lucky365`, `adpsnake7-beep`, `adpbetty`), profile metadata, and digital signatures.
- **Original Works & Studio Assets:** Source code, schemas, documentation, audio recordings, visual designs, and studio releases.
- **Security & Governance Artifacts:** Audit logs, checksum manifests (`SHA-256`), security policies, and repository provenance records.

## 3. Exercising Privacy & Enforcement Rights
To submit a **Do Not Sell / Share**, **Access**, **Correction**, or **Deletion** request, or to report unauthorized collection, scraping, or impersonation:
1. Record the date, target URL/handle/broker name, specific data elements involved, and SHA-256 hash of any supporting screenshot or export.
2. Submit a formal notice referencing **Identity & Rights Holder: Robert Edward Evans** and the relevant handle (`re1Lucky365`, `adpsnake7-beep`, or `adpbetty`).
3. Retain a timestamped copy and hash digest of every submission and response in your local governance ledger.
bundle.shmanifest.py
---

### 6. Single-Command Bootstrap Deployment

Run this from an empty local clone of `re1Lucky365/Versatile-Ui` after saving the files above to initialize permissions, verify all checks, and push to `main`:

```bash
chmod +x scripts/validate_ui_manifest.py scripts/seal_release_bundle.sh && \
make validate && \
make test && \
make seal && \
git add . && \
git commit -S -m "feat: initialize hardened Versatile-Ui architecture, schema validation, and release sealing" && \
git push -u origin main2020-1# Versatile-Ui

Zero-dependency, CSP-hardened modular UI token and component kit governed by Draft 2020-12 JSON Schema validation and SHA-256 release manifests.

## Security & Architecture Guarantees
- **Strict Content Security Policy:** Enforces `default-src 'none'` with self-hosted scripts and stylesheets only.
- **Zero External Tracking or CDNs:** Fully self-contained static assets suitable for air-gapped or high-assurance deployments.
- **Deterministic Build & Release Sealing:** `scripts/seal_release_bundle.sh` generates read-only (`chmod a-w`) staged artifacts and a verified `MANIFEST.sha256`.

## Quick Start
```bash
# Validate component manifest against Draft 2020-12 JSON Schema
make validate

# Run test suite
make test

# Build and cryptographically seal release archive
make seal
MIT License

Copyright (c) 2026 Robert Edward Evans (re1Lucky365)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
dist/
.pytest_cache/
__pycache__/
*.py[cod]
.venv/
venv/
.DS_Store
# Versatile-Ui

Zero-dependency, CSP-hardened modular UI token and component kit governed by Draft 2020-12 JSON Schema validation and SHA-256 release manifests.

## Security & Architecture Guarantees
- **Strict Content Security Policy:** Enforces `default-src 'none'` with self-hosted scripts and stylesheets only.
- **Zero External Tracking or CDNs:** Fully self-contained static assets suitable for air-gapped or high-assurance deployments.
- **Deterministic Build & Release Sealing:** `scripts/seal_release_bundle.sh` generates read-only (`chmod a-w`) staged artifacts and a verified `MANIFEST.sha256`.

## Quick Start
```bash
# Validate component manifest against Draft 2020-12 JSON Schema
make validate

# Run test suite
make test

# Build and cryptographically seal release archive
make seal
MIT License

Copyright (c) 2026 Robert Edward Evans (re1Lucky365)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.4
    hooks:
      - id: ruff
      - id: ruff-format
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
.PHONY: validate test lint format seal clean

validate:
	python3 scripts/validate_ui_manifest.py

test:
	pytest -v

lint:
	ruff check scripts tests
	black --check scripts tests

format:
	ruff check --fix scripts tests
	black scripts tests

seal: validate test
	bash scripts/seal_release_bundle.sh

clean:
	rm -rf dist .pytest_cache __pycache__ */__pycache__
name: Versatile-Ui CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install jsonschema pytest ruff black

      - name: Run Ruff & Black checks
        run: |
          ruff check scripts tests
          black --check scripts tests

      - name: Validate UI Manifest
        run: python scripts/validate_ui_manifest.py

      - name: Run pytest suite
        run: pytest -v

      - name: Seal and verify release bundle
        run: |
          bash scripts/seal_release_bundle.sh
          cd dist && sha256sum -c MANIFEST.sha256
3.1#!/usr/bin/env python3
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

"""Validate ui.manifest.json against Draft 2020-12 schema and verify file existence."""

from __future__ import annotations

import hashlib
import json
import sys
from pathlib import Path

from jsonschema import Draft202012Validator


def sha256_file(file_path: Path) -> str:
    digest = hashlib.sha256()
    with file_path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def validate_repository(repo_root: Path) -> list[str]:
    errors: list[str] = []
    schema_path = repo_root / "schemas" / "ui-manifest.schema.json"
    manifest_path = repo_root / "ui.manifest.json"

    if not schema_path.is_file():
        return [f"Missing schema file: {schema_path}"]
    if not manifest_path.is_file():
        return [f"Missing manifest file: {manifest_path}"]

    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    manifest = json.loads(manifest_path.read_text(encoding="utf-8"))

    validator = Draft202012Validator(schema)
    for err in sorted(validator.iter_errors(manifest), key=lambda e: list(e.path)):
        errors.append(f"Schema error at {list(err.path)}: {err.message}")

    seen_ids: set[str] = set()
    for comp in manifest.get("components", []):
        comp_id = comp.get("id", "")
        if comp_id in seen_ids:
            errors.append(f"Duplicate component ID: {comp_id}")
        seen_ids.add(comp_id)

        rel_path = comp.get("path", "")
        target = (repo_root / rel_path).resolve()
        try:
            target.relative_to(repo_root.resolve())
        except ValueError:
            errors.append(f"Path traversal blocked for component {comp_id}: {rel_path}")
            continue

        if not target.is_file():
            errors.append(f"Missing component file for {comp_id}: {rel_path}")

    return errors


def main() -> int:
    repo_root = Path(__file__).resolve().parent.parent
    errors = validate_repository(repo_root)
    if errors:
        for error in errors:
            print(f"[ERROR] {error}", file=sys.stderr)
        return 1

    manifest = json.loads((repo_root / "ui.manifest.json").read_text(encoding="utf-8"))
    for comp in manifest["components"]:
        digest = sha256_file(repo_root / comp["path"])
        print(f"[OK] {comp['id']} -> {comp['path']} (sha256:{digest})")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
name: Versatile-Ui CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dev dependencies
        run: |
          python -m pip install --upgrade pip
          pip install jsonschema pytest ruff black

      - name: Run Ruff & Black checks
        run: |
          ruff check scripts tests
          black --check scripts tests

      - name: Validate UI Manifest
        run: python scripts/validate_ui_manifest.py

      - name: Run pytest suite
        run: pytest -v

      - name: Seal and verify release bundle
        run: |
          bash scripts/seal_release_bundle.sh
          cd dist && sha256sum -c MANIFEST.sha256
# Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
# SPDX-License-Identifier: MIT

from __future__ import annotations

import json
from pathlib import Path

from scripts.validate_ui_manifest import validate_repository


def test_valid_repository_passes() -> None:
    repo_root = Path(__file__).resolve().parent.parent
    assert validate_repository(repo_root) == []


def test_missing_component_file_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    bad_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-missing",
                "path": "src/js/does-not-exist.js",
                "category": "runtime",
                "status": "stable",
            }
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(bad_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Missing component file" in e for e in errors)


def test_duplicate_component_id_fails(tmp_path: Path) -> None:
    repo_root = Path(__file__).resolve().parent.parent
    (tmp_path / "schemas").mkdir()
    (tmp_path / "src" / "styles").mkdir(parents=True)
    (tmp_path / "src" / "styles" / "tokens.css").write_text(":root {}", encoding="utf-8")
    (tmp_path / "schemas" / "ui-manifest.schema.json").write_text(
        (repo_root / "schemas" / "ui-manifest.schema.json").read_text(encoding="utf-8"),
        encoding="utf-8",
    )

    dup_manifest = {
        "name": "Versatile-Ui",
        "version": "1.0.0",
        "license": "MIT",
        "security": {
            "csp_strict": True,
            "external_cdn_allowed": False,
            "sri_required": True,
        },
        "components": [
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
            {
                "id": "vui-dup",
                "path": "src/styles/tokens.css",
                "category": "tokens",
                "status": "stable",
            },
        ],
    }
    (tmp_path / "ui.manifest.json").write_text(json.dumps(dup_manifest), encoding="utf-8")

    errors = validate_repository(tmp_path)
    assert any("Duplicate component ID" in e for e in errors)
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://github.com/re1Lucky365/Versatile-Ui/schemas/ui-manifest.schema.json",
  "title": "Versatile-Ui Manifest Schema",
  "type": "object",
  "required": ["name", "version", "license", "security", "components"],
  "additionalProperties": false,
  "properties": {
    "name": {
      "type": "string",
      "const": "Versatile-Ui"
    },
    "version": {
      "type": "string",
      "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"
    },
    "license": {
      "type": "string",
      "enum": ["MIT", "Apache-2.0"]
    },
    "security": {
      "type": "object",
      "required": ["csp_strict", "external_cdn_allowed", "sri_required"],
      "additionalProperties": false,
      "properties": {
        "csp_strict": { "type": "boolean", "const": true },
        "external_cdn_allowed": { "type": "boolean", "const": false },
        "sri_required": { "type": "boolean", "const": true }
      }
    },
    "components": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["id", "path", "category", "status"],
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^vui-[a-z0-9-]+$"
          },
          "path": {
            "type": "string",
            "pattern": "^src/[a-zA-Z0-9_./-]+$"
          },
          "category": {
            "type": "string",
            "enum": ["tokens", "layout", "controls", "runtime"]
          },
          "status": {
            "type": "string",
            "enum": ["stable", "beta", "deprecated"]
          }
        }
      }
    }
  }
}
{
  "name": "Versatile-Ui",
  "version": "1.0.0",
  "license": "MIT",
  "security": {
    "csp_strict": true,
    "external_cdn_allowed": false,
    "sri_required": true
  },
  "components": [
    {
      "id": "vui-tokens",
      "path": "src/styles/tokens.css",
      "category": "tokens",
      "status": "stable"
    },
    {
      "id": "vui-components",
      "path": "src/styles/components.css",
      "category": "layout",
      "status": "stable"
    },
    {
      "id": "vui-runtime",
      "path": "src/js/versatile-ui.js",
      "category": "runtime",
      "status": "stable"
    }
  ]
}
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

"use strict";

(() => {
  const STORAGE_KEY = "vui_theme";
  const root = document.documentElement;
  const toggleBtn = document.getElementById("vui-theme-toggle");
  const statusEl = document.getElementById("vui-integrity-status");

  function applyTheme(theme) {
    const normalized = theme === "light" ? "light" : "dark";
    root.setAttribute("data-theme", normalized);
    try {
      localStorage.setItem(STORAGE_KEY, normalized);
    } catch (_) {
      // Ignore storage errors in restricted contexts
    }
  }

  function initTheme() {
    let saved = "dark";
    try {
      saved = localStorage.getItem(STORAGE_KEY) || "dark";
    } catch (_) {
      saved = "dark";
    }
    applyTheme(saved);
  }

  if (toggleBtn) {
    toggleBtn.addEventListener("click", () => {
      const next = root.getAttribute("data-theme") === "light" ? "dark" : "light";
      applyTheme(next);
    });
  }

  if (statusEl) {
    statusEl.textContent = "CSP: STRICT | ZERO-EXTERNAL-TRACKERS";
  }

  initTheme();
})();
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta
    http-equiv="Content-Security-Policy"
    content="default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none';"
  />
  <meta name="referrer" content="no-referrer" />
  <title>Versatile-Ui — Modular Zero-Dependency UI Kit</title>
  <link rel="stylesheet" href="./styles/tokens.css" />
  <link rel="stylesheet" href="./styles/components.css" />
</head>
<body>
  <main class="vui-shell">
    <header class="vui-header">
      <div>
        <h1>Versatile-Ui</h1>
        <span id="vui-integrity-status" class="vui-badge vui-badge--ok">INITIALIZING</span>
      </div>
      <button id="vui-theme-toggle" class="vui-btn vui-btn--primary" type="button">
        Toggle Theme
      </button>
    </header>

    <section class="vui-grid" aria-label="Component Showcase">
      <article class="vui-card">
        <h2>Design Tokens</h2>
        <p>CSS custom properties supporting deterministic dark and light modes with zero runtime overhead.</p>
        <span class="vui-badge">tokens.css</span>
      </article>

      <article class="vui-card">
        <h2>Hardened CSP</h2>
        <p>Strict Content-Security-Policy blocking inline scripts, remote CDNs, and unauthorized egress.</p>
        <span class="vui-badge">default-src 'none'</span>
      </article>

      <article class="vui-card">
        <h2>Schema Governance</h2>
        <p>Every component and release artifact is validated against Draft 2020-12 JSON Schema and SHA-256 manifests.</p>
        <span class="vui-badge">ui-manifest.schema.json</span>
      </article>
    </section>
  </main>

  <script src="./js/versatile-ui.js" defer></script>
</body>
</html>
/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
0.1/* Copyright (c) 2026 Robert Edward Evans (re1Lucky365)
 * SPDX-License-Identifier: MIT
 */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--vui-font-sans);
  background-color: var(--vui-bg-primary);
  color: var(--vui-text-primary);
  line-height: 1.5;
}

.vui-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: var(--vui-space-lg);
}

.vui-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: var(--vui-space-md);
  border-bottom: 1px solid var(--vui-border-default);
  margin-bottom: var(--vui-space-lg);
}

.vui-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--vui-space-md);
}

.vui-card {
  background-color: var(--vui-bg-surface);
  border: 1px solid var(--vui-border-default);
  border-radius: var(--vui-radius-md);
  padding: var(--vui-space-md);
  transition: border-color 0.15s ease;
}

.vui-card:hover {
  border-color: var(--vui-border-accent);
}

.vui-badge {
  display: inline-block;
  padding: 2px 8px;
  font-size: 0.75rem;
  font-family: var(--vui-font-mono);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
}

.vui-badge--ok {
  color: var(--vui-status-ok);
  border-color: var(--vui-status-ok);
}

.vui-btn {
  cursor: pointer;
  font-family: var(--vui-font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  padding: var(--vui-space-sm) var(--vui-space-md);
  border-radius: var(--vui-radius-sm);
  border: 1px solid var(--vui-border-default);
  background-color: var(--vui-bg-elevated);
  color: var(--vui-text-primary);
}

.vui-btn--primary {
  background-color: var(--vui-accent-primary);
  border-color: var(--vui-accent-primary);
  color: #ffffff;
}

.vui-btn--primary:hover {
  background-color: var(--vui-accent-hover);
}
1.
# Training Center

[Click here for the deployed webpage](https://hsf-training.org)

## The project

There is a large number of training resources for newcomers in the field of High Energy Physics. The [HSF Training group](https://hepsoftwarefoundation.org/activities/training.html) together with [IRIS-HEP](https://iris-hep.org/) has started to compile a curriculum of such training modules that helps to get beginners up to speed quickly. However, the [current listing](https://hepsoftwarefoundation.org/training/curriculum.html) in the form of a static table is quickly becoming overwhelming, and we cannot include many resources because of space limitations.

This project is about creating a new training center that turns the static page into a dynamic list of training content that can be filtered by attributes such as programming language, common tasks, type of training, HEP experiment, etc.

## Run it

```bash
# once
npm install
# always
npm run develop
```

## Contributors ✨

This website is based on a prototype from [@aniumbott](https://github.com/Aniumbott/).
Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/ariostas"><img src="https://avatars.githubusercontent.com/u/7596837?v=4?s=100" width="100px;" alt="Andres Rios Tascon"/><br /><sub><b>Andres Rios Tascon</b></sub></a><br /><a href="https://github.com/hsf-training/training-center/commits?author=ariostas" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://aniketrana.tech/"><img src="https://avatars.githubusercontent.com/u/76243585?v=4?s=100" width="100px;" alt="Aniket Rana"/><br /><sub><b>Aniket Rana</b></sub></a><br /><a href="https://github.com/hsf-training/training-center/commits?author=Aniumbott" title="Code">💻</a> <a href="#design-Aniumbott" title="Design">🎨</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.lieret.net/"><img src="https://avatars.githubusercontent.com/u/13602468?v=4?s=100" width="100px;" alt="Kilian Lieret"/><br /><sub><b>Kilian Lieret</b></sub></a><br /><a href="https://github.com/hsf-training/training-center/commits?author=klieret" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/richa2710"><img src="https://avatars.githubusercontent.com/u/62288297?v=4?s=100" width="100px;" alt="Richa Sharma"/><br /><sub><b>Richa Sharma</b></sub></a><br /><a href="https://github.com/hsf-training/training-center/commits?author=richa2710" title="Code">💻</a></td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td align="center" size="13px" colspan="7">
        <img src="https://raw.githubusercontent.com/all-contributors/all-contributors-cli/1b8533af435da9854653492b1327a23a4dbd0a10/assets/logo-small.svg">
          <a href="https://all-contributors.js.org/docs/en/bot/usage">Add your contributions</a>
        </img>
      </td>
    </tr>
  </tfoot>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!
