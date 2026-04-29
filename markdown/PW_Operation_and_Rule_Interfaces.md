# Operation and Rule Interfaces

Operations and rules are placed in the model to enforce the integrity of
the model. Operations are procedures performed against the underlying
data bound objects driven by the rules of the model. Operations can be
invoked on both the client and server. Rules serve two purposes. The
first is for validation. Rules provide the means by which the model can
be validated to guarantee it is in a correct state. Second, rules
provide the definition of the behavior of the model. Rules are not meant
to guarantee the integrity of the model, but serve as a repository of
laws that can be used by operations and outside application programmers
to maintain the model. Operations and rules exist off of all three data
bound objects.
