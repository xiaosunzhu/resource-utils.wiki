One day, a service got an exception after changing configure and restart, jvm reported NullpointerException point to a variable which written when service start only one time. We checked configure file content, not found any invalid syntax. We confused for a long time, wasted a few hours. Finally, we compared files by binary, found more 3 bytes at the head of the configure file than origin one, that is the BOM info.

Usually, we not write configure file in unicode, but use this tool can compatible with any cases.

For next main version, may support xml configure file.