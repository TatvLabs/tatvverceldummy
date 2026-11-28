# Pull request checklist

The current CTA-semantics finding is tracked in [issue #7](https://github.com/TatvLabs/tatvverceldummy/issues/7) and is based on index.html.

## Action-control review

- [ ] For PRs that create, change, or audit action controls, read and apply the [Homebase action-control standard](https://github.com/TatvLabs/homebase/blob/main/docs/standards/action-control-guidance.md) and include its required per-control/state evidence for all new, changed, and migration-target controls, as well as any existing controls audited without modification.
- [ ] If this PR changes the CTA anchors in index.html or implements one as an action, document the evidence for its semantics; href="#" alone does not establish a destination or action.
