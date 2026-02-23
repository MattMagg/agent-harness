# Checklist: PR Review (Agents and Humans)

- [ ] Diff is focused; unrelated changes split out
- [ ] Validation evidence present (commands run + outcomes)
- [ ] `npm run lint` passes
- [ ] `npm run build` passes
- [ ] If gateway/protocol changed: `npm run probe` passes
- [ ] Boundary surfaces validate shapes (no “YOLO” parsing)
- [ ] Docs updated where behavior/commands changed

