Atmosphere Conference 2027 CfP: https://cfp.atmosphereconf.org/atmoco2027/cfp



Title: **Integrating Spatio-Temporal Environmental Data into a Decentralized Discovery Infrastructure**



Session Type: **Lightning talk** (10 min)

Track: **ATScience x IOSP**



**Abstract:** 
This talk presents a technical prototype for bridging legacy geospatial registries with the AT Protocol. Using the Netherlands Paleogeography and Archaeology dataset, we demonstrate a pipeline that transforms standard metadata into signed Matadisco records. This allows Cloud-Native Geospatial (CNG) data to be discovered via a decentralized network rather than a single institutional portal. By implementing this "Store -> Share" workflow, we explore the practicalities of using the SciOS/ATProto stack for data-intensive research, showing a modest but concrete step toward a more interoperable and distributed infrastructure for environmental data.



**Description**:

In this lightning talk, we will demonstrate a technical workflow that moves a high-value geospatial dataset from a traditional national registry ([Nationaal Georegister](https://www.nationaalgeoregister.nl/geonetwork/srv/dut/catalog.search#/metadata/c63138f8-775a-4ca2-907c-31f44bd2abf4)) into the decentralized science (DeSci) stack.

The presentation will follow the data's journey:

1. **Data Preparation:** Transitioning legacy metadata and environmental layers into Cloud-Native Geospatial (CNG) formats.
2. **The Discovery Bridge:** Using a Matadisco producer to create signed records on the AT Protocol, effectively separating the heavy data storage (S3/IPFS) from the discovery layer.
3. **Verification:** Showing how the resulting records allow for decentralized discovery via a Matadisco-powered viewer.

The goal is to show that the SciOS/ATProto substrate can handle the specific requirements of "heavy" geospatial data (large file sizes, complex temporal semantics) and provide a more resilient alternative to centralized institutional portals.



**Notes**:

This proposal is a direct application of, and inspired by the tools and philosophies discussed at IOSP 2026 in Leiden, and described in the "Implementing Open Science" writeup, which I enjoyed reading very much. I directly saw, that my current research Project the SpaceTimeArc is a perfect fit for this "Framework for Open Science". 

The prototype specifically implements the "Store -> Share" pipeline and utilizes Matadisco, an ATProto-based discovery tool developed in collaboration with the IPFS Foundation.

I have chosen the *Netherlands Paleogeography and Archaeology* dataset as the pilot case, which not only provides a rigorous test for the system's temporal and spatial requirements but also aligns with the local context of the conference in the Netherlands. I believe this talk will provide a useful example for other researchers of how to transition their existing domain-specific archives onto the ATProto substrate without sacrificing the technical requirements of their field.

**Links**:

[Space Time Arc Project · GitHub](https://github.com/orgs/SpaceTimeArc/)

[SpaceTime Arc Presentation @ GeomobCGN](https://cwillmes.de/presentations/20261028_GeomobCGN/)

[SpaceTimeArc Presentation @ CHNT](https://cwillmes.de/presentations/20261111_CHNT/)


