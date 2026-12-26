# dxf-cleaner

Windows tool (Rust, egui) that cleans polluted DXF exports into continuous lines and true arcs for cutting machines. See `README.md` for build, test and packaging commands.

## Agent skills

### Issue tracker

Issues live in GitHub Issues for vashz/dxf-cleaner (gh CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` + `docs/adr/` at the repo root (created lazily). See `docs/agents/domain.md`.

### Handoff

`/mattpocock-skills:handoff` saves its handoff document in `docs/handoff/` at the repo root (gitignored), overriding the skill's temp-directory default.

## Testing from Linux

The **dxf-cleaner** cloud environment has the Windows cross-compiler, and Wine as the test runner for the Windows target. Run these from the repo root:

```bash
# App tests, on Linux and as Windows programs
cargo test --locked
cargo test --locked --target x86_64-pc-windows-gnu

# Installer tests (Windows only; they embed the app exe, so build it first)
cargo build --locked --target x86_64-pc-windows-gnu
DXF_APP_VERSION=0.0.0 DXF_APP_EXE="$PWD/target/x86_64-pc-windows-gnu/debug/dxf-cleaner.exe" \
  cargo test --locked --manifest-path installer/Cargo.toml --target x86_64-pc-windows-gnu \
  -- --skip cleanup_script_removes_folder_and_itself
```

The skipped test always fails under Wine, whose `cmd` can't run a script that deletes itself. Windows CI runs it. CI also builds the release files, so a change to the installer or `package.ps1` is only proven there.

## Next Step

When a requested task is fully done, end the reply with a **Next Step** section: the 1–3 most useful follow-ups for this project, each a concrete action, most useful first. Leave it out when nothing follows. Suggest only; start one when Boyd asks for it.

```markdown
### Next Step
- <recommended next action>
- <optional second action>
- <optional third action>
```
