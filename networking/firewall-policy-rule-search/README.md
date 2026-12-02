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

## How it works

- Rule collection groups are indexed in the `networkresources` table as `microsoft.network/firewallpolicies/rulecollectiongroups`.
- `mv-expand` flattens `properties.ruleCollections`, then `rc.rules`, so each rule is one row.
- The filter searches the whole rule as text, so it does not depend on exact field names. It catches a CIDR in `sourceAddresses` or `destinationAddresses`, and a URL in `targetFqdns`, `targetUrls` or `destinationFqdns`.
- The `rule` column holds the full rule. Click a row to see ports, protocols, IP groups and the rest.

## Matching behavior

- **Both values are substring matches.** `10.10.0.0/16` could also match `110.10.0.0/16`. `login.example.com` also finds `*.login.example.com`.
- A CIDR only matches if that exact string is in the rule. It will not match a rule holding a larger range like `10.0.0.0/8`.
- To search for only one value, set the other `let` to a string that cannot match, for example `"zzz-none"`.

### Optional: range containment

To ask "is this IP covered by any rule?", add after the `mv-expand` lines. Not every KQL function is supported in Resource Graph, so test it first.

```kusto
| mv-expand d = rule.destinationAddresses
| where ipv4_is_in_range("10.10.5.4", tostring(d))
```

## Known gaps

- **IP groups:** rules that reference an IP group store only its ID, not the CIDRs. Query `microsoft.network/ipgroups` separately and join.
- **Classic rules:** firewalls with rules stored inside the firewall itself (not a policy) need a different query on `resources` with `microsoft.network/azurefirewalls`.
- **Parent policies:** a rule inherited from a base policy appears under the parent policy only. To map children, join on `properties.basePolicy.id` from `microsoft.network/firewallpolicies`.
- **DNAT rules:** not checked by this query.
- **Access:** results cover only subscriptions you can read.

## Status

The first lines (the table and type filter) are confirmed working in a live tenant. The expansion and filter steps are being tested. An earlier version that used `mv-expand ... limit 2000` failed with a `ParserFailure`, so do not add `limit` back. If a step fails, run the query one line at a time with `| take 10` to find it.

## References

- [Microsoft.Network firewallPolicies/ruleCollectionGroups](https://learn.microsoft.com/en-us/azure/templates/microsoft.network/firewallPolicies/ruleCollectionGroups)
- [Microsoft Q&A: firewall rules via Resource Graph](https://learn.microsoft.com/en-us/answers/a/1898103)
- [Track Azure Firewall rule set changes](https://learn.microsoft.com/en-my/azUre/firewall/rule-set-change-tracking)
