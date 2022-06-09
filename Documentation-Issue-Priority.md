The ACRN project uses [GitHub issues](https://github.com/projectacrn/acrn-hypervisor/issues) to track bugs and feature requests.  Our [project documentation tasks](https://github.com/projectacrn/acrn-hypervisor/issues?q=is%3Aopen+is%3Aissue+label%3A%22area%3A+documentation%22%2C%22area%3A+DX%22%2C%22doc%3A+needed%22) are a subset of these issues.
You can add a milestone filter to further restrict what's shown, for example, [all v2.8 documentation issues](https://github.com/projectacrn/acrn-hypervisor/issues?q=is%3Aopen+is%3Aissue+label%3A%22area%3A+documentation%22%2C%22area%3A+DX%22%2C%22doc%3A+needed%22+milestone%3Av2.8)

We use the priority labels to identify the relative importance of these issues, as described here:

## [priority: high docs](https://github.com/projectacrn/acrn-hypervisor/issues?q=is%3Aopen+is%3Aissue+label%3A%22area%3A+documentation%22%2C%22area%3A+DX%22%2C%22doc%3A+needed%22+label%3A%22priority%3A+high%22+) 
Document is related to:
* DX team focus area
* Mandatory for a SW release 
* Critical, reported customer support issue 
* New feature in the release 
 
The following docs must be inspected (and updated as needed) for every release:

* [Getting Started Guide](https://projectacrn.github.io/latest/getting-started/getting-started.html) (this is the main one, not RTVM, hybrid, and partitioned Getting Started Guides)
* [What Is ACRN Introduction](https://projectacrn.github.io/latest/introduction/index.html)
* [Configuration and Development Overview](https://projectacrn.github.io/latest/getting-started/overview_dev.html)
* [Intro to ACRN Configuration](https://projectacrn.github.io/latest/tutorials/acrn_configuration_tool.html)
* [ACRN Configurator Tool](https://projectacrn.github.io/latest/tutorials/acrn_configurator_tool.html)
* [Board Inspector Tool](https://projectacrn.github.io/latest/tutorials/board_inspector_tool.html)
* Future sample app documentation (e.g., RTVM+HMI scenario)
* [Release Notes](https://projectacrn.github.io/latest/release_notes/index.html)
* [Security Advisory](https://projectacrn.github.io/latest/asa.html)
* [Supported Hardware](https://projectacrn.github.io/latest/reference/hardware.html)
 
## [priority: medium docs](https://github.com/projectacrn/acrn-hypervisor/issues?q=is%3Aopen+is%3Aissue+label%3A%22area%3A+documentation%22%2C%22area%3A+DX%22%2C%22doc%3A+needed%22+label%3A%22priority%3A+medium%22+)  
Document *could* be a customer support issue, such as a document that's obsolete or wrong but the estimated impact is not high and an update can be delayed given project priorities. We could also delete it if no update is appropriate.  These issues includes what we perceive or hear about as gaps in documentation that don't require a **priority: high** fix.
 
## [priority: low docs](https://github.com/projectacrn/acrn-hypervisor/issues?q=is%3Aopen+is%3Aissue+label%3A%22area%3A+documentation%22%2C%22area%3A+DX%22%2C%22doc%3A+needed%22+label%3A%22priority%3A+low%22+)  
Document supports edge cases or we don’t expect customers to need it often (e.g., API/Doxygen documentation). Number of page views may be a useful tool for prioritizing such docs.

