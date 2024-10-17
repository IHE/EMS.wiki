EMS providers can exchange data with other healthcare providers through existing networks.

# Frameworks

The following frameworks govern how healthcare data is shared between networks in the United States.

## Trusted Exchange Framework and Common Agreement (TEFCA)

The 21st Century Cures Act directed the Office of the National Coordinator for Health Information Technology (ONC) at the US Department of Health and Human Services to establish the [Trusted Exchange Framework and Common Agreement (TEFCA)](https://www.healthit.gov/topic/interoperability/policy/trusted-exchange-framework-and-common-agreement-tefca). "The overall goal of the Trusted Exchange Framework and Common Agreement (TEFCA) is to establish a universal floor for interoperability across the country. The Common Agreement will establish the infrastructure model and governing approach for users in different networks to securely share basic clinical information with each other—all under commonly agreed-to expectations and rules, and regardless of which network they happen to be in. The Trusted Exchange Framework describes a common set of non-binding, foundational principles for trust policies and practices that can help facilitate exchange among HINs." [The Sequoia Project](https://rce.sequoiaproject.org/) is the "Recognized Coordinating Entity" funded by ONC to implement TEFCA. TEFCA has [technical specifications](https://rce.sequoiaproject.org/tefca-and-rce-resources/) and a [common agreement](https://rce.sequoiaproject.org/common-agreement/) for health information network interoperability. Under TEFCA, multiple [Qualified Health Information Networks (QHINs)](https://rce.sequoiaproject.org/designated-qhins/) provide interoperability services, including network-to-network interoperability. The first QHINs were designated in December 2023, and data exchange under TEFCA began immediately thereafter. An overview of TEFCA is provided in the [User’s Guide to the Trusted Exchange Framework and Common Agreement](https://rce.sequoiaproject.org/wp-content/uploads/2023/03/Common-Agreement-Users-Guide-version-1.1-dated-3.22.2023.pdf).

## Carequality

[Carequality](https://carequality.org/) is an interoperability framework. It is similar to TEFCA, preceded TEFCA, and continues to function actively while TEFCA gets going. "The adopters of the Carequality Interoperability Framework – and their clients – benefit from accelerated, less costly health data sharing agreements, because they no longer need to develop one-off legal agreements between individual data sharing partners." Carequality has many [implementers](https://carequality.org/members-and-supporters/), which are health information networks that can share data network-to-network under the Carequality framework. Healthcare providers using different implementers can share data with each other because their implementers participate in the Carequality framework. Carequality provides a [site search of Carequality-enabled providers](https://carequality.org/active-sites-search/).

Carequality publishes [legal and governance documents and implementation guides](https://carequality.org/resources/). Generally, all participants that participate in Carequality must be able to respond to queries for data (the role referred to as "Query Responder") in additional to initiating queries ("Query Initiator"). However, The [Carequality Framework Policies](https://carequality.org/wp-content/uploads/2024/02/Carequality-Framework-Policies-v2.0-Final-20240209.pdf) include a section (3.2.1.2) that exempts EMS providers from the requirement to be a Query Responder if they have another method of transmitting their reports electronically to destination facilities.

# Networks

All of the examples listed here are both TEFCA QHINs and Carequality implementers.

## eHealth Exchange

[eHealth Exchange](https://ehealthexchange.org/) "began as a federal program initiative under the Office of the National Coordinator for Health IT (ONC), which helped to incubate it as part of the NwHIN [Nationwide Health Information Network] efforts. eHealth Exchange is now an independent, non-profit health information network" connecting 77% of state and regional HIEs, 75% of hospitals, and five federal agencies. "Participating organizations mutually agree to support a common set of standards and specifications that enable the establishment of a secure, trusted, and interoperable connection among all participating Exchange organizations for the standardized flow of information..." All eHealth Exchange participants sign a single [Data Use and Reciprocal Support Agreement (DURSA)](https://ehealthexchange.org/dursa/). Participants may be EMS provider agencies, state governments, software vendors, or federal agencies. eHealth Exchange maintains a published list of [participants](https://ehealthexchange.org/participants/).

## Commonwell Health Alliance

[Commonwell Health Alliance](https://www.commonwellalliance.org/) is a multi-vendor association focused on health data interoperability. Commonwell also runs a national health information network, which includes a Record Locator Service (RLS). "The RLS allows a provider organization linked to CommonWell to search the entire nationwide network in real time to gather comprehensive patient data..." Anyone may become a [Commonwell member](https://www.commonwellalliance.org/how-to-participate/membership-information/). Software vendors may become [Commonwell Service Adopters](https://www.commonwellalliance.org/how-to-participate/service-adopters/) to offer Commonwell access to their customers.

## Kno2

[Kno2](https://kno2.com/) is a network integrator that provides a REST API to access Carequality member networks. Software vendors can contract with Kno2 to provide health information network connectivity to their customers.

## Health Gorilla

[Health Gorilla](https://healthgorilla.com/) is a network integrator that provides a REST API to access Carequality member networks. Health Gorilla aggregates longitudinal patient data and maintains a master patient index (MPI). Software vendors can contract with Health Gorilla to provide health information network connectivity to their customers.
