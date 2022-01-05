

| BT? | RT? |  Description | Phase | OpenJDK Location | Qbicc Location | OS |
| --- | --- | --- | --- | --- | --- | --- |
| | Y | Initialize processor count, page size, etc. | 0 | os::init_before_ergo | | All |
| | Y | OS-specific native thread library and signal intialization | 0 | os::init_2 | | Linux,Windows,Posix,... |
| | Y | Attach the Java main thread to the main os thread | 0 | Threads::create_vm |  | All |
| Y | | Initialize core Java classes | 0 | Threads::initialize_java_lang_classes | VmImpl.initialize | All |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

