The configuration roadmap is as follows:

Configure IGP protocols at the access, aggregation, and core layers to implement network connectivity at each layer.

Configure MPLS and MPLS LDP and establish MPLS LSPs on devices.

Establish IBGP peer relationships at each layer and enable devices to exchange labeled routes.

Configure each AGG and core ABR as RRs to help a CSG and MASG obtain the route destined for each other's loopback interface.

Configure a routing policy to control label distribution for a BGP LSP to be established on each device. The egress of the BGP LSP to be established needs to assign an MPLS label to the route advertised to an upstream node. If a transit node receives a labeled IPv4 route from downstream, the downstream node must re-assign an MPLS label to the transit node.