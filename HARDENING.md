<!-- markdownlint-disable -->

# Hardening Report: taiki-e--cache-cargo-install-action/v3.0.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **taiki-e--cache-cargo-install-action/v3.0.9** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Prepare' steps in action.yml (non-Windows run: block at line 45, Windows run: block at line 87) run pre.sh, and pre.sh writes values taken from inputs to the special environment files without removing newlines. pre.sh reads tool, git, tag, rev and features from INPUT_TOOL, INPUT_GIT, INPUT_TAG, INPUT_REV and INPUT_FEATURES (inputs.*). It never runs the `printf '%s' ... | tr -d '\n\r'` sanitization step, and it never rejects newlines. (1) Line 379: `printf '%s\n' "${bin_dir}" >>"${GITHUB_PATH}"`. Here bin_dir is "${RUNNER_TOOL_CACHE}/${tool}/bin", so a newline in inputs.tool adds attacker-chosen PATH entries. (2) Line 393: `cat >>"${GITHUB_OUTPUT}" <<EOF` writes tool=${tool}, git=${git}, tag=${tag}, rev=${rev}, features_flag=${features_flag} and other values as key=value lines. A newline in any of these inputs adds or overrides step outputs. On the git code path the crates.io lookup and version checks are skipped, so these values reach the file unchanged. Later steps consume those outputs (cache path/key, install env). Fix: strip CR/LF from each value with `printf '%s' "$v" | tr -d '\n\r'` before the write, or reject inputs that contain newlines.

Locations:

- `pre.sh:379`
- `pre.sh:393`
- `action.yml:45`
- `action.yml:87`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

pre.sh: right after the inputs are read, the script now fails (via bail) if tool, locked, git, tag, rev, features, no-default-features or all-features contains a newline or carriage return. Added a sanitize() helper (printf '%s' | tr -d '\n\r'). It is applied to bin_dir before the GITHUB_PATH write. It is also applied to every value written to GITHUB_OUTPUT, which now uses one printf per key instead of the unquoted heredoc. sanitize() only ever receives plain variables, never nested command substitutions, so a failing command can't be hidden. Behaviour for valid inputs is unchanged. action.yml already passes all inputs through env: and needed no changes.

