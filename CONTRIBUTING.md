# UI contribution checklist

## Action controls

Before creating, changing, or auditing an action control, read and apply the [mandatory Homebase action-control standard](https://github.com/TatvLabs/homebase/blob/main/docs/standards/action-control-guidance.md). It covers new and existing controls; existing controls are not grandfathered, and ordinary navigation links remain links. Homebase issue [#56](https://github.com/TatvLabs/homebase/issues/56) tracks the shared standard.

This documentation adopts the standard. Issue [#7](https://github.com/TatvLabs/tatvverceldummy/issues/7) tracks standard adoption and review of current CTA semantics. The current page in index.html has no implemented button actions and no semantic button or role="button" controls. Its two CTA anchors use href="#"; the page does not establish their intended destinations or whether they are actions. Leave that semantics unresolved until evidenced. Review future implemented actions against the standard; no runtime retrofit is identified where no action is implemented.


PRs use the [repository PR template](.github/PULL_REQUEST_TEMPLATE.md) to record action-control review evidence.
