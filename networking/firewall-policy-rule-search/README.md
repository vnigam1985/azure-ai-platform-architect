# Find a firewall rule across all Azure Firewall Policies

One Azure Resource Graph query that answers: does this rule exist in any of my firewall policies?

It matches:
- a **network rule** containing a specific CIDR (source or destination)
- an **application rule** containing a specific URL or FQDN

## Files

| File | Purpose |
|---|---|
| `find-rule.kql` | The query. Edit the two `let` values at the top. |

## How to use

1. Open **Resource Graph Explorer** in the Azure portal.
2. Set scope to **Directory** or a management group so every subscription is searched.
3. Paste `find-rule.kql`.
4. Change `cidr` and `url` to what you are looking for.
5. Run. Each row is one matching rule with its policy, rule collection group, rule collection, priority and action.

To search only one of the two, set the other `let` value to a string that cannot match, for example `"zzz-none"`.

## How it works

- Rule collection groups are indexed in the `networkresources` table as `microsoft.network/firewallpolicies/rulecollectiongroups`.
- A `contains` pre-filter on `properties` skips groups that cannot match. This keeps `mv-expand` under Resource Graph row limits.
- `mv-expand` flattens `properties.ruleCollections`, then `rc.rules`, so each rule is one row.
- Network rule fields checked: `sourceAddresses`, `destinationAddresses`.
- Application rule fields checked: `targetFqdns`, `targetUrls`.

## Matching behavior

- **CIDR is an exact string match.** `10.10.0.0/16` will not match a rule that holds `10.0.0.0/8`, and will not falsely match `110.10.0.0/16`.
- **URL is a substring match.** `login.example.com` also finds `*.login.example.com`.

### Optional: range containment

To ask "is this IP covered by any rule?", add after the `mv-expand` lines. Not every KQL function is supported in Resource Graph, so test it first.

```kusto
| mv-expand d = rule.destinationAddresses limit 2000
| where ipv4_is_in_range("10.10.5.4", tostring(d))
```

## Known gaps

- **IP groups:** rules that reference an IP group store only its ID, not the CIDRs. Query `microsoft.network/ipgroups` separately and join.
- **Classic rules:** firewalls with rules stored inside the firewall itself (not a policy) need a different query on `resources` with `microsoft.network/azurefirewalls`.
- **Parent policies:** a rule inherited from a base policy appears under the parent policy only. To map children, join on `properties.basePolicy.id` from `microsoft.network/firewallpolicies`.
- **DNAT rules:** not checked by this query.
- **Access:** results cover only subscriptions you can read.

## Status

Written from the Microsoft.Network ARM schema and a published Resource Graph pattern. Not yet verified against a live tenant. Run it once without the final `where` and confirm the column names before relying on it.

## References

- [Microsoft.Network firewallPolicies/ruleCollectionGroups](https://learn.microsoft.com/en-us/azure/templates/microsoft.network/firewallPolicies/ruleCollectionGroups)
- [Microsoft Q&A: firewall rules via Resource Graph](https://learn.microsoft.com/en-us/answers/a/1898103)
- [Track Azure Firewall rule set changes](https://learn.microsoft.com/en-my/azUre/firewall/rule-set-change-tracking)
