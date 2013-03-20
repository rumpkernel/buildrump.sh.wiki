My short term TODO list for this project:

* compile rumphijack on Linux hosts => use of unmodified application binaries
* improve dhcp client
    * multiple interface support
    * support for lease renewal
* make sure Linux application emulation works both on 32bit and 64bit hosts
* come up with user-oriented framework for all the flags and libs required by various platforms (cf. the current status in "examples" and "tests")
* figure out how to install tools -- they're relevant for some consumers such as fs-utils
* if building in multiple steps (tools, build, ...), clarify which steps need/use which flags

nice-to-have:

* a tool to help maintain a list of which host was tested when