# Viewer: Graph, Search, and Pathfinding

The Viewer displays collected objects and their relationships in an interactive graph. Use it to inspect permissions, group membership, and paths between objects.

**Guides:** [Home](Home) · [SCCM/MECM](SCCM-MECM)

## Main graph

When you open a JSON file, the Viewer displays the overall graph. Nodes represent directory objects; edges represent collected relationships and permissions.

![DACLhound graph overview](images/01-graph-overview.png)

![Main graph with visible relationships](images/02-default-graph.png)

### Select an object

Click a node to focus it and view its details in the right-hand panel. The graph focuses on relationships relevant to that object. Available sections depend on the object type and may include **Members**, **Member Of**, **Outbound Object Control**, and **Inbound Object Control**.

![Focused object and details panel](images/03-object-focus.png)

### Members and navigating between objects

For a group, **Members** lists its members. Click an object in the list to focus it and view its details. Press `Esc` twice to step back through navigation, or click **Home** in the bottom toolbar to return to the full graph.

![Group members list](images/04-group-members.png)

![Member details](images/05-member-details.png)

![Home button to return to the full graph](images/06-home-restore-graph.png)

**Member Of** lists the groups that contain the selected object. Its entries are clickable too.

![Member Of section](images/07-member-of.png)

### Permissions on other objects

**Outbound Object Control** lists permissions the selected object has over other objects. **Inbound Object Control** lists objects that have permissions over the selected object. Expanding a section adds its relationships to the graph. Expand multiple sections to compare them, or collapse a section to remove its relationships from view.

![Outbound Object Control section](images/08-outbound-object-control.png)

![Inbound Object Control section](images/09-inbound-object-control.png)

Click an edge to view the permission details and the available ACE description. If a group holds the permission, the panel may also show its members to help identify the principals behind the relationship.

![Permission details](images/10-permission-details.png)

When an abuse recipe is available, the panel shows **Linux Abuse** with a command prefilled from the selected relationship. DACLhound does not retrieve passwords: known values are filled in, while secrets are left for you to provide. **References** links to more information about the technique.

![Linux Abuse and references](images/11-linux-abuse-and-references.png)

## Search for objects and explore relationships

Use **Search** to find objects included in the loaded JSON. Select a result to focus it and open its details.

![Search for directory objects](images/12-search-directory-objects.png)

![Selected search result](images/13-search-result.png)

Expand sections in the side panel to add the focused object’s membership and control relationships to the graph. The graph and panel stay in sync.

![Member Of relationships in the graph](images/14-expand-membership.png)

![Outbound control relationships in the graph](images/15-expand-outbound-control.png)

![Inbound control relationships in the graph](images/16-expand-inbound-control.png)

![Combined membership and outbound control](images/17-combine-relationship-sections.png)

## Graph display

If you have moved nodes or want a clearer layout, use **Reset current graph positions** to rearrange the current graph.

![Reset graph positions](images/18-reset-graph-positions.png)

The **Labels** control changes how much text is shown on nodes and edges.

![Label display modes](images/19-label-display-modes.png)

The hidden-objects control lets you select and hide nodes in the graph. Use the same control to restore hidden objects, either all at once or individually.

![Hide selected objects](images/20-hide-graph-objects.png)

![Restore hidden objects](images/21-restore-hidden-objects.png)

**Hide interface** temporarily hides the Viewer controls to clear the graph, for example, when taking a screenshot.

![Viewer interface hidden](images/22-hide-interface.png)

The bottom-toolbar search finds nodes currently present in the visible graph. Selecting a result highlights and focuses that node. To search all objects in the JSON, use **Search** in the main panel.

![Search the visible graph](images/23-search-visible-graph.png)

![Object highlighted in the graph](images/24-focus-visible-graph-object.png)

## Pathfinding

In **Pathfinding**, choose a starting node and a target node to look for a route between them. When the loaded data contains a route, the Viewer displays the relationships that make it up.

![Select pathfinding source and target](images/25-pathfinding-select-endpoints.png)

![Pathfinding result](images/26-pathfinding-result.png)

## Queries

**Queries** contains predefined searches for groups of objects or relationships. Select a query to display its results in the graph.

![Prebuilt queries](images/27-prebuilt-queries.png)

## SCCM/MECM

If the JSON was collected with `--sccm`, the graph may include SCCM/MECM sites, roles, and attack transitions. See the [SCCM/MECM guide](SCCM-MECM) for collection instructions and how to interpret these items.
