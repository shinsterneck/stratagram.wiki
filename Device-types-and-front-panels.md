## Shapes by type

The **Type** list in the panel is grouped by category: Routing & switching, Security, Wireless,
Servers & clients, Virtualization, Data center, Cabling, Internet & cloud. Any other type can still
be typed in. Each type has a small picture of its stencil there and in the right-click menu. The
type sets the outline and a symbol:

| Type | Shape |
|---|---|
| router | a pill with the classic four routing arrows |
| ospf router | the arrows in a ring |
| bgp reflector | a route bouncing off a mirror |
| switch | a box with two rows of ports along the bottom |
| firewall | a brick wall |
| load balancer | a hexagon with one arrow fanning out into three |
| server | a box with rack ears and a stack of rack units |
| cloud | a cloud |
| internet | a globe |
| client | a monitor on a stand |
| access point | a rounded box with radio waves |
| standalone ap | the waves over a dot in a ring (an AP on its own) |
| managed ap | the waves on a dot tied down to a small controller square (an AP run by a controller) |
| wlan controller | a box with a controller unit and radio waves rising from it |
| virtual switch | a rounded box with a switch's two arrows in a dashed frame (quick add vswitch, vss) |
| distributed virtual switch | the arrows over three hosts tied together (quick add dvs, vds, dvswitch) |
| cloud proxy | a cloud with a shield: a cloud security proxy or SaaS secure web gateway (quick add proxy, swg) |
| lan fabric | a rounded box with an inner frame: two spines wired to three leaves (quick add computefabric) |
| san fabric | the spines wired to a storage cylinder (quick add storagefabric, fcfabric) |
| converged fabric | the spines wired to a server and a storage cylinder |
| ai fabric | the spines wired to two GPU chips (quick add gpufabric, aibackend) |
| patch panel | a rack panel's front with numbered sockets (see below) |
| none or custom | a rounded box |

Symbols sit left of the name, or small above it when the name is too long to share the row, and
are left out when there is no room for either. The shape stays within the device's box, where its
ports sit. Devices with others inside keep their outline but leave out the symbol and inner lines.

SVG export draws the same. draw.io export uses its nearest built-in shape (pill, hexagon, process,
cloud, ellipse) without the symbols, and draws virtual and distributed virtual switches dashed;
CML export makes them unmanaged switches.

## Cloud providers

**aws**, **azure**, **google cloud**, **alibaba cloud**, **telekom cloud**, **stackit**, and
**zscaler** for the Zscaler proxy service (quick add zia) are clouds with a tile in the provider's
color and a monogram: simple stand-ins, not the providers' logos. Quick add also takes amazon,
gcp, google, alibaba, aliyun, otc and telekom.

With devices inside, a provider cloud becomes a group box with the tile in its top left corner,
like draw.io's AWS Cloud groups. The tile is exported to SVG and draw.io too.

## Patch panels

**patch panel** (Cabling; quick add pp, patch) is a rack panel's front with mounting ears and
numbered sockets. Set **Ports** (1 to 288) and **Connector** in the panel:

- **RJ45**: the jack with its latch slot
- **LC**: a duplex adapter with two ferrules
- **SC**: a square adapter

Sockets are grouped in sixes, up to 24 in a row; more go into further rows, filled evenly (48
ports: two rows of 24). The panel sizes itself to them: wider with more ports per row, taller with
more rows. Made narrower by hand, the sockets shrink to fit.

**Cabling the front:** each socket takes a line like a port. Drag from a socket to draw one, drop a
line end or a connection point on a socket to plug it in, drag a socket's port to another socket to
repatch it (onto the border, it becomes an ordinary port). The line plugs into the middle of the
socket (of an LC duplex adapter, between its halves): the panel shows the plug and a cord to its
edge, where the line goes on straight up or down.

**Cabling the back:** the back of a socket (a rear port) is cabled at the panel's top or bottom
edge right above or under it. Draw a line to (or put a port on) the edge there, and it comes out
exactly at its socket, with a dotted tie up to it. That socket's front cable then leaves at the
other edge, so the way through the panel can be followed.

Ports plugged into a socket (on a patch panel or a switch) are known by their socket's number:
their names show only when you point at or select them.

Cabling that runs on through patch panels stays end to end when their layer is hidden; see
[[Layers and sheets]].

## Switches with their front

A **switch** can show its front the same way. Set **Ports** in the panel (0, the default, keeps it a
box) with **Connector** RJ45 or **SFP** (a transceiver cage), and **Uplinks**: SFP ports in a group
of their own at the right, numbered on from the last port (48 ports and 4 uplinks: 49 to 52).

Odd ports are on top, numbered above, even ones below, numbered below (their RJ45 jacks upside
down, as on a real switch), in groups of twelve; the switch widens to fit them. Its ports take
lines like a patch panel's sockets, the line leaving at the edge that faces where it goes.

## Routers, firewalls and servers with their ports

**Routers** (also ospf router and bgp reflector), **firewalls** and **servers** can show their ports
the same way: **Ports**, **Connector** (RJ45 or SFP) and **Uplinks** in the panel, 0 ports keeping
them a box.

A switch with ports turned into a firewall keeps them, while a patch panel's LC or SC sockets
turned into a router leave it a box (they come back when it is a patch panel again).

## From NetBox

- A device whose role says patch panel, or one with front ports and a role that says nothing else,
  becomes a patch panel with as many sockets as front ports, of the type most of them have (8P8C
  as RJ45, LC and SC variants; ST and FC are drawn as SC).
- Cables to front ports plug into their sockets (by the front port's place among the panel's, in
  NetBox's order of their names). Cables to rear ports come out at the back of the socket of the
  front port they map to; a rear port behind several front ports (an MPO trunk, say) stays on the
  border. Refreshing updates the count and repatched sockets.
- A switch gets its physical interfaces as ports: the copper ones (RJ45) first, the others (SFP
  and other transceivers, fixed optics) as uplinks, or all SFP when it has no copper ones, each
  cable in its interface's socket (by NetBox's order of the interface names). A switch already
  drawn as a box stays one when refreshed.
- Routers, firewalls and servers are drawn with their interfaces when the plugin's `fronts`
  setting names them (switches only by default).

See [[NetBox plugin]].
