# vamp_permissions

Define CanCanCan-style abilities in a Vampiric policy. One decision drives controller guards, view checks and collection scopes. The Blood package has no dependencies or runtime capabilities. Your app owns identity, role assignment, and the mapping from each model to a tenant and an owner.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Define rules in the app and apply them when reading or changing records.

Run in a Vampiric app on Blood 0.0.24.

```sh
blood pkg add github:VampiricHQ/vamp_permissions@v0.0.1
vamp check
vamp test
```

## Define one policy per resource

In `app/policies/event.blood`, derive the rules from the current membership. A reviewer can approve events owned by others. A member can edit only their own events.

```blood
priv fn event_rules(reviewer: bool) -> Vec<vamp_permissions.Rule> {
    let rules: Vec<vamp_permissions.Rule> = [
        .Allow("read", "event", .Tenant),
        .Allow("update", "event", .Owned),
    ]
    if reviewer {
        rules.push(.Allow("approve", "event", .Tenant))
        rules.push(.Deny("approve", "event", .Owned))
    }
    rules
}
```

Build `Actor` from a verified identity and a current, active membership in the selected tenant. Use persistent values for each `Record`. Keep actor, tenant, owner, role, action and subject under server control. A guest has no actor. A zero ID or inactive actor has no access.

```blood
test "a reviewer cannot approve their own event" {
    let actor = vamp_permissions.Actor { id: 8, tenant: 2, active: true }
    let rules = event_rules(true)
    let mine = vamp_permissions.Record { tenant: 2, owner: 8 }
    let another = vamp_permissions.Record { tenant: 2, owner: 9 }
    assert vamp_permissions.can(actor, rules, "update", "event", mine)
    assert !vamp_permissions.can(actor, rules, "approve", "event", mine)
    vamp_permissions.authorize(actor, rules, "approve", "event", another)?
}
```

`can` returns a boolean for display. `authorize` fails with `vamp_permissions.Denied` for a blocked operation. Use the latter before acting, even when the UI hides the control. Resolve fresh identity and membership when performing a write or delivering a job, download or live update. The package stores no permissions between calls.

### Rules and precedence

* Each rule names an exact operation and resource. Use 1–64 lowercase ASCII letters, digits or underscores with a leading letter. A malformed declaration invalidates the whole rule set.
* `.Owned` matches a record belonging to the actor in their current tenant. `.Tenant` matches any positive owner in that tenant. Neither grants access to ownerless or global records.
* `.Allow("manage", "event", .Tenant)` grants every operation on events in this tenant, including any added later. Reserve it for roles that should receive future actions. Checks always name a concrete operation. Calling `can` with `"manage"` returns false.
* A matching denial overrides every grant in either declaration order. This differs from policies that rely on later declarations to restore access. No matching grant means denial.

## Scope before loading

Use `vamp_permissions.scope_for(actor, rules, "read", "event")` in `app/models/event.blood`. On `.None` return no rows. On `.Some(allowed)` bind both the tenant and ownership condition into the count, list and detail queries. Apply sorting, pagination and record ID restrictions inside that scope.

| `allowed.ownership` | Required SQL predicate for event rows |
| --- | --- |
| `.Any` | `tenant_id = :tenant AND owner_id > 0` |
| `.Only(owner)` | `tenant_id = :tenant AND owner_id = :owner` |
| `.Except(owner)` | `tenant_id = :tenant AND owner_id > 0 AND owner_id <> :owner` |

Bind `:tenant` to `allowed.tenant` and `:owner` to the matched positive owner. Check that each ID fits the database type before conversion. Scope mutations using their own action, including a check of the proposed owner and tenant if those fields can change.

For a small collection already held in memory, `accessible_by` preserves input order. The projection tells the policy which fields represent tenant and owner.

```blood
priv fn editable(actor: vamp_permissions.Actor, rules: [vamp_permissions.Rule],
    events: [Event]) -> Vec<Event> {
    vamp_permissions.accessible_by(actor, rules, "update", "event", events, |event: Event|
        vamp_permissions.Record { tenant: event.tenant_id, owner: event.owner_id })
}
```

Use `allowed.contains(record)` to reuse one decision within a request. For a generated `vamp_web.AccessPolicy`, map each supported operation explicitly to a resource and action. Return false for unsupported operations. Keep public reader rules separate.

Run `blood check && blood lint && blood test --engine native` from this checkout.
