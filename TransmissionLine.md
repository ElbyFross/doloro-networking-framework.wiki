# Remarks

## Custom transmission handlers 
Use `UniformClient.BaseClient.ConfigurateTransmissionLine` method before using of the transmission line in case of develompment of some custom output transmission handler. It handles correct configuration of a line and auto exchange of public encryption keys between the client app and the server.

Look on the `HandlerOutputTransmisssionAsync` as on the example. [Source](https://github.com/ElbyFross/doloro-networking-framework/blob/master/Core/DNFCore/UniformClient/Providers/PipesProvider/BaseClientPPHandlers.cs).

# Links
### Projects
### Related pages