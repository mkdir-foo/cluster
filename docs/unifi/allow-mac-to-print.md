# Add a MAC to the printer allowlist

Get access to Unifi API: @access-unifi-api.md — base URL, auth, `.env`, pagination, and
the write-approval policy all live there. Not repeated here.

Every snippet below assumes:

```sh
. bin/unifi-env
SITE_ID=$SITE_UUIDS   # single site; disambiguate per access-unifi-api.md if several
```

Same procedure as @allow-mac-to-access-nfs.md, different policy. Read that one for the
reasoning; this page only records what differs.

## What you are editing

One ZBF policy, named:

```
6.2 Userland -> Homeland (Printing, named hosts)
```

It is the only exception to `userland → homeland: deny`. Shape:

- **source** zone Userland, `trafficFilter.type = MAC_ADDRESS`, holding the allowlist
- **destination** zone Homeland, ports `631` (IPP/IPPS), `515` (LPD), `9100` (raw)
- protocol `TCP` (named protocol, not the `TCP_UDP` preset)
- `allowReturnTraffic: true`

The `(Return)` policy at index `30000` is `DERIVED` — the controller generates it from
`allowReturnTraffic`. Never create or edit it by hand.

Destination is the **whole Homeland zone** on those ports, not the printer's address. The
printer is on DHCP with no reservation, and ZBF has no destination MAC filter, so pinning
an IP would break silently on lease change. Anything else in Homeland listening on these
ports is also reachable by allowlisted clients — today that is only the printer.

## Steps

**1. Find the policy ID by name.**

```sh
POLICY_ID=$(curl -k -sS "$UNIFI_BASE/sites/$SITE_ID/firewall/policies?limit=500" \
  -H "X-API-KEY: $UNIFI_API_KEY" \
  | jq -r '.data[] | select(.name == "6.2 Userland -> Homeland (Printing, named hosts)") | .id')
```

Match the exact name — `startswith` would also catch the `(Return)` policy.

**2. Read the current object.**

```sh
curl -k -sS "$UNIFI_BASE/sites/$SITE_ID/firewall/policies/$POLICY_ID" \
  -H "X-API-KEY: $UNIFI_API_KEY" > /tmp/print-policy.json

jq '.source.trafficFilter.macAddressFilter.macAddresses' /tmp/print-policy.json
```

**3. Confirm the MAC is real and sits in userland** (`10.2.0.0/23`).

```sh
curl -k -sS "$UNIFI_BASE/sites/$SITE_ID/clients?limit=200" \
  -H "X-API-KEY: $UNIFI_API_KEY" \
  | jq -r '.data[] | "\(.macAddress)  \(.ipAddress)  \(.name)"' | grep -i "$NEW_MAC"
```

**4. Append, then PUT the whole object back.**

```sh
jq --arg m "$NEW_MAC" \
  '.source.trafficFilter.macAddressFilter.macAddresses += [$m]' \
  /tmp/print-policy.json > /tmp/print-policy-new.json

curl -k -sS -X PUT "$UNIFI_BASE/sites/$SITE_ID/firewall/policies/$POLICY_ID" \
  -H "X-API-KEY: $UNIFI_API_KEY" -H 'Content-Type: application/json' \
  --data @/tmp/print-policy-new.json
```

Lowercase, colon-separated. `uniqueItems` — duplicates are rejected.

**5. Verify.**

```sh
curl -k -sS "$UNIFI_BASE/sites/$SITE_ID/firewall/policies/$POLICY_ID" \
  -H "X-API-KEY: $UNIFI_API_KEY" \
  | jq '.source.trafficFilter.macAddressFilter.macAddresses | length, .'
```

## Client side

**No auto-discovery.** Bonjour/mDNS does not cross VLANs, so the printer never shows up in
the add-printer list. Add it by IP, protocol IPP.

Look the IP up rather than trusting an old note — it is a DHCP lease:

```sh
curl -k -sS "$UNIFI_BASE/sites/$SITE_ID/clients?limit=200" \
  -H "X-API-KEY: $UNIFI_API_KEY" \
  | jq -r '.data[] | select(.name | startswith("BRW")) | "\(.ipAddress)  \(.name)"'
```

Brother hostnames are `BRW` + MAC. If the lease moves, the client's saved printer breaks;
the firewall rule does not. A DHCP reservation fixes that, but the integration API cannot
set one — use the UniFi UI.

## Not opened

Add to `portFilter.items` only if needed:

| Port | Use |
| --- | --- |
| `443/tcp` | Brother web admin; IPPS on some models |
| `161/udp` | SNMP — toner/ink levels. Needs protocol widened to `TCP_UDP`. |

Widening ports widens them to the whole Homeland zone, not just the printer.

## Removing a MAC

Same shape, `-=` instead of `+=`. `minItems: 1` — to revoke the last client, delete the
policy (the derived `(Return)` goes with it), which restores a flat
`userland → homeland` deny.
