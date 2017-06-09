The Open Compute Project (OCP) is an organization that shares designs of data center products among companies, including Facebook, Intel, Nokia, Google, Apple, Microsoft, Seagate Technology, Dell, Rackspace, Ericsson, Cisco, Juniper Networks, Goldman Sachs, Fidelity, Lenovo and Bank of America.[1][2]
The Open Compute Project's mission is to design and enable the delivery of the most efficient server, storage and data center hardware designs for scalable computing. "We believe that openly sharing ideas, specifications and other intellectual property is the key to maximizing innovation and reducing operational complexity in the scalable computing space."[3]
All Facebook Data Centers are 100% OCP: Prineville Data Center, Forest City Data Center, Altoona Data Center, Luleå Data Center (Sweden). Facebook Data Centers under construction: Fort Worth Data Center, Clonee Data Center (Ireland).[4]
Contents  [hide] 
1	Details
2	Litigation
3	Providers
4	See also
5	References
6	External links
Details[edit]
The initiative was announced in April 2011 by Jonathan Heiliger[5] at Facebook to openly share designs of data center products.[6] The effort came out of a redesign of Facebook's data center in Prineville, Oregon.[7] After two years, with regards to a more modular server design, it was admitted that "the new design is still a long way from live data centers".[8] However, some aspects published were used in the Prineville center to improve the energy efficiency, as measured by the power usage effectiveness index defined by The Green Grid.[9]
The Open Compute Project Foundation is a 501(c)(6) non-profit incorporated in the state of Delaware. Corey Bell serves as the Foundation's CEO. Currently there are 7 members who serve on board of directors which is made up of two individual members and five organizational members. Jason Taylor (Facebook) is the Foundation's president and chairman. Frank Frankovsky (formerly of Facebook and past president and chairman) and Andy Bechtolsheim are the two individual members. In addition to Jason Taylor who represents Facebook, other organizations on the Open Compute board of directors include Intel (Jason Waxman), Goldman Sachs (Don Duet), Rackspace (Mark Roenick), and Microsoft (Bill Laing).[10]
On March 11, 2015 Apple, Cisco and Juniper Networks joined the project.[11]
On November 16, 2015 Nokia joined the project.[12]
On February 23, 2016 Lenovo joined the project.[13]
On March 9, 2016 Google joined the project.[14]
Components of the Open Compute Project include:
Server compute nodes included one for Intel processors and one for AMD processors. In 2013, Calxeda contributed a design with ARM architecture processors.[15]
Several generations of server designs have been deployed. So far being: Freedom (Intel), Spitfire (AMD), Windmill (Intel E5-2600), Watermark (AMD), Winterfell (Intel E5-2600 v2) and Leopard (Intel E5-2600 v3)[16][17]
Open Vault storage building blocks offer high disk densities, with 30 drives in a 2U Open Rack chassis designed for easy disk drive replacement. The 3.5 inch disks are stored in two drawers, five across and three deep in each drawer, with connections via serial attached SCSI.[18] This storage is also called Knox, and there is also a cold storage variant where idle disks power down to reduce energy consumption.[19] Another design concept was contributed by Hyve Solutions, a division of Synnex in 2012.[20][21]
At the OCP Summit 2016 Facebook together with Taiwanese ODM Wistron's spin-off Wiwynn introduced Lightning, a flexible NVMe JBOF (just a bunch of flash), based on the existing Open Vault (Knox) design.[22][23]
Mechanical mounting system: Open racks have the same outside width (600 mm) and depth as standard 19-inch racks, but are designed to mount wider chassis with a 537 mm width (about 21 inches). This allows more equipment to fit in the same volume and improves air flow. Compute chassis sizes are defined in multiples of an OpenU, which is 48 mm, slightly larger than the typical rack unit.
Data center designs for energy efficiency, include 277 VAC power distribution that eliminates one transformer stage in typical data centers. A single voltage (12.5 VDC) power supply designed to work with 277 VAC input and 48 VDC battery backup.[9]
On May 8, 2013, an effort to define an open network switch was announced.[24] The plan was to allow Facebook to load its own operating system software onto the switch. Press reports predicted that more expensive and higher-performance switches would continue to be popular, while less expensive products treated more like a commodity (using the buzzword "top-of-rack") might adopt the proposal.[25]
A similar project for a custom switch for the Google platform had been rumored, and evolved to use the OpenFlow protocol.[26][27]
The first switch Open Sourced by Facebook was designed together with Taiwanese ODM Accton using Broadcom Trident II chip and is called Wedge, the Linux OS that it runs is called FBOSS.[28][29] Later switch contributions include "6-pack" and Wedge-100, based on Broadcom Tomahawk chips.[30] Similar switch hardware designs have been contributed by: Edge-Core Networks Corporation (Accton spin-off), Mellanox Technologies, Interface Masters Technologies, Agema Systems.[31] Capable of running ONIE compatible Operating Systems such as Cumulus Linux, Big Switch or Pica8.[32]
Litigation[edit]
In March, 2015[33] BladeRoom Group Limited and Bripco (UK) Limited sued Facebook, Emerson Electric Co. and others alleging that Facebook has disclosed BladeRoom and Bripco's trade secrets for prefabricated data centers in the Open Compute Project.[34] Facebook petitioned for the lawsuit to be dismissed,[35] but this was rejected in 2017.[36]
Providers[edit]
The promoted vendors include:[37]
AMAX Information Technologies
Circle B
Itochu Techno-Solutions (CTC)
Hewlett Packard Enterprise
Hyperscale IT
Hyve Solutions
Penguin Computing
Nokia
Quanta Computer
Racklive
Stack Velocity
Wiwynn
See also[edit]
Novena (computing platform)
Open-source computing hardware
OpenPOWER Foundation
Telecom Infra Project - Facebook sister project focusing on Optical broadband networks and open cellular networks
References[edit]
Jump up ^ "How Facebook Changed the Basic Tech That Runs the Internet". 11 Apr 2015.
Jump up ^ "Incubation Committee". Open Compute. Retrieved 2016-08-19.
Jump up ^ "Mission and Principles". Open Compute. Retrieved 2016-05-13.
Jump up ^ Weinberger, Matt (January 25, 2016). "Facebook's newest data center is going to make some big tech companies very nervous". Open Compute. Retrieved 2016-05-16.
Jump up ^ Heiliger, Jonathan (2015-06-15). "Why I Started the Open Compute Project". Retrieved 18 June 2015.
Jump up ^ Miller, Rich (April 14, 2011). "Will Open Compute Alter the Data Center Market?". Data Center Knowledge. Retrieved July 9, 2013.
Jump up ^ Heiliger, Jonathan (April 7, 2011). "Building Efficient Data Centers with the Open Compute Project". Facebook Engineering's notes. Retrieved July 9, 2013.
Jump up ^ Metz, Cade (January 16, 2013). "Facebook Shatters the Computer Server Into Tiny Pieces". Wired. Retrieved July 9, 2013.
^ Jump up to: a b Michael, Amir (February 15, 2012). "Facebook's Open Compute Project". Stanford EE Computer Systems Colloquium. Stanford University. (video archive)
Jump up ^ "Organization and Board". Open Compute. Retrieved 2015-09-12.
Jump up ^ Babcock, Charles (March 11, 2015). "Open Compute: Apple, Cisco Join While HP Expands". Retrieved March 11, 2015.
Jump up ^ "Nokia Networks joins Open Compute Project to advance its AirFrame Data Center Solution". November 16, 2015.
Jump up ^ "Lenovo joins Open Compute Project". February 23, 2016.
Jump up ^ "Google joins the Open Compute Project". March 9, 2016.
Jump up ^ Schnell, Tom (January 16, 2013). "ARM Server Motherboard Design for Open Vault Chassis Hardware v0.3 MB-draco-hesperides-0.3" (PDF). Retrieved July 9, 2013.
Jump up ^ Data Center Knowledge (April 28, 2016). "Guide to Facebook’s Open Source Data Center Hardware". Retrieved May 13, 2016.
Jump up ^ Register, The (January 17, 2013). "Facebook rolls out new web and database server designs". Retrieved May 13, 2016.
Jump up ^ Mike Yan and Jon Ehlen (January 16, 2013). "Open Vault Storage Hardware V0.7 OR-draco-bueana-0.7" (PDF). Retrieved July 9, 2013.
Jump up ^ "Under the hood: Facebook’s cold storage system". May 4, 2015. Retrieved May 13, 2016.
Jump up ^ "Hyve Solutions Contributes Storage Design Concept to OCP Community". News release. January 17, 2013. Retrieved July 9, 2013.
Jump up ^ Malone, Conor (January 15, 2012). "Torpedo Design Concept Storage Server for Open Rack Hardware v0.3 ST-draco-chimera-0.3" (PDF). Retrieved July 9, 2013.
Jump up ^ Petersen, Chris (March 9, 2016). "Introducing Lightning: A flexible NVMe JBOF". Retrieved May 13, 2016.
Jump up ^ "Wiwynn Showcases All-Flash Storage Product with Leading-edge NVMe Technology". March 9, 2016. Retrieved May 13, 2016.
Jump up ^ Jay Hauser for Frank Frankovsky (May 8, 2013). "Up next for the Open Compute Project: The Network". Open Compute blog. Retrieved June 20, 2014.
Jump up ^ Chernicoff, David (May 9, 2013). "Can Open Compute change network switching?". ZDNet. Retrieved July 9, 2013.
Jump up ^ Metz, Cade (May 8, 2013). "Facebook Rattles Networking World With ‘Open Source’ Gear". Wired. Retrieved July 9, 2013.
Jump up ^ Levy, Steven (April 17, 2012). "Going With the Flow: Google’s Secret Switch to the Next Wave of Networking". Wired. Retrieved July 9, 2013.
Jump up ^ "Introducing "Wedge" and "FBOSS," the next steps toward a disaggregated network". Meet the engineers who code Facebook. June 18, 2014. Retrieved 2016-05-13.
Jump up ^ "Facebook Open Switching System ("FBOSS") and Wedge in the open". Meet the engineers who code Facebook. March 10, 2015. Retrieved 2016-05-13.
Jump up ^ "Opening designs for 6-pack and Wedge 100". Meet the engineers who code Facebook. March 9, 2016. Retrieved 2016-05-13.
Jump up ^ "Accepted or shared hardware specifications". Open Compute. Retrieved 2016-05-13.
Jump up ^ "Current Network Operating System (NOS) List". Open Compute. Retrieved 2016-05-13.
Jump up ^ "BladeRoom Group Limited et al v. Facebook, Inc.". Justia. Retrieved 18 February 2017.
Jump up ^ "ORDER granting in part and denying in part 128 Motion to Dismiss". Justia. Retrieved 18 February 2017.
Jump up ^ Greene, Kat (10 May 2016). "Facebook Wants Data Center Trade Secrets Suit Tossed". Law360. Retrieved 8 March 2017.
Jump up ^ SVERDLIK, YEVGENIY (17 February 2017). "Court Throws Out Facebook’s Motion to Dismiss Data Center Design Lawsuit". Data center Knowledge. Retrieved 8 March 2017.
Jump up ^ open compute project solution providers
External links[edit]
Open Compute Project (Official Website)
	Wikimedia Commons has media related to Data Centers.
Data Centers
Prineville Data Center
Forest City Data Center
Altoona Data Center
Luleå Data Center (Sweden)
Fort Worth Data Center
Clonee Data Center (Ireland)
Videos
HC23-T2: The Open Compute Project on YouTube, Hot Chips 23, 2011 2.5 Hour Tutorial
Facebook Open Compute Server on YouTube, Facebook V1 Open Compute Server
Facebook V2 Windmill Server on YouTube
Hyve: Adapting Facebook's Servers for Your Data Center on YouTube, Open Compute starts at 5:40