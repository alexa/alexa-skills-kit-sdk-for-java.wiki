Alexa communicates with the skill service via a request-response mechanism using HTTP over SSL/TLS. When a user interacts with an Alexa skill, your service receives a POST request containing a JSON body. The request body contains the parameters necessary for the service to perform its logic and generate a JSON-formatted response.

Since Java is not capable of handling JSON natively, Alexa Java SDK does JSON serialization and deserialization internally and wraps the information in two object classes: ``SpeechletRequestEnvelope`` and ``SpeechletResponseEnvelope``.

## SpeechletRequestEnvelope

Additional documentation on the JSON structure of the request body can be found [here][RequestJSON]:

Alexa Java SDK constructs object classes that strictly follow the JSON structure and provides API functions to get and set each individual key-value pair. For example, getting the intent name of the incoming intent request can be done as shown in this example:

```Java
private String getIntentName(SpeechletRequestEnvelope<IntentRequest> speechletRequestEnvelope) {
    IntentRequest intentRequest = speechletRequestEnvelope.getRequest();
    Intent intent = intentRequest.getIntent();
    return (intent != null) ? intent.getName() : null;
}
```

For objects that are maps of key-value pairs, such as ``slots``, developers can fetch the entire map or get specific value using the key (``slotName``). For example, slot value from a slot named "Item" can be fetched as follows:

```Java
private String getSlotValue(SpeechletRequestEnvelope<IntentRequest> speechletRequestEnvelope, String slotName = "Item") {
    IntentRequest intentRequest = speechletRequestEnvelope.getRequest();
    Intent intent = intentRequest.getIntent();
    Slot itemSlot = intent.getSlot(slotName);
    return (itemSlot != null) ? itemSlot.getValue() : null;
}
```

Some objects do not have a specific attribute that is suitable to use as a key such as ``System`` and ``AudioPlay`` in ``Context``. For those, Alexa Java SDK defines interface classes such as  ``SystemInterface`` and ``AudioPlayerInterface`` that can be used as keys and state classes such as  ``SystemState`` and ``AudioPlayerState`` to store values. For example, developers can retrieve device ID from system state using the following method:

```Java
private String getDeviceId(SpeechletRequestEnvelope<IntentRequest> speechletRequestEnvelope) {
    Context context = speechletRequestEnvelope.getContext();
    SystemState systemState = context.getState(SystemInterface.class, SystemState.class);
    Device device = systemState.getDevice();
    return device.getDeviceId();
}
```

For objects that are arrays of objects such as ``Resolutions``, Alexa Java SDK provides methods to retrieve the entire list:

````Java
List<Resolution> resolutionsPerAuthority = resolutions.getResolutionsPerAuthority();
````

or retrieve specific object by its index:

```Java
Resolution resolution = resolutions.getResolutionAtIndex(0);
```

## SpeechletResponseEnvelope

Additional documentation on the JSON structure of the response body can be found [here][ResponseJSON]:

Alexa Java SDK builds ``SpeechletResponseEnvelope`` internally. Developers are only responsible for providing a proper `SpeechletResponse` object in order for Alexa to respond to a customer request. The ``SpeechletResponse`` class contains a comprehensive set of API methods to get and set each attributes：

* ``OutputSpeech``
* ``Reprompt``
* ``Card``
* List of ``Directive``
* ``shouldEndSession``

As an example, a simple response containing both speech and a card can be constructed as follows:

```Java
private SpeechletResponse getHelloWorldResponse() {
    String speechText = "Welcome to the Alexa Skills Kit, you can say hello";

    // Create the Simple card content.
    SimpleCard card = new SimpleCard();
    card.setTitle("HelloWorld");
    card.setContent(speechText);

    // Create the plain text output.
    PlainTextOutputSpeech speech = new PlainTextOutputSpeech();
    speech.setText(speechText);

    // Create reprompt
    Reprompt reprompt = new Reprompt();
    reprompt.setOutputSpeech(speech);

    // Create Response
    SpeechletResponse response = new SpeechletResponse();
    response.setOutputSpeech(speech);
    response.setReprompt(reprompt);
    response.setCard(card);
    response.setNullableShouldEndSession(true);

    return response;
}
```

As shown in the [[Getting Started: Writing a Hello World Skill]] section, Alexa Java SDK provides four methods to quickly build a skill that contains simple ask/tell responses with speech, reprompt and a card:

* ``public static SpeechletResponse newTellResponse(final OutputSpeech outputSpeech)``
* ``public static SpeechletResponse newTellResponse(final OutputSpeech outputSpeech, final Card card)``
* ``public static SpeechletResponse newAskResponse(final OutputSpeech outputSpeech, final Reprompt reprompt)``
* ``public static SpeechletResponse newAskResponse(final OutputSpeech outputSpeech, final Reprompt reprompt, final Card card)``

Alexa Java SDK also support persisted session attributes within the same session. Developers can make changes to the ``Session`` object in ``SpeechletRequestEnvelope``. Then when a proper ``SpeechletResponse`` is returned, the session attributes are passed into the ``SpeechletResponseEnvelope`` for future use.

For more information, see the [Session] sample app which utilizes this feature to record the favorite color of the customer.

[RequestJSON]: https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html#request-format
[Entity Resolution]: https://developer.amazon.com/docs/custom-skills/define-synonyms-and-ids-for-slot-type-values-entity-resolution.html
[ResponseJSON]: https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html#response-format
[Session]: https://github.com/alexa/skill-samples-java/tree/master/session