# DACLhound Wiki

A visual guide to exploring Active Directory data collected by DACLhound. Screenshots show Viewer examples; results depend on the loaded JSON file and the permissions of the account used for collection.

## Guides

- [Viewer: Graph, Search, and Pathfinding](Viewer)
- [SCCM/MECM Inventory in the Viewer](SCCM-MECM)

## Open the Viewer

Start the graph server with an existing JSON file:

```sh
daclhound graph start --input lab.local.json
```

Or start with an empty graph and import a JSON file from **Add data**:

```sh
daclhound graph start
```

Then open the local address printed by the command. To collect SCCM/MECM inventory for the Viewer, run `daclhound collect` with `--sccm`; this check is optional and is not enabled by default.
