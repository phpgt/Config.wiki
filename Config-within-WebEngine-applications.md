// TODO: ServiceLoader - go function has access to config.

// TODO: Only pass the config you need. Link to [[Working with Config Sections]] - constructing something like a payment gateway requires config values, but shouldn't have any other config provided to it.

// TODO: Where possible, don't use the `Config` object at all. Instead, construct as much in the ServiceLoader - encapsulate the data wherever possible.