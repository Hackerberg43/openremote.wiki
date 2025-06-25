## ConnectionStatus

ConnectionStatus attribute in an Asset can be obtained by using the metaItem User Connected.

See https://github.com/openremote/openremote/blob/86a1a0e1087109310134c45208cbe97fa229a2d8/model/src/main/java/org/openremote/model/value/MetaItemType.java#L174


Another possibility would be to use mqtt last will topics. This sends a pre defined message to a predefined topic once mqtt connection is lost.