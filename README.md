# MISP Workflow Blueprints

Starting from version 2.4.160, MISP supports the "workflow" feature allowing site-administrator to modify the default behavior of MISP. Action such as the list below are now possible thanks to this feature:
- Prevent the publishing of Event if some criteria are not met
- Prevent queries against third-party services based on tags attached to Attribute/Event (e.g. `PAP:RED`)
- Post data using webhook for some actions
- Send notifications to chat platform such as Mattermost or Slack
- And much more

 MISP comes with some default workflow blueprints which can be added in any MISP. This repository contains all the default blueprints.

For more information about MISP workflows in MISP, the training materials [MISP Workflows](https://www.misp-project.org/misp-training/a.12-misp-workflows.pdf) is a good start.

## Blueprints

- [Attach `tlp:clear` on `tlp:white`](./blueprints/blueprint_attach-tlp_clear-on-tlp_white_1661328256.json) - Attach the `tlp:clear` tag on elements having the `tlp:white` tag.
- [`PAP:RED` and `tlp:red` Blocking](./blueprints/blueprint_pap_red-and-tlp_red-blocking_1661328258.json) - Block actions if any attributes have the `PAP:RED` or `tlp:red` tag.
- [Remote `to_ids` flag if the indicator appears in known file list](https://github.com/MISP/misp-workflow-blueprints/blob/main/blueprints/blueprint_disable-to_ids-flag-for-existing-hash-in-hashlookup_1667228944.json) - Disable to_ids flag for existing hash in [hashlookup](https://www.hashlookup.io/).
- [Set tag based on BGP Ranking maliciousness level](https://github.com/MISP/misp-workflow-blueprints/blob/main/blueprints/blueprint_set-tag-based-on-bgp-ranking-maliciousness-level_1668498668.json) - Set tag based on [BGP Ranking](https://bgpranking.circl.lu) maliciousness level.

### Four-eyes review

Use these blueprints to require an independent review before marking an event complete, or to check for approval again at publication. Both use the [workflow taxonomy v16](https://github.com/MISP/misp-taxonomies/pull/367) proposed for [issue #216](https://github.com/MISP/misp-taxonomies/issues/216).

| Blueprint | Blocking trigger | What it checks |
| --- | --- | --- |
| [Four-eyes review before event completion](./blueprints/blueprint_four-eyes-completion.json) | **Event Tag Before Save** from [MISP PR #11444](https://github.com/MISP/MISP/pull/11444) | Only a known account other than the event creator can attach a review decision, and the decision must be local. Adding `workflow:state="complete"` requires an existing local approval with no pending local review. |
| [Require local four-eyes approval at publication](./blueprints/blueprint_four-eyes-publication.json) | **Event Publish** on MISP `develop` | Checks every event reaching this trigger for local approval and outstanding local requests, even if the event has no workflow state. It cannot identify who recorded the approval. |

#### Setup

1. Enable the workflow taxonomy and the review and state tags. Use the canonical lowercase names, as the publication workflow matches them exactly. Check any existing approvals before enabling the rules.
2. As a site administrator, enable `Plugin.Workflow_enable`, the chosen trigger, **IF :: Generic** and **Stop execution**. Import the corresponding JSON in **Workflow Blueprints**, or update default blueprints if your installation includes these files.
3. In the workflow editor, add the blueprint to a workflow for its trigger. Connect the trigger to the leftmost **IF :: Generic** block. Save and enable the workflow. Use separate workflows if deploying both checks.
4. Test with two accounts on a staging instance. The rules apply to all events reaching those triggers, including automated operations. Check import and synchronisation behaviour before rollout.

#### Example review

1. The author adds `workflow:four-eyes="requested"` locally. Confirm that the author cannot approve their own event or mark it complete.
2. A second analyst removes the request and adds either `workflow:four-eyes="changes-requested"` or `workflow:four-eyes="approved"` locally. If changes are needed, revise the event and replace the decision with a fresh request.
3. With approval in place, remove any incomplete state and add `workflow:state="complete"`. Keep the approval. A global approval, an attribute tag or a local approval alongside a pending local request should fail the check.
4. After substantive edits, reopen the event, remove the old approval and request another review. The workflows do not expire decisions or bind them to a revision.

The completion rule checks account IDs against the event's stored creator. It does not check the last editor, reviewer roles or whether two accounts correspond to different people. Restrict tagging rights and review automation accounts accordingly. Changing the event's analysis field is a separate operation. For sites that also require a different publisher, see `MISP.block_publishing_for_same_creator`.

### Curation blueprints
- [Curation - Allow curation process](./blueprints/blueprint_curation---allow-curation-process.json)
- [Curation - Assign threat-level based on enriched location](./blueprints/blueprint_curation---assign-threat-level-based-on-enriched-location.json)
- [Curation - Assign a country GalaxyCluster on IPs](./blueprints/blueprint_curation---assign-a-country-galaxycluster-on-ips.json)
- [Curation - Normalize TLP & PAP Tag](./blueprints/blueprint_curation---normalize-tlp-&-pap-tag.json)
- [Curation - Remove automation flag from known non-malicious hashes](./blueprints/blueprint_curation---remove-automation-flag-from-known-non-malicious-hashes.json)
- [Curation - Remove automation flag from false-positive tripping over warninglist](./blueprints/blueprint_curation---remove-automation-flag-from-false-positive-tripping-over-warninglist.json)
- [Curation - Remove automation flag from data having correlation with predefined feed](./blueprints/blueprint_curation---remove-automation-flag-from-data-having-correlation-with-predefined-feed.json)
- [Curation - Toggle automation flag from network IoC based on AbuseIPDB](./blueprints/blueprint_curation---toggle-automation-flag-from-network-ioc-based-on-abuseipdb.json)
- [Curation - Toggle automation flag from URLs based on Google-Safe-Browsing](./blueprints/blueprint_curation---toggle-automation-flag-from-urls-based-on-google-safe-browsing.json)

## How to contribute your workflow blueprints?

It's very easy. Fork the repository, create a new JSON file with your blueprint and make a pull-request.

## License

The MISP workfows are [dual-licensed](./LICENSE.md) under CC-0 and a simple 2-clause BSD license.
