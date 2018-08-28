## Initial Impressions

Initial component development is much easier with the Calypso browser. The "should be implemented" protocol shows you all the messages you *must* respond to.

The minimum implementation of a `WillowApplication` is `#applicationTitle` (class side), `#handlerName` (class side), `#componentSupplierForApplication`, `#jQueryLibrary` and `#contentView`.

Like any other Seaside app, `#renderContentOn:` is where the magic happens.

From [this nice presentation](https://youtu.be/JezITRHCBuc?list=PLCGAAdUizzH027lLWKXh_44cGuEsay7-R), a motivation for Willow is to wrap common web tasks. To this end, some 

## Questions

- Since a `WillowApplication` is a `WAComponent`, why does it go through the trouble to declare a `#contentView` to be rendered, instead of just rendering itself like in vanilla Seaside? What is the benefit?
Why does `#forFormNamed:containing:applying:` send `#doNotSubmit` to the form?
- Is there any documentation of the overall design. For example, what is the purpose/role of `WebComponentCommand`?
- `GenericContainerWebView` claims to be "suitable for all the non-phrasing content". Does that mean flow content? If so, why not just say that!