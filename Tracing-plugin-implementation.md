Here you will find implementations details

## Projects

Tracing functionality consists of following projects:

* _org.erlide.tracing_ - represents tracing "feature" that groups other plugins
* _org.erlide.tracing.core_ - plugin that provides all Java classes that interact with Eclipse through its extension points
* _org.erlide.tracing.erlang_ - plugin that provides Erlang helper functions for this feature (mainly used for interaction with ttb)
* _org.erlide.tracing.help_ - plugin that provides help pages for this feature (it contributes to Eclipse's help system)
* _org.erlide.tracing.site_ - project that is used for creating update site content
* _org.erlide.tracing.ttbe_ - plugin that contains ttbe code (extended version of ttb that is not included in OTP yet)
