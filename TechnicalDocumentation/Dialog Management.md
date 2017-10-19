The ``Dialog`` interface provides the capability for Alexa to manage a multi-turn conversation between user and skill. In this way, instead of having to setup multiple intents to gather information from the customer, developer can design their skills to gradually gather information through conversation to fulfill customer's request with only one intent.

The directives required to manage the dialog in Alexa Java SDK are as follows:

* ``DelegateDirective``
* ``ElicitSlotDirective``
* ``ConfirmIntentDirective``
* ``ConfirmSlotDirective``

Here is example using ``DelegateDirective`` to send Alexa a commands to handle the next turn in the dialog with a customer.

````Java
private SpeechletResponse sendDelegateDirective(SpeechletRequestEnvelope<IntentRequest> requestEnvelope) {
    IntentRequest request = requestEnvelope.getRequest();
    if (request.getDialogState() != "COMPLETED") {
        // Create updatedIntent and prefill information if needed
        DialogIntent updatedIntent = new DialogIntent(request.getIntent());
        DelegateDirective delegateDirective = new DelegateDirective();
        delegateDirective.setUpdatedIntent(updatedIntent);

        List<Directive> directives = new ArrayList<>();
        directives.add(delegateDirective);

        // Create SpeechletResponse
        SpeechletResponse response = new SpeechletResponse();
        response.setDirectives(directives);
        response.setNullableShouldEndSession(false);
        return response;
    } else {
        slotAllFilled(); //Next Step logic
    }
}
````


_Additional documentation on Dialog interface can be found [here][dialog interface]_

[dialog interface]: https://developer.amazon.com/docs/custom-skills/dialog-interface-reference.html

